# Phase 1：Hello World——把三件套串起来

> 前置：Phase 0 心智模型已通  
> 目标：搞清一次任务如何从 CLI 拼出 Agent / Model / Env，以及 local 环境如何执行与提交

## 1. 先读这些文件（顺序）

| 顺序 | 文件 | 看什么 |
|------|------|--------|
| 1 | `run/hello_world.py` | 最小拼装：`DefaultAgent(LitellmModel, LocalEnvironment, **yaml)` |
| 2 | `environments/local.py` | `execute` → `subprocess` → `_check_finished` → `Submitted` |
| 3 | `exceptions.py` | `Submitted` / `FormatError` / `LimitsExceeded` |
| 4 | `config/default.yaml`（`agent` 段） | `system_template` / `instance_template` 从哪来 |
| 5 | `__init__.py` | `Model` / `Environment` / `Agent` Protocol；`package_dir` |

对照：`run/mini.py`（生产向 CLI，更完整）。

## 2. 端到端：hello_world 组装

```text
typer main(-t task, -m model_name)
  → LitellmModel(model_name=...)
  → LocalEnvironment()
  → yaml 读 config/default.yaml["agent"]  # system/instance 模板等
  → DefaultAgent(model, env, **agent_config)
  → agent.run(task)
```

关键点：

- **Run 脚本负责选型**：换 Docker / 换 Model，改入口即可，不必改 `DefaultAgent`。
- Config 用 `yaml.safe_load(...)["agent"]` 解包进 `AgentConfig`（Pydantic）。
- `package_dir` 指向 `src/minisweagent/`，用来定位内置 yaml。

### 2.1 LocalEnvironment 如何被调用

分两段：**入口拼装一次**，**循环里反复 execute**。

**拼装**：`hello_world` 把 `LocalEnvironment()` 传给 `DefaultAgent`，存成 `self.env`。

**执行**：`run(task)` → 循环 `step()`：

```text
run(task)
  → step()
      → query()              # model.query → assistant message，extra.actions = [{command: "..."}, ...]
      → execute_actions()
          → self.env.execute(action)   # ← 调到 LocalEnvironment
          → format_observation_messages(...)  # 把 output 写回 messages
```

对应代码在 `agents/default.py`：

```text
execute_actions(message):
  outputs = [self.env.execute(action) for action in message["extra"]["actions"]]
```

Agent **不关心** env 是 Local 还是 Docker，只认 `env.execute(action)`。

另有一处间接调用：拼 prompt 时 `self.env.get_template_vars()`（cwd、平台信息等给 jinja）——这是模板变量，不是执行命令。

### 2.2 Model 与 Env：谁想命令、谁跑命令

| 组件 | 职责 |
|------|------|
| **Model**（如 `LitellmModel`） | 调 LM API：读 `messages`，返回 assistant 与 `extra.actions` |
| **Environment**（如 `LocalEnvironment`） | 执行器 / 沙箱：把 `action["command"]` 用 subprocess 跑掉，返回 stdout/returncode |
| **Agent** | 串起来：先 `model.query`，再 `env.execute` |

```text
Model：想下一步做什么 → 产出 commands
Env：把这些 commands 真正跑掉 → 产出 observation
Agent：observation 写回 messages → 再问 Model
```

**Env 不是「调用模型」**。Env 执行的是模型刚给出的命令，命令不由 Env 自己想出来。

一轮顺序：

1. Model 被调用，根据当前 `messages` 想下一步  
2. 回复里带上 `extra.actions`（形如 `{"command": "..."}`）  
3. Env 对每个 action 调 `execute` 真正跑  
4. 输出写回 `messages`，下一轮再问模型  

## 3. LocalEnvironment：执行与提交

```text
execute(action={"command": "..."})
  → _run(command)   # Popen + communicate，超时杀进程组
  → output = {output, returncode, exception_info}
  → _check_finished(output)
       第一行 == COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT
       且 returncode == 0
       → raise Submitted(role="exit", submission=后续行)
  → 否则 return output
```

| 点 | 含义 |
|----|------|
| 无状态 | 每次新进程；`cd` 不保留到下一条命令 |
| stdout+stderr | 合并进 `output` |
| 超时 | 默认 30s；杀整个 process group，避免孤儿进程 |
| 提交 | **环境**检测 magic string，不是 Agent 解析「exit」字符串 |

正常：返回 `output` dict，Agent 变成 observation message。  
提交：`_check_finished` 抛 `Submitted`（属 `InterruptAgentFlow`），`run()` 捕获后写入 `role=exit`，循环结束。

## 4. Protocol：鸭子类型拼装

### 4.1 什么意思

「鸭子类型」：走路像鸭子、叫起来像鸭子，就是鸭子——**不看血统（是否继承某基类），只看有没有需要的方法**。

