# 故障排查

按症状分类的排查路径。

## 1. 后端启动失败

| 症状 | 排查 |
|---|---|
| `TypeTag :: UNKNOWN` / Lombok 报错 | JDK 版本过高，必须 JDK 17：`export JAVA_HOME=/path/to/temurin-17` |
| `MissingProjectException` | 当前目录不在 `backend/`，先 `cd backend` |
| 启动即 DashScope 401 | `DASHSCOPE_API_KEY` 未设置或过期（容器模式检查 `.env`） |
| `Connection refused` to 5432/9200/6379 | 基础设施未启动：`docker-compose up -d` |
| 容器起不来 / 端口占用 | `docker compose logs backend`；8080 被占改 `docker-compose.yml` 的 `ports` |

## 2. 检索 / 回答质量

| 症状 | 排查 |
|---|---|
| 回答「知识库中暂无相关信息」 | 检查 `retrieval.similarity-threshold` 是否过高；或语料未入库（`GET /api/documents` 看文档/chunk 数） |
| 拒答偏多 | `safety.min-similarity` / `safety.out-of-scope-threshold` 过高，可临时关越界闸门对比 |
| 命中文档与问题无关 | chunk 过大/过小，看 `GET /api/documents/{id}/chunks` 预览，调整 chunkSize/overlap |
| 来源为空但答案存在 | 命中旧版纯文本缓存（无 sources），清缓存 `POST /api/cache/clear` |

## 3. 成本 / 延迟异常

| 症状 | 排查 |
|---|---|
| 延迟突然升高 | 看 `GET /api/report/summary` 的 p95 与 missP95；分离检索/生成耗时 |
| 精排配额告警 | 临时改用 `hybrid` 模式（不精排） |
| 重复问题仍走生成 | 语义缓存未命中，检查 Redis 连接与 `cache.semantic.similarity-threshold` |

## 4. 日志与指标

| 症状 | 排查 |
|---|---|
| 日志面板无数据 | `GET /api/logs?limit=10` 直接看；检查 `request_log` 表 |
| CSV 下载为空 | 无请求记录时返回 `No data available.`，先发几次问答 |
| 结构化日志无 traceId | 确认走 `logback-spring.xml` 且 MDC 已写入 |

## 5. 扫描件 OCR

| 症状 | 排查 |
|---|---|
| 扫描件 chunk 数为 0 | 仅文本层为空的 PDF 才走 OCR，确认 `ocr.enabled=true` |
| OCR 出来是英文乱码 | 语言包未生效：`docker exec rag-evaluation-service-v2-backend-1 tesseract --list-langs` 应有 `chi_sim` |
| `source_type` 仍是 `digital` | 走了文本提取而非 OCR 分支，确认 PDF 确实无文本层 |

## 6. 常用定位命令

```bash
docker-compose ps                                   # 基础设施健康
curl -s localhost:8080/api/documents               # 文档入库情况
curl -s 'localhost:8080/api/logs?limit=5'          # 单条日志
curl -s localhost:8080/api/report/summary          # 指标汇总

# 单次问答（观察 retrievalMode / refusal / sources）
curl -s -X POST localhost:8080/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"什么是RAG？","sessionId":"debug-1","mode":"hybrid"}'
```
