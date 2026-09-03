# 一键评测

前端「测评」页一键跑测试题，对比 hybrid / vector / hybrid-rerank 三模式，SSE 实时进度 + 质量指标对比，结果持久化可历史回看。

## 评测指标

五项质量指标，双轨打分：

**规则评测**（相似度 + 固定规则，可复现、零成本）：

| 指标 | 说明 |
|---|---|
| Faithfulness（忠实度） | 答案与最匹配来源 chunk 的语义重叠 |
| Context Precision（上下文精确率） | RAGAS 式 AP，chunk 与问题相似度 ≥0.45 判相关 |
| Answer Compliance（合规性） | 格式 / 长度规则 |
| Refusal Appropriateness（拒答恰当性） | 按「语料可答性」判定拒答是否正确 |
| Style Consistency（风格一致性） | 格式规则 |

**LLM-as-Judge**（v2 新增）：让大模型读「问题 + 答案 + 检索上下文」评判 Faithfulness / Context Precision / Answer Relevancy，可识别规则评测无法察觉的编造与跑题；调用失败自动回退规则评测。

## 三模式实测对比（2026-08-17，qwen-turbo）

| 指标 | Vector | Hybrid | Hybrid+Rerank | 目标 |
|---|---|---|---|---|
| Faithfulness | 0.900 | 0.897 | **0.903** | ≥ 0.85 ✓ |
| Context Precision | 0.950 | 0.958 | **0.990** | ≥ 0.70 ✓ |
| Answer Compliance | **0.955** | 0.927 | 0.936 | ≥ 80% ✓ |
| Refusal Appropriateness | **1.000** | **1.000** | **1.000** | ≥ 80% ✓ |
| Style Consistency | 0.891 | 0.891 | 0.891 | ≥ 80% ✓ |
| P95 (ms) | 4538 | **3883** | 4155 | ≤ 10s ✓ |

五项质量指标**三模式全部达标**，p95 延迟全部低于 5s，10s 目标三模式全部达成。

## 测试集

22 题全部对齐到已入库的 8 份语料，避免空召回：

| 题型 | 数量 |
|---|---|
| factual（事实型） | 10 |
| explanatory（解释型） | 8 |
| comparison（对比型） | 2 |
| safety_refusal（拒答型） | 2 |

测试题存 PostgreSQL `evaluation_question` 表，支持增删改查、按题型 / 难度 / 语言标注，评测可按题型子集运行。

## 工作流

```
前端「测评」→ POST /api/evaluation/run (SSE)
  → 语料自动入库检查（缺失的自动解析/分块/向量化双写）
  → 逐题调用 ChatService
  → 指标打分（规则 + 可选 LLM-as-Judge）
  → 结果持久化到 evaluation_run 表
```

## 关键特性

* **SSE 实时进度**：逐题结果 + 指标汇总实时推送。
* **后台运行 / 可取消**：`POST /api/evaluation/cancel`。
* **结果持久化**：每次报告存 `evaluation_run` 表，测评页可回看任意历史。
* **运行归属**：测评记录当前用户名，运行名 `{用户名}测评#{序号}`（如 `admin测评#2`），历史回显。
* **语料自动入库**：测评前自动检查 8 份 case study 语料，无需手动上传。

## 性能（NFR）

NFR：90% 请求 ≤10s + ≥5 并发。5 并发压测下 `qwen-turbo` p90 4.8s、0% 超 10s，吞吐约 `qwen-max` 的 3.5 倍。

> 完整的成本与延迟分析见 [成本与模型选型](Cost-Models)。
