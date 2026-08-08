# Phase 6：毕业项目——自己写一个 &lt;300 行 mini-agent

> 前置：Phase 0–4（Phase 5 可选）  
> 目标：不抄仓库大段代码，独立实现最小闭环，证明已吃透设计

可放在仓库外任意目录；不必 PR 回本项目。

## 1. 必须具备的能力

| 能力 | 最低标准 |
|------|----------|
| `run` / `step` / `query` / `execute` | 有清晰主循环 |
| Action 解析 | tool-call **或** regex 二选一即可 |
| 结束条件 | magic string / 特殊命令 / 异常退出，一种即可 |
| Trajectory | 保存 messages（JSON 即可） |
| 限额 | 至少 step 或 cost/次数 一种上限 |

建议总代码 **&lt;300 行**（不含测试与超长 prompt 字符串）。

## 2. 推荐骨架（对照 Phase 0）

```text
messages = [system, user(task)]
while True:
    try:
        assistant = query_lm(messages)      # + parse actions
        messages.append(assistant)
        for action in actions:
            output = execute(action)        # subprocess
            messages.append(observe(output))
            if is_submit(output):
                raise Submitted(...)
    except Submitted as e:
        messages.append(e.exit_message)
        break
    except FormatError as e:
        messages.append(e.hint_message)
save(messages)
```

对照检查表：

- [ ] 是否线性 append（没有隐藏平行状态）  
- [ ] 执行是否无状态子进程  
- [ ] 结束是否走异常或等价的单一出口  
- [ ] trajectory 是否 ≈ 发给 LM 的 messages  

## 3. 选题建议（选一）

1. **本地文件小助手**：任务如「创建 fib.py 并写 pytest」  
2. **只读调研 Agent**：只能 `ls`/`cat`/`rg`，最后提交总结  
3. **带 confirm 的 Interactive 迷你版**：执行前 y/n  
4. **双后端**：`LocalEnv` + 假的 `FakeEnv`（固定输出），证明 Protocol 可插拔  

## 4. 与本仓库对照复习

做完后打开官方实现，逐项对比：

| 你的实现 | 对照文件 |
|----------|----------|
| 主循环 | `agents/default.py` |
| 提交检测 | `environments/local.py` `_check_finished` |
| 解析 | `models/utils/actions_toolcall.py` 或 `actions_text.py` |
| 拼装入口 | `run/hello_world.py` |
| 策略文本 | `config/mini.yaml` |

问自己：多出来的代码是在解决真实问题，还是在重新引入 mini 故意删掉的复杂度？

## 5. 验收清单

- [ ] 能跑通一个端到端小任务并生成 trajectory JSON  
- [ ] 代码 &lt;300 行，且别人能在 30 分钟内读懂  
- [ ] 口头讲清：messages 每步如何增长、如何提交、格式错如何恢复  
- [ ] 指出至少 2 处你「故意做成和 mini 一样简单」的设计  
- [ ] （加分）用子类或第二 Environment 证明可扩展，且未改主循环

## 6. 学完之后

你可以：

- 回头改本仓库的 yaml / 子类做实验  
- 把毕业项目当微调数据生成器（线性 trajectory 很适合）  
- 再读完整 SWE-agent，只会觉得「复杂层」边界更清晰  

若某阶段验收有卡点，回到对应 `learning/PHASE*.md` 的「先读这些文件」重走一遍链路即可。
