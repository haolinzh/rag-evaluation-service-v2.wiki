# 架构总览

## 系统架构

```mermaid
flowchart LR
    U[用户 / 浏览器] --> FE[前端 React 18 + AntD<br/>nginx 反代 /api]

    subgraph Backend[后端 Spring Boot 3.5.16]
        direction TB
        C[Controller 层<br/>Chat / Document / Config / Evaluation / Auth ...]
        S[Service 层]
        C --> S
    end

    FE -->|REST / SSE| C

    subgraph Core[核心服务]
        CHAT[ChatService / AgentService<br/>workflow 与 agent 双模式]
        QRW[QueryRewriteService<br/>多轮查询改写]
        RET[RetrievalService<br/>混合检索 RRF]
        SAFE[SafetyService<br/>四级安全闸门]
        PII[PIIRedactionService<br/>PII 脱敏]
        CACHE[SemanticCacheService<br/>语义缓存]
        LLM[DashScopeService<br/>LLM / Embedding / Rerank]
        WEB[WebSearchService<br/>Bocha 联网兜底]
        EVAL[EvaluationService<br/>一键评测]
    end

    S --> Core

    RET --> PG[(PostgreSQL 16<br/>pgvector)]
    RET --> ES[(Elasticsearch 8.13<br/>BM25 + dense_vector)]
    CACHE --> RD[(Redis 7<br/>语义缓存 + Web 缓存)]
    QRW --> LLM
    LLM --> DS[DashScope 百炼<br/>qwen / embedding / rerank]
    WEB --> BO[Bocha 联网搜索]

    S --> DB[(PostgreSQL<br/>业务表 + 日志)]
```

## 数据流

**Workflow 模式**：

请求 → 加载历史 → 多轮查询改写（有历史时）→ 混合检索（ES 关键词 + 向量语义并行召回 → RRF 融合 → 可选 `qwen3-rerank` 精排）→ 安全闸门（注入防御 / 关键词黑名单 / 相似度阈值 / 越界检测）→ 语义缓存命中则直返 → LLM 生成 → PII 脱敏 → 落库 + 指标。

**Agent 模式**：

检索与联网作为两个 tool（`search_knowledge_base` / `search_web`）交给 LLM 自主决策循环；安全与脱敏**保留在代码层**，不作为 tool 暴露。

**入库流**：

上传落盘返回 PENDING → 后台线程 Tika 解析（含 OCR）→ 分块 → DashScope embedding → 双写 pgvector + ES → 标 READY。

## 关键设计取舍

### 1. 混合检索用 RRF，而不是加权融合

* **决策**：ES BM25 关键词 + 向量语义并行召回，RRF 合并，`k = 60`。
* **为什么**：BM25 分和余弦相似度不在同一量纲，直接加权必须先各自归一化，而归一化方法脆弱。RRF 只关心排名（`Σ 1/(k+rank)`），免量纲、确定性强、零额外成本与延迟。
* **代价**：丢弃原始分数绝对值；「低分但排第一」与「高分但排第二」贡献等价，故需相似度阈值闸门兜底。

### 2. 向量库双写 + 运行时切换

* **决策**：chunk 同时写 pgvector 与 ES dense_vector，`vector.backend` 决定实际检索用哪个。
* **为什么**：切换后端无需重新入库，可在「SQL 原生、可 JOIN」与「关键词 + 向量同引擎」间按需切换。
* **代价**：双份存储 + 双份写入；两库存在不一致窗口（靠一键重建索引兜底）。

### 3. 单节点 ES 与副本数

* **决策**：`discovery.type: single-node`，副本数固定 1。
* **为什么**：学习/面试场景无高可用需求；单节点无法为副本分配「另一台机器」，设 >1 只会产生未分配副本（集群变黄）。
* **代价**：机器/磁盘挂掉即数据全失，仅靠数据卷持久化，非容灾。

### 4. 运行时热配置（免重启）

* **决策**：配置存 `system_config` 表 + `ConfigService` 内存覆盖层；API Key / 模型变更时 DashScope 模型实例懒重建。
* **为什么**：检索参数、模型、安全阈值频繁调优，免重启缩短「调参 → 验证」循环。
* **代价**：引入「DB 配置 + 内存覆盖」两层状态，热换 API Key 需重建实例的逻辑复杂度。

### 5. Agent 安全逻辑留在代码层

* **决策**：提示注入防御、关键词黑名单、PII 脱敏始终在代码层执行，tool 只做检索。
* **为什么**：tool 交给 LLM 决策等于把「是否安全检查」的控制权让渡给模型；留在代码层保证不可绕过。
* **代价**：Agent 自主性受限——只能决定「检索还是联网」，不能决定「是否脱敏」。

### 6. 语义缓存：问题归一化 + 相似度阈值

* **决策**：问题归一化（小写 / 去空格）后哈希查 Redis，`similarity-threshold = 0.92`。
* **为什么**：近义词/格式差异导致的重复提问能命中，省去检索 + 生成的延迟与 token。
* **代价**：阈值过高命中率低，过低可能误命中「语义相近但答案应不同」的问题。

### 7. 嵌入维度全局锁定 1024

* **决策**：`text-embedding-v3` 锁 1024 维，pgvector `vector(1024)` 与 ES `dims=1024` 三处对齐。
* **为什么**：维度不一致会导致索引/检索直接失败；锁定避免「换 embedding 模型但没重建索引」的隐蔽事故。
* **代价**：不支持多维度模型共存；换维度必须全量重建。

### 8. 无状态鉴权（BCrypt + Bearer Token）

* **决策**：密码 BCrypt，登录签发 Bearer Token，`@PreAuthorize` 方法级权限；文档四档可见性在 `AuthorizationService` 判定。
* **为什么**：无状态便于水平扩展；RBAC 三层模型与文档可见性解耦。
* **代价**：Token 撤销需额外机制；四档可见性 + 部门归属组合判定有复杂度。

### 9. SSE 流式而非 WebSocket

* **决策**：对话与评测进度用 SSE 单向推送。
* **为什么**：场景是服务端 → 客户端单向流，SSE 基于 HTTP、简单、天然支持断线重连，无需双向 + 心跳。
* **代价**：无法客户端主动 push（当前也不需要）。

### 10. 评测：规则指标 + LLM-as-Judge 双轨

* **决策**：5 项规则指标 + 可选 LLM-as-Judge，三检索模式横向对比。
* **为什么**：规则指标可复现、零成本、可自动化回归；LLM 评测覆盖规则难量化的语义维度。
* **代价**：LLM-as-Judge 引入额外 API 成本与裁判模型偏差；结果持久化增加存储与 UI 复杂度。

### 11. 多轮查询改写 + 上下文检索（v2.0.1）

* **决策**：多轮对话检索前先让 LLM 把「它 / 这个」等指代改写成独立 query（仅多轮触发、开关可回退，失败自动回退原问题）；embedding 输入拼「文件名 + 章节」前缀（Contextual Retrieval）+ 跨 chunk 章节追踪。
* **为什么**：指代 query 召回不到任何内容；孤立 chunk 缺语境与章节，语义向量质量差（章节元数据大量为 null）。
* **代价**：多轮每次多一次 LLM 调用（约 0.5~1s）；embedding 文本变化需全量重建索引。两个特性互相独立，可单独回退。
