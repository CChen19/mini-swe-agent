# Phase 0：心智模型与控制流

> 前置：仓库已克隆；不必先跑通 API  
> 目标：能不看代码说出 `run → step → query → execute_actions → exit`，以及「提交任务时发生了什么」

官方对照：

- 教程：[minimal-agent.com](https://minimal-agent.com/)
- 控制流图：`docs/advanced/control_flow.md`
- 源码：`src/minisweagent/agents/default.py`

## 1. 先读这些文件（顺序）

| 顺序 | 文件 | 看什么 |
|------|------|--------|
| 1 | [minimal-agent.com](https://minimal-agent.com/) | 50 行原型：`while` + messages + parse + execute |
| 2 | `docs/advanced/control_flow.md` | 官方 mermaid 与异常族说明 |
| 3 | `agents/default.py` | `run` / `step` / `query` / `execute_actions`（约 190 行） |
| 4 | `exceptions.py` | `InterruptAgentFlow` 及其子类 |
| 5 | `AGENTS.md` | 目录职责与项目哲学 |

## 2. 一句话心智模型

Agent = **大循环 + 线性 messages**：

```text
prompt → LM 提议 action → 执行 → 把输出塞回 messages → 再问 LM → …
```

mini 刻意只做三件事：查 LM、解析 action、用 bash 执行。没有复杂工具集 / 状态机。

组件组合：

```text
Agent（控制流） × Model（调 LM） × Environment（执行） × Run（入口）
```

## 3. 调用链（心脏）

```text
run(task)
  → 渲染 system + instance prompt，写入 messages
  → while True:
       step()
         = execute_actions(query())
              query: 限额检查 → model.query(messages) → 追加 assistant
              execute_actions: env.execute(actions) → format_observation → 追加 observation
       catch InterruptAgentFlow → add_messages(*e.messages)
       if messages[-1].role == "exit": break
  → return last.extra  # exit_status, submission
```

核心只有一行：

```python
def step(self) -> list[dict]:
    return self.execute_actions(self.query())
```

| 方法 | 职责 | 一对一关系 |
|------|------|------------|
| `run` | 初始化 messages，循环 `step`，直到 `role="exit"` | 一次任务 |
| `step` | 一轮「问 LM + 执行」 | = 1 次 `query` + 1 次 `execute_actions` |
| `query` | 查限额 → 调 Model → 记账 + 追加 assistant | 每步一次 LM 调用 |
| `execute_actions` | 对 `extra.actions` 逐个 `env.execute`，再格式化 observation | 一条回复里可有多条 action |

## 4. messages 里有什么

| role / 概念 | 谁写的 | 含义 |
|-------------|--------|------|
| `system` | `run()` 开头 | 人设、规则、怎么提交 |
| `user`（初始） | `run()` 开头 | 任务描述 |
| `assistant` | `query()` | LM 回复 + 想跑的 bash（`extra.actions`） |
| observation | `execute_actions()` | 命令输出；role 可能是 `tool`（tool-call）或 `user`（文本模式） |
| `exit` | 异常 / 提交路径 | 结束标记；`run` 见此即 break |

**下一 step 看到的是整份历史**，不是只看最新 observation：

```text
system + 初始 user + (assistant + observation) × N
```

没有 history 压缩——这是刻意取舍（见 §7）。

## 5. 用异常做控制流

所有可预期中断继承 `InterruptAgentFlow`，并**随身带着要写入 trajectory 的 messages**：

| 异常 | 何时 |
|------|------|
| `Submitted` | 任务完成（环境检测到 magic string） |
| `LimitsExceeded` / `TimeExceeded` | 超步数 / 费用 / 墙钟时间 |
| `FormatError` | LM 输出格式不对（可累计 → `RepeatedFormatError`） |
| `UserInterruption` | 人打断 |

`run` 里 catch → `add_messages` → 看最后一条是不是 `exit`。比传 flag 更易扩展：子类只要 `raise` 就能打断主循环。

## 6. 自检：提交任务时发生了什么

1. Prompt（YAML）告诉模型：结束时跑  
   `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT`（后面可跟 patch 等内容）
2. Model 解析出 bash action → `execute_actions` → `env.execute`
3. Environment `_check_finished`：输出**第一行**是该 magic string 且 `returncode==0` → `raise Submitted(role="exit", …)`  
   第一行之后的内容当作 `submission`
4. `run` catch → 把 exit 消息 append 进 messages
5. 发现 `messages[-1].role == "exit"` → break，返回  
   `{"exit_status": "Submitted", "submission": ...}`

## 7. 设计取舍（Phase 0 要记住的）

| 选择 | 含义 | 代价 |
|------|------|------|
| 唯一工具 = bash | 不堆自定义 tool | 模型要用 shell 自己完成一切 |
| 线性 message 历史 | trajectory ≈ 发给 LM 的 messages | 上下文随步数变长，无摘要 |
| 无状态 `subprocess.run` | 每次命令独立 | `cd` / env 不持久（用绝对路径） |
| 异常做控制流 | 易扩展 | 要习惯 `raise Submitted` 这种写法 |
| observation 截断 | 单条输出 &gt;10k 只留头尾 | 不裁整段历史 |

## 8. Phase 0 验收清单

- [ ] 能用自己的话复述「Agent = 循环 + messages」
- [ ] 能画出 `run → step → query → execute_actions → exit`
- [ ] 知道一步里 `query` 与 `execute_actions` 各调用一次
- [ ] 知道 assistant / user / observation / exit 各自是什么
- [ ] **不看代码**能说出提交路径（magic string → `Submitted` → exit）
- [ ] 知道为何用异常而不是 flag

## 9. 下一步：Phase 1（Hello World 串起来）

精读：

1. `run/hello_world.py` — 如何组装 Agent / Model / Env  
2. `environments/local.py` — bash 如何执行、如何 `Submitted`  
3. `exceptions.py` — 再过一遍控制流异常族  
4. `config/default.yaml` 或 `mini.yaml` — prompt 里藏了什么策略  

动手：跑一个极小任务，打开 trajectory JSON，对照 messages。
