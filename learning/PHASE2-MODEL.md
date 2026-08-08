# Phase 2：Model 层——Agent 的「眼睛和手」

> 前置：Phase 0–1（知道 `query` / `execute_actions` 与 messages）  
> 目标：搞清 LM 响应如何变成 `extra.actions`、observation 如何写回、FormatError 如何反馈重试

## 1. 先读这些文件（顺序）

| 顺序 | 文件 | 看什么 |
|------|------|--------|
| 1 | `models/litellm_model.py` | `query`：API → cost → `_parse_actions` → 组装 assistant |
| 2 | `models/utils/actions_toolcall.py` | 唯一 tool `bash`；`parse_toolcall_actions`；observation 格式化 |
| 3 | `models/litellm_textbased_model.py` | 无 tool-call：regex 抽命令 |
| 4 | `models/utils/actions_text.py` | 文本模式的 parse / `format_observation_messages` |
| 5 | `agents/default.py` 里 `FormatError` 分支与 `execute_actions` | 连续格式错误；真正跑命令的入口 |

可选：`openrouter_*.py` / `portkey_*.py`（同一形状，换网关）。

## 2. 概念澄清：什么是 tool-call

对 Agent 来说，最终都是 `command` → 执行 → observation。叫 **tool-call**，不是因为多了一套插件框架，而是用了 **LLM API 的 function/tool calling 协议**。

| | Text-based | Tool-call |
|--|------------|-----------|
| 请求 | 只发 messages | 额外传 `tools=[BASH_TOOL]` |
| 模型输出 | 自然语言 + markdown/XML 命令块 | 结构化 `tool_calls` |
| 写回 | 通常 `role=user` | `role=tool` + `tool_call_id` |

**「注册 schema」不是单独一步**：就是 `completion(..., tools=[BASH_TOOL])` 时，把工具说明书塞进请求。`BASH_TOOL` 只声明：

```text
name: bash
arguments: { command: string }   # 任意 shell 字符串，不是命令白名单
```

模型怎么知道该写 `ls` / `pytest`？

1. **预训练知识**——本来就会 Unix/bash
2. **Prompt / 任务**——system prompt、issue、环境约束
3. **Tool schema**——只提供「用 bash 这个出口发命令」，不枚举具体命令

分工：

| 谁 | 负责什么 |
|----|----------|
| Agent / config | 说「你有 bash tool」；给任务与规则 |
| 模型 | 自己想出 `command` 字符串 |
| Environment | 在 shell 里真正执行 |

因此：**模型侧的 bash tool call 只是提议**（写在 `response.tool_calls` 里）；**真正跑 bash 的是 `env.execute`**，不在 Model 层。

## 3. 从 query 到执行的完整顺序

```text
Agent.step()
│
├─ 1. Agent.query()
│     └─ model.query(messages)
│           ├─ _prepare_messages_for_api   # 去掉 extra；可选 cache_control
│           ├─ litellm.completion(..., tools=[BASH_TOOL])
│           │     # 把 schema 发给模型；模型返回含 tool_calls 的 response
│           ├─ _calculate_cost(response)
│           ├─ _parse_actions(response)          # ← 解析入口在这里
│           │     └─ parse_toolcall_actions(tool_calls)
│           │           # 校验 name=bash、有 command
│           │           # → [{"command": "...", "tool_call_id": "..."}]
│           └─ 返回 assistant message
│                 （原始 tool_calls + extra.actions / cost / response）
│     └─ add_messages(assistant)
│
└─ 2. Agent.execute_actions(message)
      ├─ for action in extra.actions:
      │     env.execute(action)          # 真跑 shell：action["command"]
      ├─ model.format_observation_messages(...)
      │     # role=tool + tool_call_id + 渲染后的输出
      └─ add_messages(observations...)
```

Agent **不会**自己解析 API response；它只消费 `model.query` 返回的 `extra.actions`。

## 4. API response ≠ `extra.actions`

模型/API **不会**直接返回 `{"command", "tool_call_id"}`。原始形状大致是：

```text
response.choices[0].message.tool_calls = [
  {
    id: "call_abc",
    type: "function",
    function: {
      name: "bash",
      arguments: "{\"command\": \"ls -la\"}"   # JSON 字符串，不是 dict
    }
  }
]
```

`parse_toolcall_actions` 再变成内部 action，塞进 `extra.actions`：

```text
[{"command": "ls -la", "tool_call_id": "call_abc"}]
```

