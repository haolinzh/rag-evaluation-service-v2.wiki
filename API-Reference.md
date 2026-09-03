# API 接口

> 除 `POST /api/auth/login`、`POST /api/auth/register`、`GET /api/auth/guest-permissions` 外，所有 `/api/**` 需请求头 `Authorization: Bearer <token>`。未认证返回 `401`，无权限返回 `403`。

## 认证

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/auth/login` | 登录，返回 `{"token":"...","user":{...}}` |
| `POST` | `/api/auth/register` | 自助注册（固定「普通员工」角色） |
| `POST` | `/api/auth/logout` | 退出登录（吊销 token） |
| `GET` | `/api/auth/me` | 当前登录用户（含权限码） |
| `GET` | `/api/auth/guest-permissions` | 游客可见权限码集合 |
| `GET` | `/api/auth/permissions` | 权限目录（角色编辑器勾选） |
| `GET/POST` | `/api/auth/users` | 用户列表 / 新建（`user:manage`） |
| `PUT/DELETE` | `/api/auth/users/{id}` | 更新 / 删除用户（`user:manage`） |
| `GET/POST` | `/api/auth/roles` | 角色列表 / 新建 |
| `PUT/DELETE` | `/api/auth/roles/{id}` | 更新 / 删除角色（内置角色禁删） |

## 对话

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/chat` | 多轮问答（`question` / `sessionId` / `mode` / `chatMode`） |
| `POST` | `/api/chat/stream` | 流式问答（SSE：`thinking` / `content` / `done`，agent 模式另有 `tool_call`） |
| `GET` | `/api/chat/history/{sessionId}` | 查询会话历史 |
| `DELETE` | `/api/chat/history/{sessionId}` | 删除会话历史 |

## 文档

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/documents/upload` | 上传文档（multipart，可带 `splitMode` / `chunkSize` / `overlap` / `delimiter`） |
| `GET` | `/api/documents` | 文档列表 |
| `DELETE` | `/api/documents/{id}` | 删除文档 |
| `PUT` | `/api/documents/{id}` | 重切分文档（重建向量） |
| `GET` | `/api/documents/{id}/chunks` | 文档 chunk 预览 |

## 日志与指标

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/logs?limit=100` | 请求日志列表 |
| `DELETE` | `/api/logs` | 清空日志 |
| `POST` | `/api/cache/clear` | 清空语义缓存 |
| `GET` | `/api/report/csv` | 下载运维指标 CSV |
| `GET` | `/api/report/summary` | 指标汇总 |

## 配置

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/config` | 读取运行时配置 |
| `PUT` | `/api/config` | 更新运行时配置（热更新） |
| `PUT` | `/api/config/mode` | 快速切换检索模式 |
| `PUT` | `/api/config/apikey` | 设置/清除 API Key |
| `PUT` | `/api/config/websearch/enabled` | 切换联网全局开关 |
| `PUT` | `/api/config/websearch/apikey` | 设置/清除 Bocha Key |
| `POST` | `/api/config/rebuild-vector-index` | 重建向量索引 |

## 评测

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/evaluation/questions` | 读取测试集 |
| `POST` | `/api/evaluation/questions` | 新增测试题 |
| `PUT/DELETE` | `/api/evaluation/questions/{id}` | 更新 / 删除测试题 |
| `POST` | `/api/evaluation/run` | 一键评测（SSE） |
| `GET` | `/api/evaluation/history` | 历史测评列表 |
| `GET` | `/api/evaluation/history/{id}` | 某次测评完整报告 |
| `GET` | `/api/evaluation/status` | 是否正在评测 |
| `POST` | `/api/evaluation/cancel` | 取消后台评测 |

## Demo

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/demo/init` | 一键初始化演示数据（SSE：入库演示文档 → 创建 RBAC → 触发测评，`config:edit`） |

## 问答示例

```bash
curl -X POST localhost:8080/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"什么是 RAG？","sessionId":"test-1","mode":"hybrid"}'
```

响应：

```json
{
  "content": "RAG 即检索增强生成……",
  "retrievalMode": "hybrid",
  "sources": [
    { "fileName": "intro.pdf", "snippet": "...", "score": 0.0325, "sourceType": "digital" }
  ],
  "refusal": false,
  "refusalReason": null
}
```
