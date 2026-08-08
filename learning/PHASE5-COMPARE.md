# Phase 5：对照完整 SWE-agent（可选）

> 前置：Phase 0–4  
> 目标：分清「极简 scaffold」与「完整 coding agent」差在哪；分清 Agent vs 评测 harness；避免和 LangChain 一类编排库混称

参考：

- 完整项目：[SWE-agent](https://github.com/SWE-agent/SWE-agent)
- 评测基准：[SWE-bench](https://github.com/swe-bench/SWE-bench)
- 本仓库评测入口：`run/benchmarks/`
- FAQ：[Why no shell session](https://mini-swe-agent.com/latest/faq/)（若链接有更新以官网为准）

## 1. 先把名字分清

Phase 5 很容易把三个词搅在一起。先定口径，后面的对照才有意义：

| 名字 | 是什么 | 不是什么 |
|------|--------|----------|
| **SWE-bench** | **评测基准**：数据集 + 镜像/环境 + 打分流程 | 不是 agent |
| **SWE-agent** | **成品 coding agent**（可配置）：装好就能修 issue | 不是 LangChain 那种「帮你拼 agent」的通用编排库 |
| **mini-swe-agent** | 同赛道、刻意削薄的 coding agent scaffold | 不是 SWE-bench 的子集，也不是「迷你版评测」 |

关系可以记成：

```text
SWE-bench（考什么、怎么打分）
        ▲
        │ 在上面跑、拿分数
SWE-agent / mini-swe-agent（怎么解题）
```

同一套 SWE-bench，可以拿 SWE-agent、mini、或其他系统去考。本仓库里：`run/benchmarks/swebench.py` 偏 **harness**；`DefaultAgent` 等偏 **agent scaffold**。

### 1.1 为什么有时说 scaffold，有时说 agent？

日常说法里：**SWE-agent / mini 都是 coding agent**——跑起来会解题。这么叫没问题。

工程上又说 **scaffold（骨架）**，是强调：它是一套可替换组件（Agent + Model + Environment + yaml），不是一行写死的脚本。Phase 5 对照的正是两套不同厚度的骨架。

### 1.2 和 LangChain 差在哪？

| 类型 | 例子 | 你拿它干什么 |
|------|------|----------------|
| **Agent 编排库** | LangChain、LangGraph、AutoGen | 自己拼工具、记忆、图，**写**各种 agent |
| **成品 coding agent（可配置）** | SWE-agent、mini-swe-agent、Claude Code | 主要是**直接跑**修代码；配置/扩展是次要 |
| **评测基准** | SWE-bench | **考**这些 agent 强不强 |

LangChain 像零件盒：你要自己搭。  
SWE-agent / mini 更像已经装好的编程机器人：默认就能干活，只是内部仍有 config、tools、env，所以看起来「可扩展」。

因此：**不要把 SWE-agent 叫成「框架」去对齐 LangChain**——容易以为它是通用 agent SDK。更贴切：同赛道上的**成品 coding agent**；mini 是其极简对照物。

### 1.3 设计哲学：编排库非必要不先上

这和 mini 的取舍一致。通用编排库常见代价：

- 抽象层多，而真正闭环往往只有：`模型 → 解析动作 → 执行 → 写回历史`
- 出 bug 时 debug 库，而不是 debug 自己的 loop
- 评测时变量难控：分不清是模型强，还是脚手架在帮它

更稳的顺序（也呼应 Phase 0–4 / Phase 6）：

1. 先写薄 scaffold（百行级 agent + model + env）
2. 有明确痛点再加层（历史压缩、专用编辑工具、会话 shell……）
3. 别为了「像框架」先上框架

完整 SWE-agent 不是「错了」，而是解决了更多工程问题；mini 故意不做那些，是为了突出 LM + 最小闭环。

## 2. 先读 / 先扫这些

| 顺序 | 材料 | 看什么 |
|------|------|--------|
| 1 | [`README.upstream.md`](../README.upstream.md)「More motivation」折叠段 | 官方自己怎么论证极简 |
| 2 | `run/benchmarks/swebench.py`（浏览） | harness：数据集、并行、落盘、与 Agent 的边界 |
| 3 | `config/benchmarks/swebench.yaml` | 评测专用 prompt |
| 4 | 完整 SWE-agent 文档中的 tools / history / agent-computer interface | 更重的 coding agent 长什么样 |

不必读完整个 SWE-agent；目标是**对照表**，不是移植功能。

## 3. 对照表（学习用）

| 维度 | mini-swe-agent | 完整 SWE-agent（典型） |
|------|----------------|------------------------|
| 工具 | 基本只有 bash | 多工具 + 专用编辑/浏览接口（ACI） |
| 历史 | 线性 append，无压缩 | 可加工 / 压缩 / 窗口管理 |
| Shell | 无状态子进程 | 常有会话状态（cwd、env 可保留） |
| 解析 | tool-call 或文本 regex | 更丰富的解析与工具协议 |
| 目标 | 基线、可 hack、评测友好、突出 LM | 更完整的工具与交互界面 |
| 代码体量 | Agent 核心约百行级 | 显著更大 |

把 Phase 0–3 学到的取舍填进「为什么 mini 这样选」一列——若说不出理由，回去补对应 Phase。

## 4. Scaffold vs Harness

上一节分清了「成品 agent」和「编排库」；这里再分清 **解题骨架** 和 **评测脚手架**：

```text
┌─────────────────────────────────────┐
│  Harness（评测脚手架）                │
│  数据集 · 镜像 · 并行 · 评分 · 汇总    │
│  run/benchmarks/*  ↔ 面向 SWE-bench  │
└───────────────┬─────────────────────┘
                │ 为每个 instance 构造 task / env
                ▼
┌─────────────────────────────────────┐
│  Agent scaffold（解题骨架）           │
│  DefaultAgent + Model + Environment │
│  + config yaml                      │
└─────────────────────────────────────┘
```

| 问题 | 该改哪 |
|------|--------|
| 模型总乱提交 | yaml / prompt |
| 想在 Docker 里跑 | Environment + run 选型 |
| 想换模型供应商 | Model 类 |
| 想算 SWE-bench 分数 | benchmarks + 官方评测流程 |
| 想加「摘要旧历史」 | 新 Agent 子类或改 messages 策略（mini 默认不做） |
| 想用通用编排库重写 | 通常不必；先确认痛点是否已超出薄 scaffold |

## 5. 何时该用 mini，何时不够

**更适合 mini：**

- 学 Agent 最小闭环  
- 比不同 LM 在同一简单 scaffold 上的表现  
- 快速改 prompt / 加一层确认  
- 想保持对 loop 的完全控制，而不是先接入编排库  

**可能需要更重脚手架（完整 SWE-agent 一类，或自研加层）：**

- 必须压缩超长轨迹  
- 需要专用编辑工具降低模型负担  
- 要有状态终端工作流  

**仍不必默认上 LangChain 一类库的信号：**

- 你只是缺一个 `while` 循环和 bash 执行  
- 痛点还说不清，只是觉得「应该用框架」  
- 主要目标是评测 LM / 学设计，而不是堆产品功能  

## 6. 动手验收

- [ ] 用自己的话区分：SWE-bench / SWE-agent / mini-swe-agent / LangChain 各是哪一类  
- [ ] 填完上面对照表，每格能举本仓库或文档中的一例  
- [ ] 打开 `run/benchmarks/swebench.py`，标出「创建 Agent」与「评测 IO」大概在哪  
- [ ] 用三句话向别人解释：为什么 mini 坚持无状态 bash + 线性历史  
- [ ] 列出一件你想加、但 mini 故意没做的功能，并说明应落在 Agent / Model / Env / yaml / harness 哪一层（而不是「先上编排库」）

## 7. 下一步：Phase 6（毕业项目）

用同样三层协议，自己写一个 &lt;300 行的 mini-agent（见 `PHASE6-CAPSTONE.md`）。刻意不引入通用编排库，是对本 Phase 设计取舍的验收。
