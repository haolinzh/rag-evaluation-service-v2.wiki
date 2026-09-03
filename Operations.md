# 运维与配置

## 运行时热配置

检索参数、模型选择、生成参数、向量后端、安全阈值、语义缓存、系统提示词均可在「系统配置」页热更新，持久化到 `system_config` 表，**无需重启**。

* 配置存 DB + `ConfigService` 内存覆盖层。
* API Key / 模型变更时 DashScope 模型实例**懒重建**（按 key 判断是否重建）。
* API Key 接口只回显脱敏尾号，永不回显完整值。

## 向量索引重建

索引类型 / lists 等建索引参数改动后需点「重建向量索引」：

```
POST /api/config/rebuild-vector-index
```

按当前配置重新入库 pgvector + ES。

> 注意：`number_of_replicas` 是 ES **动态**设置，改动即时生效，无需重建；而维度 / 索引类型等静态映射改动才需要重建。

## 运维指标面板

主页指标面板 + `GET /api/report/summary` 汇总每请求采集的：

* p50 / p95 延迟（总 / 检索 / 生成分离）
* token 用量（prompt / completion）
* 缓存命中率
* 拒答率
* 答案合规率
* 脱敏次数

CSV 下载：`GET /api/report/csv`（明细行 + 汇总行）。

## 请求日志

* 主页「日志」面板（每 5 秒刷新）+「日志管理」页（全量明细）。
* 以请求为 entry 持久化到 `request_log` 表。
* 字段含义见 [日志字段字典](Log-Fields)。

## 部署

### Docker Compose（全新部署）

```bash
cd rag-evaluation-service-v2
docker-compose up -d --build
```

后端镜像内置 tesseract + `chi_sim`，前端镜像内置 nginx。

### 热替换（改代码后免重建镜像）

后端：

```bash
# 需 JDK 17 编译
JAVA_HOME=/path/to/temurin-17 mvn -q -o clean package -DskipTests
docker cp backend/target/rag-evaluation-service-2.0.1.jar rag-evaluation-service-v2-backend-1:/app/app.jar \
  && docker restart rag-evaluation-service-v2-backend-1
```

前端：

```bash
cd frontend && npm run build
docker cp frontend/dist/. rag-evaluation-service-v2-frontend-1:/usr/share/nginx/html/
```

> 注意 `backend/.dockerignore` 排除了 `target/`，所以不能用 `docker build` 从上下文 COPY jar，需先本地打包再 `docker cp`。

## 常用定位命令

```bash
docker-compose ps                                   # 基础设施健康
curl -s localhost:8080/api/documents               # 文档入库情况
curl -s 'localhost:8080/api/logs?limit=5'          # 单条日志
curl -s localhost:8080/api/report/summary          # 指标汇总
```
