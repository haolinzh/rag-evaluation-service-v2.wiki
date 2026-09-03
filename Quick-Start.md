# 快速开始

## 1. 前置条件

* Docker Desktop（或 Docker Engine + Compose）
* 一个百炼 DashScope API Key（[申请地址](https://bailian.console.aliyun.com/)）

## 2. 配置 API Key

二选一：

**方式 A：环境变量（本地部署）**

```bash
cp .env.example .env
# 编辑 .env，填入 DASHSCOPE_API_KEY=sk-xxxx
```

> `.env` 已被 `.gitignore` 忽略，不会提交到仓库。

**方式 B：系统配置页（面向最终使用者，免改文件）**

启动后打开 `http://localhost:3000` →「系统配置」→「API Key」卡片，粘贴 Key 点「保存 Key」即时生效。

* 两种方式均持久化；**UI 配置写入 `system_config` 表（`dashscope.api-key`），优先级高于环境变量**，清除后回退到 `.env`。
* 接口只回显脱敏尾号（如 `sk-****550e`），永不回显完整 Key。

## 3. 一键启动

```bash
cd rag-evaluation-service-v2
docker-compose up -d --build
```

一次启动五个容器：

| 服务 | 端口 |
|---|---|
| PostgreSQL (pgvector) | 5432 |
| Elasticsearch | 9200 |
| Redis | 6379 |
| 后端（内置 tesseract + chi_sim） | 8080 |
| 前端（nginx 托管 + 反代 /api） | 3000 |

宿主机只需 Docker，无需 JDK / Node / tesseract。首次启动自动执行 `init-db.sql` 建表与 IVF-Flat 索引。

验证健康状态：

```bash
docker-compose ps
```

## 4. 语料入库

* **手动上传**：左侧「文档上传」按钮，支持 PDF / DOCX / TXT。数字原生 PDF 走文本提取，扫描版自动 OCR，均标记 `source_type`。
* **测评前自动入库**：`test-docs/` 预置 8 份 case study 语料，只读挂载到容器 `/data/corpus`。点击「测评」时后端自动检查缺失语料并解析/分块/向量化双写。

## 5. 一键初始化 Demo 数据（可选）

新用户想快速看到完整效果，可在「系统配置」页顶部点「一键初始化」：

* 自动入库演示文档并分块（已存在则跳过）
* 创建演示权限 / 角色 / 用户（账号 `demo` / `demo123`）
* 触发一次测评

等价接口：`POST /api/demo/init`（SSE）。重复执行安全（幂等）。

## 6. 访问前端

浏览器打开 `http://localhost:3000`。

默认管理员账号：

| 账号 | 密码 | 角色 |
|---|---|---|
| `admin` | `admin` | 管理员（全部权限） |

登录后可在「用户管理」「角色管理」新增用户、分配角色；也支持自助注册（固定「普通员工」角色，防提权）。

## 7. 常用命令

```bash
# 基础设施健康
docker-compose ps

# 文档入库情况
curl -s localhost:8080/api/documents

# 指标汇总
curl -s localhost:8080/api/report/summary

# 单次问答（观察 retrievalMode / refusal / sources）
curl -s -X POST localhost:8080/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"什么是RAG？","sessionId":"debug-1","mode":"hybrid"}'
```

> 详见 [API 接口](API-Reference)。
