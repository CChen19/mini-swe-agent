# Phase 4：扩展模式——子类与换后端

> 前置：Phase 0–3  
> 目标：搞清如何在**不重写主循环**的前提下加人机交互、换执行环境；体会 Protocol + 继承的扩展面

## 1. 先读这些文件（顺序）

| 顺序 | 文件 | 看什么 |
|------|------|--------|
| 1 | `agents/interactive.py` | override `query` / `execute_actions` / `add_messages` |
| 2 | `agents/utils/prompt_user.py` | 多行输入等 HITL 辅助 |
| 3 | `environments/docker.py` | `execute` 如何变成 `docker exec`；同样的 `_check_finished` |
| 4 | `docs/advanced/cookbook.md` | 官方组合配方 |
| 5 | `run/mini.py`（浏览） | 生产入口如何选型 Interactive / Docker |

## 2. InteractiveAgent：只改钩子

「钩子」= 主循环会调用、子类可覆盖的方法，而不是重写 `run`。`DefaultAgent.run` 大致是：

```text
while True:
    step()          # → execute_actions(query())
```

`query` / `execute_actions` / `add_messages` 就是钩子；骨架不变，子类只换工位怎么干活。`DefaultAgent.query` 注释也写了 `Override to add hooks.`。

主循环仍在 `DefaultAgent.run`。Interactive 典型扩展点：

| 方法 | 扩展做什么 |
|------|------------|
| `add_messages` | 打印到终端（Rich），再 `super()` |
| `query` | `human` 模式：用户命令伪装成带 `extra.actions` 的消息；限额时询问是否继续 |
| `step` | `Ctrl+C` 后可输入评论 / 切模式 |
| `execute_actions` | `confirm` 模式：非白名单命令先确认；处理 slash 命令；`confirm_exit` |

三种模式是最显眼的执行策略，但 Interactive **不只是加三个 mode**——还包括上述 HITL（打印、超限询问、中断、确认退出）以及 `/u` `/c` `/y` `/h` `/m` 等 slash 命令。更准确：用子类钩子把人塞进 loop；三种 mode 是其中一层策略。

| 模式 | 行为 |
|------|------|
| `human` | 人直接下 bash，跳过 LM（或与 slash 命令切换） |
| `confirm` | LM 提议 → 人确认（白名单 regex 可免确认） |
| `yolo` | LM 提议直接执行 |

设计课：`raise UserInterruption(...)` 复用同一套异常控制流，不必改 `run` 的 while 结构。

## 3. 换 Environment：Agent 几乎不动

沙箱靠 Environment 后端实现，不是写死在 Agent 里。Docker 是最常见的沙箱，但不是唯一：

| Environment | 隔离 |
|-------------|------|
| `LocalEnvironment` | 无沙箱，本机直接跑 |
| `DockerEnvironment` | 容器（最常见） |
| `SingularityEnvironment` | 容器/沙箱目录 |
| `BubblewrapEnvironment` | Linux 轻量沙箱 |
| `Swerex*`（Docker/Modal） | 远程/更重沙箱 |

Agent 只认 `execute({"command": ...})`；换后端不必改主循环。文档里说的「沙箱」默认多指 Docker。

```text
LocalEnvironment.execute
  → subprocess / Popen

DockerEnvironment.execute
  → docker exec ...（同一 action dict，同一 output 形状）
  → _check_finished 同样 raise Submitted
```

| 不变 | 变 |
|------|----|
| `action={"command": ...}` | 进程落在哪台机器 / 哪个容器 |
| `{output, returncode, exception_info}` | 镜像、挂载、工作目录 |
| magic string 提交协议 | 网络与安全边界 |

这就是「无状态子进程」的红利：换后端 ≈ 换 `execute` 实现。

## 4. 官方扩展套路（cookbook 摘要）

常见组合：

```text
DefaultAgent + LitellmModel + LocalEnvironment     # 最小
InteractiveAgent + ... + DockerEnvironment         # 安全确认 + 沙箱
评测 Run + swebench.yaml + Docker                  # harness
```

自己扩展时按**代价从低到高**选切入点（不是「写 Agent 必须逐步走完」；上一层能解决就别动下一层）：

1. **改 yaml**（策略）— 成本最低  
2. **子类 Agent**（钩子：query / execute_actions）  
3. **新 Environment / Model**（满足 Protocol）  
4. 最后才改 `DefaultAgent.run` 主循环

能用 yaml 解决就别写子类；能靠钩子解决就别动 `run`。

## 5. 动手验收（选一完成即可）

**A. 子类打点**

```python
class LoggingAgent(DefaultAgent):
    def query(self) -> dict:
        msg = super().query()
        print("actions:", msg.get("extra", {}).get("actions"))
        return msg
```

- [ ] 跑一小任务，确认每步打印 actions，且提交仍正常

**B. 危险命令拦截**

- [ ] 在 `execute_actions` 里对匹配 `rm -rf` 等的命令 `raise` 或改写为确认流  
- [ ] 说明你选的是「拦在 Agent」还是「拦在 Env」，以及为什么

**C. 换 Docker**

- [ ] 读懂 `docker.py` 的 execute 参数如何拼命令  
- [ ] 能说明 Local vs Docker 对 Agent 代码的差异应接近于零

## 6. Phase 4 验收清单

- [ ] 能说明「钩子」是什么、Interactive 覆盖了哪些方法、没动哪个主循环
- [ ] 能说明三种 mode 的差异，以及 Interactive 不止这三个 mode
- [ ] 能画出 Local / Docker（及其他 Env）在 Protocol 层面的相同点；知道沙箱不唯一等于 Docker
- [ ] 知道扩展优先级：yaml → 子类 → 新后端 → 改 run（能上层解决就不动下层）

## 7. 下一步：Phase 5（对照完整 SWE-agent，可选）

对比工具集、history processor、ACI、有状态 shell 等，做一张对照表；再扫 `run/benchmarks/` 分清 scaffold vs harness。
