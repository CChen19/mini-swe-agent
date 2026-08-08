# Phase 3：Prompt / Config——真正的「智能」往往在这里

> 前置：Phase 0–2（控制流 + Model 解析）  
> 目标：搞清策略如何写在 YAML/Jinja 里，而不是写死在 Python；能改一处 workflow 观察行为变化

## 1. 先读这些文件（顺序）

| 顺序 | 文件 | 看什么 |
|------|------|--------|
| 1 | `config/mini.yaml` | 日常默认：system / instance / observation / format_error |
| 2 | `config/default.yaml` | 与 mini 对比，哪些更啰嗦 |
| 3 | `config/mini_textbased.yaml` | 文本模式的格式说明差异 |
| 4 | `config/benchmarks/swebench.yaml` | 评测：如何要求产出 patch、提交形态 |
| 5 | `agents/default.py`：`_render_template` / `get_template_vars` | Jinja 变量从哪来 |
| 6 | `docs/advanced/yaml_configuration.md` | 官方配置说明 |

## 2. 为什么打开 YAML「像在看 prompt」

因为**主体本来就是 prompt**。文件名是 config，主业是用 YAML 装载、用 Jinja 填变量的 **prompt 包**。

| 类型 | 在 `mini.yaml` 里 | 角色 |
|------|-------------------|------|
| Prompt 模板（占绝大部分篇幅） | `system_template`、`instance_template`、`observation_template`、`format_error_template` | 发给模型的话：角色、任务策略、观测包装、纠错指引 |
| 运行旋钮（很薄一层） | `step_limit`、`cost_limit`、`mode`、`env`、`model_kwargs` | 限额、确认模式、环境变量、API 参数——不教模型「怎么干活」 |

为什么做成这样：

1. **脚手架刻意极简**——Python 只管循环：调模型 → 解析 → 执行 → 再喂观察；不在代码里写「先复现再修」。
2. **换行为 = 换配置**——日常用 `mini.yaml`，评测用 `swebench.yaml`，不必改 `DefaultAgent`。
3. **「智能」在指令侧**——模型怎么干活，主要由 prompt 约束，不是由复杂状态机。

一句话：**脚手架极简时，prompt 就是产品**；YAML 不是「碰巧像 prompt」，而是产品策略的载体。

## 3. Config 如何灌进 Agent / Model

```text
Run 脚本（hello_world / mini）
  → yaml.safe_load(...)
  → ["agent"]  → DefaultAgent(**kwargs) → AgentConfig
  → ["model"]  → LitellmModel(**kwargs)  → observation_template 等
  → ["environment"] → LocalEnvironment / Docker ...
```

| 配置块 | 主要进谁 | 典型字段 |
|--------|----------|----------|
| `agent` | `AgentConfig` | `system_template`、`instance_template`、step/cost 限额 |
| `model` | ModelConfig | `observation_template`、`format_error_template`、model_kwargs |
| `environment` | EnvConfig | cwd、timeout、env 变量（禁分页器等） |

读 yaml 时可以对照第 2 节：模板字段进「发给模型的话」，旋钮字段进限额 / env / API。

## 4. mini.yaml 结构图解

文件：`src/minisweagent/config/mini.yaml`。三个顶层块分别灌进 Agent / Environment / Model。

### 4.1 顶层块

| 块 | 进谁 | 管什么 |
|----|------|--------|
| `agent` | `AgentConfig` → `DefaultAgent` | 人格与控制：system/instance prompt、步数/成本限额、确认模式 |
| `environment` | EnvConfig → `LocalEnvironment` / Docker… | 执行侧环境变量：禁分页器、静默进度条等 |
| `model` | ModelConfig → `LitellmModel` | 观测与纠错模板：截断长输出、教模型正确发 tool call |

### 4.2 `agent` 字段

| 字段 | 何时用 | 作用 | 类型 |
|------|--------|------|------|
| `system_template` | `run()` 开头，第 1 条 message | 角色设定；mini 里极短：helpful assistant | prompt |
| `instance_template` | `run()` 开头，第 2 条 message | **真正的策略正文**：任务、workflow、规则、示例、命令手册 | prompt |
| `step_limit` | 每步检查 | `0` = 不限步；`>0` 则超限退出 | 旋钮 |
| `cost_limit` | 每步检查 | 累计 cost 上限（这里是 `3.`） | 旋钮 |
| `mode` | 交互 agent | `confirm` = 执行前可人工确认 | 旋钮 |

### 4.3 `instance_template` 内策略段（产品核心）

打开 `instance_template`，至少识别这些「产品决策」——**改这里就能改行为，不必动 Python**：

