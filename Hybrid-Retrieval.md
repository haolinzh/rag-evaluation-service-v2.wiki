# 混合检索与 RRF

## 三种检索模式

| 模式 | 行为 |
|---|---|
| `vector` | 仅向量语义检索（后端可切换 pgvector / ES dense_vector） |
| `hybrid` | ES 关键词 + 向量并行召回 → RRF 融合（无重排） |
| `hybrid-rerank` | ES + 向量 → RRF 融合出候选集 → `qwen3-rerank` 精排取 topK |

三种模式可在前端「检索模式」下拉切换，也支持请求体 `mode` 字段指定。

## RRF 融合公式

```
RRF_score(d) = Σ 1 / (k + rank_i(d))
```

* `k = 60`（默认），`rank_i(d)` 为文档 d 在第 i 个结果列表中的 1-based 排名。

同时出现在 ES 与向量结果前列的 chunk 得分自然放大；只出现在单一列表的 chunk 仍保留贡献。**确定性、零额外 API 成本、零额外延迟**。

> 为什么不用加权融合？因为 BM25 分和余弦相似度不在同一量纲，加权前必须归一化，而 RRF 只关心排名，天然免去量纲问题。详见 [架构总览](Architecture)。

## 向量后端切换

「向量语义检索」这一路的具体后端由 `vector.backend`（`pgvector` / `elasticsearch`）决定，与检索模式**正交**——三种模式下的「向量」都会路由到所选后端。

* 入库时 embedding **双写两库**，切换后端即时生效，无需重新入库。
* 索引类型 / lists 等建索引参数改动后需点「重建向量索引」。

检索链基于 Spring AI 的 `VectorStore` 抽象（`PgVectorVectorStore` / `ElasticsearchVectorStore` 两个适配器）+ 移植自 Spring AI Alibaba DataAgent 的混合检索范式（`FusionStrategy` / `RrfFusionStrategy` / `AbstractHybridRetrievalStrategy`）。关键词与向量两路 `CompletableFuture` 并行召回。

## 关键参数

```yaml
retrieval:
  mode: hybrid              # "vector" | "hybrid" | "hybrid-rerank"
  top-k: 5
  rrf-k: 60
  recall-size-multiplier: 3      # 每路召回 = topK * 3
  rerank-candidates: 20          # hybrid-rerank 时 RRF 先保留的候选数
  similarity-threshold: 0.4
```

均可在「系统配置」页热更新。

## 检索增强（v2.0.1）

* **多轮查询改写（Query Rewrite）**：多轮对话检索前，用 LLM 结合历史把「它 / 这个」等指代改写成独立 query；仅在有历史且开关开启时触发，失败自动回退原始问题。开关 `retrieval.query-rewrite-enabled`（默认开）。
* **上下文检索（Contextual Retrieval）**：embedding 时给 chunk 拼「文件名 + 章节」前缀 + 跨 chunk 章节追踪（修复章节元数据缺失），让向量携带语境；只改 embedding 输入，`content` 字段不变。开关 `retrieval.contextual-retrieval-enabled`（默认开），改动后需重建向量索引。

## PDF Chunk 策略

针对三种语料类型分别处理：

| 类型 | 处理方式 |
|---|---|
| **数字原生 PDF/DOCX** | Tika 提取文本 → 章节检测（`^第[一二三四五六七八九十百]+章`）→ 1000 字符分块、150 重叠，携带 `{chapter, section, chunk_index}` 元数据 |
| **扫描版 PDF** | Tika 内置 OCR 提取 → 按页边界切分（无结构化标题）→ 更大分块补偿 OCR 噪音，标记 `source_type="scanned"` |
| **双语混合文档** | 不做翻译，保留原文，靠 `text-embedding-v3` 多语言向量天然跨语言检索 |

chunk 元数据（同时写 ES `_source` 与 pgvector `vector_chunks` 表）：

```json
{
  "chunk_id": "uuid",
  "file_name": "compliance-guide-v3.pdf",
  "source_type": "digital",
  "language": "mixed",
  "chapter": "第三章",
  "section": "数据安全要求",
  "content": "...",
  "chunk_index": 12,
  "token_count": 480
}
```

切分参数（`splitMode` / `chunkSize` / `overlap` / `delimiter`）支持上传时配置，`DocumentMeta` 持久化记录每次入库参数。文档管理页可预览 chunk、一键重切分（`PUT /api/documents/{id}`）。