「鸭子类型拼装」：`DefaultAgent` 不要求 `env` 必须是 `LocalEnvironment`、也不要求 `model` 继承某个 ABC；只要：

- model 有 `query` / `format_message` / …
- env 有 `execute` / `get_template_vars` / …

形状对得上就能塞进 Agent。换 Docker、换别的 Model，改入口即可，不必改 `DefaultAgent`。

`__init__.py` 里的 Protocol 只把这个「形状」写清楚：

| Protocol | 关键方法 |
|----------|----------|
| `Model` | `query` / `format_message` / `format_observation_messages` |
| `Environment` | `execute` / `get_template_vars` |
| `Agent` | `run` / `save` |

### 4.2 怎么从代码看出来是鸭子类型

三条事实：

1. **实现类没有继承 Protocol**  
   `class LocalEnvironment:` / `class LitellmModel:`——没有写 `(Environment)` / `(Model)`。

2. **Agent 运行时不查类型**  
   只是 `self.env = env`，然后 `self.env.execute(action)`；没有 `isinstance(env, LocalEnvironment)`。

3. **Protocol 只是注解**  
   `def __init__(self, model: Model, env: Environment, ...)` 里的 `: Environment` 给类型检查器用；Python 运行时**不会**因此强制你继承。有 `execute` 的对象就能跑。

对照：

```text
传统继承：必须是某个类的子类才合法
鸭子类型：有方法就行，可以不继承
```

判据：**实现类没继承接口，调用方也不查血统，只调方法——就是鸭子类型。**  
Protocol 是后来贴上的类型标签，不是鸭子类型本身。

### 4.3 继承 Protocol ≠ 鸭子类型；注解为啥还要加

| | 鸭子类型 | Protocol |
|--|---------|----------|
| 何时生效 | **运行时** | 主要给 **类型检查器**（pyright / mypy） |
| 判定标准 | 有没有所需方法 | 结构上是否匹配声明的形状 |
| 要不要继承 | **不需要** | **也不需要**（结构子类型） |

继承 Protocol 反而是更「正式」的写法；真正的鸭子类型恰恰是**可以不继承**。

那注解为啥还要加？仓库自己写了：*ignore them unless you want static type checking*。好处是：

1. **早发现写错**——缺 `execute` 时编辑器红线，不用等运行时 `AttributeError`
2. **当文档**——一眼看出 Agent 期望 env/model 长什么样
3. **IDE 补全**——写 `env.` 时提示方法名

不加也能跑；加了是为了开发体验和静态检查，不是运行时强制约束。

hello_world 证明：**任意满足 Protocol 形状的三类实现都能塞进 `DefaultAgent`**。

## 5. trajectory 长什么样

`DefaultAgent.save` / `serialize` 写出 JSON（若配置了 `output_path`），大致含：

```text
info.exit_status / submission / model_stats / config
messages[]          # 完整对话 = 发给 LM 的历史
trajectory_format
```

学习时重点对照 `messages`：

```text
[0] system
[1] user          # 任务
[2] assistant     # 第 1 步
[3] tool|user     # observation
...
[n] exit          # 提交或超限
```

## 6. 动手验收

```bash
# 需已配置模型 API Key（如 OPENAI_API_KEY / ANTHROPIC_API_KEY）
# 以及 MSWEA_MODEL_NAME 或 -m

python -m minisweagent.run.hello_world \
  -t "在当前目录创建一个 hello.py，打印 Hello，然后按规则提交结束" \
  -m "你的模型名"
```

对照检查：

- [ ] 知道 `hello_world` 里三件套各从哪 import
- [ ] 能指出 yaml 的哪一段进了 `AgentConfig`
- [ ] 能画出：`query` → `extra.actions` → `env.execute` → observation
- [ ] 能说明：Env 不是调模型，而是执行模型给出的命令
- [ ] 对 `local.py` 画出 execute → `_check_finished` → `Submitted`
- [ ] 能说明：为何是鸭子类型（实现不继承 Protocol；Agent 只调方法）
- [ ] 能说明：Protocol 注解为何仍有用（静态检查 / 文档 / 补全）
- [ ] 打开某次运行的 trajectory（若有），标出 system / assistant / observation / exit
- [ ] 能说明：为什么提交检测写在 Environment 而不是 Agent

可选：给 `DefaultAgent` 传 `output_path=Path("traj.json")` 再跑一次，强制落盘。

## 7. 下一步：Phase 2（Model 层）

精读：

1. `models/litellm_model.py`  
2. `models/utils/actions_toolcall.py`  
3. `models/litellm_textbased_model.py`  

目标：搞清 `extra.actions` 如何抽出、observation 如何写回、`FormatError` 如何重试。