| 段落 | 作用 |
|------|------|
| `{{task}}` 开头 | 注入用户任务；Jinja 变量 |
| Recommended Workflow | 复现 → 修复 → 验证 → 提交（逐步迭代） |
| Command Execution Rules | 每轮至少一条 bash；先 reasoning 再 tool call |
| 无状态约束 | `cd` / env 不持久 → 教模型用 `cd ... &&` 或写文件 |
| 提交指令 | `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT` 且不要拼其它命令 |
| CORRECT 示例 | 少样本：正确回复长什么样 |
| `system_information` | `{{system}}` 等平台信息；Darwin 时改 sed 示例 |
| Useful command examples | heredoc 建文件、sed、nl 看行——减少格式踩坑 |

### 4.4 `model` 字段

| 字段 | 何时用 | 作用 | 类型 |
|------|--------|------|------|
| `observation_template` | `execute` 之后 | `<10k` 原样 JSON；否则 head/tail 截断 + `elided_chars` | prompt |
| `format_error_template` | 解析 tool call 失败 | 区分 token 截断 vs 格式错误，教正确 bash tool call / 提交 | prompt |
| `model_kwargs` | 调 LM API | `drop_params: true` → 丢弃不支持的参数 | 旋钮 |

### 4.5 `environment` 字段

| 变量 | 作用 |
|------|------|
| `PAGER` / `MANPAGER` / `LESS` | 避免 less/more 卡住非交互 shell |
| `PIP_PROGRESS_BAR` / `TQDM_DISABLE` | 关掉进度条噪音，observation 更干净 |

`environment` 块在 mini 里很薄：只设 `env`；`cwd` / `timeout` 等可另加或由 run 脚本覆盖。全是旋钮，不含 prompt。

### 4.6 改哪里最有效

| 想改什么 | 动哪里 |
|----------|--------|
| 怎么干活（workflow / 提交 / 无状态） | `agent.instance_template` |
| 防上下文爆炸 | `model.observation_template` |
| tool call 失败后的纠错表现 | `model.format_error_template` |

## 5. Jinja：把「prompt 模板」变成「发给模型的字符串」

YAML 里存的是带 `{{ ... }}` 的模板；运行时要填入 `task`、平台信息等——**Jinja 做这一步**，不是另一套策略语言。

```text
run(task)
  → extra_template_vars |= {task, ...}
  → _render_template(system_template / instance_template)
       Template(..., undefined=StrictUndefined)  # 缺变量直接炸，防静默空串
       get_template_vars() 合并：
         agent config + env vars + model vars
         + n_model_calls / model_cost / elapsed_seconds
         + extra_template_vars
```

例如 `Please solve this issue: {{task}}` → `Please solve this issue: 修这个 bug...`。

学习时试着在模板里加 `{{ task }}`、`{{ model_cost }}` 等，跑一步看渲染结果。

## 6. 评测配置 vs 日常配置

换 yaml ≈ 换一整套 prompt 产品（提交形态、约束长短、环境假设都不同）：

| | `mini.yaml` | `benchmarks/swebench.yaml` |
|--|-------------|----------------------------|
| 目标 | 通用修 bug / 本地任务 | SWE-bench 实例 |
| 提交 | 通用 magic string | 常要求 `echo ... && cat patch.txt` |
| 环境 | 本地或自选 | Docker 镜像 + 仓库上下文 |
| 细节 | 相对短 | 更长的约束与输出格式 |

边界：**Agent scaffold（循环） vs 评测 harness（数据集、镜像、评分）**——后者多在 `run/benchmarks/` + 专用 yaml。

## 7. 动手验收

- [ ] 能区分 `mini.yaml` 里哪些是 prompt 模板、哪些是运行旋钮
- [ ] 标出：workflow、无状态说明、提交命令、observation 截断各在哪
- [ ] 改一处 workflow（例如强制「先写 reproduce.py 再改源码」），跑同一小任务，看前几步行为是否变化
- [ ] 在 `instance_template` 故意引用未定义变量，确认 `StrictUndefined` 会报错
- [ ] 对比 `swebench.yaml` 的提交示例与 `local._check_finished` 的第一行规则是否一致
- [ ] 能一句话说清：为什么「脚手架极简时 prompt 就是产品」

## 8. 下一步：Phase 4（扩展模式）

精读：

1. `agents/interactive.py` — 子类如何加 HITL，不重写主循环  
2. `environments/docker.py` — 同一 Agent，换执行后端  
3. `docs/advanced/cookbook.md` — 官方 mix & match  

动手（选一）：子类打日志 / 限制危险命令，或给 Environment 加工作目录白名单。
