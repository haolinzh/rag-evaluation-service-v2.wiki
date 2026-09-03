# RAG 评测服务 v2

企业级 RAG（检索增强生成）问答与评测系统。在检索、安全、权限、评测、运维五个维度对传统 RAG 做了工程化加固，并支持 **Workflow / Agent 双对话模式**。

> 本仓库是 [rag-evaluation-service](https://github.com/haolinzh/rag-evaluation-service) 的 v2 迭代版，在原 case study 交付版本基础上继续演进。
> 交付基线：tag [`v1.0-delivery`](https://github.com/haolinzh/rag-evaluation-service-v2/tree/v1.0-delivery)（commit `d29e8eb`），后续功能迭代在 `main` 分支进行。

## 项目核心介绍

`rag-evaluation-service-v2` 是一套面向企业知识库的 RAG 问答与评测系统，把「文档入库 → 混合检索 → 安全生成 → 质量评测」串成一条可落地、可度量、可运维的闭环。它沿原 [rag-evaluation-service](https://github.com/haolinzh/rag-evaluation-service)（v1 case study 交付版）的工程化方向继续演进，重点补齐四个维度的能力：

| 维度 | 内容 |
|---|---|
| **检索质量** | 混合检索（BM25 + 向量 + 精排）+ 多轮查询改写 + 上下文检索 |
| **安全合规** | 四级安全闸门 + PII 脱敏 + RBAC 权限与文档可见性隔离 |
| **评测反馈** | 一键三模式横向对比 + 5 项质量指标 + LLM-as-Judge |
| **可运维** | 运行时热配置 + 语义缓存 + 请求日志 + 运维指标面板 |

> 因此当前是**两个独立项目**：[`rag-evaluation-service`](https://github.com/haolinzh/rag-evaluation-service)（v1）停在 case study 交付基线 `v1.0-delivery`（commit `d29e8eb`）；本仓库 `rag-evaluation-service-v2`（v2）在 `main` 分支持续迭代。

## 一句话定位

「混合检索（BM25 + 向量 + 精排）+ 四级安全闸门 + RBAC 权限 + PII 脱敏 + 一键评测」的全链路 RAG 服务，后端 Spring Boot + Spring AI Alibaba，前端 React + Ant Design，Docker 一键部署。

## 核心特性速览

| 能力 | 说明 |
|---|---|
| **混合检索** | ES BM25 关键词 + 向量语义并行召回，RRF 融合，可选 `qwen3-rerank` 精排 |
| **三种检索模式** | `vector` / `hybrid` / `hybrid-rerank` 运行时切换，用于评测对比 |
| **向量库可切换** | pgvector / Elasticsearch dense_vector 双写，运行时切换免重建 |
| **Agent 对话** | 「检索知识库」与「联网搜索」作为 tool 交给 LLM 自主决策循环 |
| **安全拒答** | 提示注入防御 → 关键词黑名单 → 相似度阈值 → 越界检测，四级闸门 |
| **PII 脱敏** | 身份证 / 手机号 / 邮箱中段星号掩码 |
| **RBAC** | 用户-角色-权限三层模型 + 文档四档可见性 + BCrypt / Bearer Token 无状态鉴权 |
| **语义缓存** | Redis 缓存归一化问题，命中直接返回，降本提速 |
| **多轮查询改写** | 检索前结合历史把「它 / 这个」等指代改写成独立可检索 query（运行时开关，失败自动回退） |
| **上下文检索** | embedding 拼「文件名 + 章节」前缀 + 跨 chunk 章节追踪，提升语义召回（默认开） |
| **Demo 一键初始化** | 配置页一键完成「入库演示文档 → 创建 RBAC → 触发测评」，幂等可重复 |
| **一键评测** | 三模式横向对比 + 5 项质量指标 + LLM-as-Judge，SSE 实时进度 |
| **运行时热配置** | 检索 / 模型 / 安全 / 缓存参数免重启热更新 |
| **流式输出** | 思考过程 + 回答 SSE 逐 token 返回 |

## 技术栈

| 层 | 技术 |
|---|---|
| 后端 | Spring Boot 3.5.16 (Java 17) + Spring AI Alibaba 1.1.2.3 |
| 大模型 | DashScope：`qwen-turbo`(对话) + `text-embedding-v3`(向量 1024 维) + `qwen3-rerank`(精排) |
| 检索 | Elasticsearch 8.13.4 (BM25 + dense_vector) + PostgreSQL 16 pgvector |
| 缓存 | Redis 7 |
| 前端 | React 18 + TypeScript + Vite + Ant Design 5 |

## 页面导航

* [快速开始](Quick-Start) — 环境准备、一键启动、语料入库
* [架构总览](Architecture) — 系统架构、数据流、关键设计取舍
* [混合检索与 RRF](Hybrid-Retrieval) — 三种检索模式、RRF 融合、向量库切换
* [Agent 对话模式](Agent-Mode) — tool-use 循环、安全边界、SSE 事件
* [安全与权限](Security-RBAC) — 四级闸门、PII、RBAC、文档可见性
* [一键评测](Evaluation) — 评测指标、LLM-as-Judge、历史回看
* [运维与配置](Operations) — 热配置、索引重建、部署
* [日志字段字典](Log-Fields) — `request_log` 字段与 CSV 列
* [成本与模型选型](Cost-Models) — 模型权衡、成本估算、延迟实测
* [故障排查](Troubleshooting) — 按症状分类的排查路径
* [API 接口](API-Reference) — 全部 REST / SSE 接口
