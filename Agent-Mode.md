# Agent 对话模式

「Workflow / Agent」可切换。Agent 模式下，把「知识库检索」与「联网搜索」作为两个 tool 交给 LLM 自主决策循环，而非走固定的 workflow 流水线。

## Workflow vs Agent

| | Workflow | Agent |
|---|---|---|
| 检索时机 | 固定流程，先检索再生成 | LLM 自主决定是否检索、检索几次 |
| 联网 | 置信度不足时自动兜底 | 作为 `search_web` tool 由 LLM 决策 |
| 安全/脱敏 | 代码层执行 | **仍在代码层执行，不作为 tool 暴露** |
| 调用次数 | 单次 LLM 调用（`llmCallCount=1`） | 工具循环 ≥2 次 |

## 工具循环机制

两个 tool：

1. `search_knowledge_base(query)` — 检索知识库，返回相关文档片段
2. `search_web(query)` — 联网搜索最新信息

循环流程：

```
SystemPrompt + 用户问题
        │
        ▼
LLM 调用 ──► 有 tool_call？
   │            │ 是
   │            ▼
   │      执行工具（检索 / 联网）
   │            │
   │            ▼
   │      ToolResponse 回填消息
   │            │
   └────────────┘ 循环（最多 agent.max-iterations 次）
        │ 否
        ▼
   返回最终回答
```

关键参数（可在系统配置热更新）：

```yaml
agent:
  model: qwen-plus        # tool-calling 更稳定
  max-iterations: 5
  chunk-limit: 5          # 每次检索返回给 LLM 的 chunk 上限
```

## 严格调用规则（系统提示词内置）

* 先调用 `search_knowledge_base`。
* 若知识库返回「没有检索到相关内容」或内容不足，**必须**继续调用 `search_web`，不得直接结束。
* 只有当 `search_web` 也返回「没有结果」或「无联网权限」时，才可说明「该知识库中暂无相关信息」。
* 最终回答严格基于工具返回内容，并注明信息来源文件名。

## 安全边界

提示注入防御、关键词黑名单、PII 脱敏**始终在代码层执行**——tool 只做检索。这样无论 LLM 怎么调用 tool，安全检查都不可被绕过。详见 [安全与权限](Security-RBAC)。

## SSE 事件

Agent 模式下流式接口额外返回 `tool_call` 事件，实时展示工具调用步骤：

```json
{ "type": "tool_call", "tool": "search_knowledge_base", "query": "Spring AI" }
```

完整事件序列：`tool_call`（每次调用）→ `content`（逐 token）→ `done`（结束）。

## 联网权限

联网 tool 是否可用取决于：

* 全局开关 `web.search.enabled`
* 用户权限 `chat:web`
* 前端「自动 / 联网 / 仅知识库」三档切换

三者同时满足才允许联网。