| 层级 | 内容 |
|------|------|
| API response | OpenAI/LiteLLM 的 `tool_calls` |
| `extra.actions` | mini 自己的简化工件：`command` + `tool_call_id` |

解析失败时（无 tool_call / 非 bash / 缺 `command` / JSON 非法）→ `raise FormatError`。

## 5. 两条解析路径

| 路径 | 代表类 | Action 从哪来 | Observation 的 role |
|------|--------|----------------|---------------------|
| Tool-call | `LitellmModel` | `response.tool_calls` → `parse_toolcall_actions` | 通常 `tool`（带 `tool_call_id`） |
| Text-based | `LitellmTextbasedModel` | 正则抽命令（`parse_regex_actions`） | 通常 `user` |

Agent **不关心**走哪条：只要 `model.query` 返回的 dict 里有 `extra.actions`（`[{command, ...}, ...]`）。

**为什么还有 text-based？** 历史兼容（v1 / 早期 SWE-agent）+ 兼容 tool-call 不稳或没有的模型。v2 更推荐 tool-call；text-based 靠 prompt + regex，更脆。读 Phase 2 时默认路径看 `LitellmModel` 即可。

## 6. Cost 怎么算

在 `_parse_actions` **之前**调用 `_calculate_cost`：

1. 默认走 `litellm.cost_calculator.completion_cost(response, model=...)`  
   ——LiteLLM 库函数：用 response 的 usage（token 数）× 价目表，返回 USD float  
   ——不是 mini 自己写的计价公式
2. 结果写入 assistant 的 `extra.cost`，并累加到 `GLOBAL_MODEL_STATS`（可触发全局 limit）
3. 模型未注册 / 算不出 / `cost <= 0`：默认抛错；`cost_tracking: ignore_errors`（或 `MSWEA_COST_TRACKING`）时记 `0.0`
4. **FormatError 时也会先算好 cost** 再塞进 exception messages，保证失败步也记账

OpenRouter 等路径可能直接读 API 返回的 `usage.cost`，不走 litellm 价目表。本地模型可用 `litellm_model_registry` 自定义单价。

## 7. FormatError 与重试

| 层 | 行为 |
|----|------|
| Model | 解析失败 → `raise FormatError(携带 user 提示消息 + cost)` |
| Agent.run | catch → `add_messages`；`n_consecutive_format_errors += 1` |
| 超限 | `max_consecutive_format_errors`（默认 3）→ 追加 `RepeatedFormatError` exit |

注意：格式错**不会**执行命令；提示以 user（或等价）消息进入历史，下一步模型再试。  
任意干净的 `step` 会把连续错误计数清零。

## 8. observation_template 在干什么

配置在 yaml 的 `model.observation_template`（或 ModelConfig 默认值）。常见职责：

- 把 `{returncode, output, exception_info}` 渲染成模型可读文本
- **长输出截断**（如 &gt;10000 字符只留 head/tail）——这是上下文膨胀的主要软刹车之一

Agent 侧：`format_observation_messages(message, outputs, template_vars)`，Model 负责模板细节。

## 9. 发给 API 前会剥掉什么

`_prepare_messages_for_api` 典型处理：

- 去掉每条消息的 `extra`（本地记账 / actions / cost 不上传）
- Anthropic thinking blocks 重排
- 可选 cache control 标记

因此：**trajectory 里的 `extra` 是给调试与 Agent 用的，不是 API 协议的一部分。**

## 10. 动手验收

- [ ] 指出 `BASH_TOOL` 定义位置，并说出唯一参数名；说明它不是命令白名单
- [ ] 用一句话区分：模型侧 `tool_calls` vs `env.execute` 真跑 shell
- [ ] 对照一次 trajectory：assistant 的 `extra.actions` ↔ 下一条 tool/user observation
- [ ] 指出 `_parse_actions` 在 `model.query` 的哪一行被调用
- [ ] 故意让模型输出无 tool-call（或读 FormatError 模板），看 messages 里多了什么提示
- [ ] 对比同一任务：toolcall vs textbased 的 messages 形状差异
- [ ] 说明：为何 `FormatError` 要先把 cost 写进 exception messages；`completion_cost` 依赖什么

## 11. 下一步：Phase 3（Prompt / Config）

精读 `config/mini.yaml`、`config/benchmarks/swebench.yaml`：

- Recommended Workflow  
- 无状态环境约束如何写进 prompt  
- Jinja 变量：`task`、截断、提交指令  

体会：**脚手架极简时，prompt 就是产品设计。**
