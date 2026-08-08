# mini-SWE-agent 学习笔记

参照本地 `hmdp` 项目的分阶段笔记写法：先建立心智模型，再按调用链精读代码，每阶段有阅读顺序、链路图、验收清单。

官方文档：[mini-swe-agent.com](https://mini-swe-agent.com/) · 极简教程：[minimal-agent.com](https://minimal-agent.com/)

## 项目在做什么

用尽量少的脚手架让 LM 靠 **bash** 读代码、改文件、跑测试、修 bug。核心组合：

```text
Agent（控制流） × Model（调 LM + 解析 action） × Environment（执行） × Run（入口拼装）
```

对应目录：`src/minisweagent/agents/`、`models/`、`environments/`、`run/`、`config/`。

## 学习笔记

| 阶段 | 文档 | 主题 | 建议时间 |
|------|------|------|----------|
| 0 | [`learning/PHASE0-CONTROL-FLOW.md`](learning/PHASE0-CONTROL-FLOW.md) | 心智模型与 `DefaultAgent` 控制流 | 半天 |
| 1 | [`learning/PHASE1-HELLO-WORLD.md`](learning/PHASE1-HELLO-WORLD.md) | Hello World：拼装 Agent / Model / Env | 1 天 |
| 2 | [`learning/PHASE2-MODEL.md`](learning/PHASE2-MODEL.md) | Model 层：tool-call / 文本解析 / observation | 1–2 天 |
| 3 | [`learning/PHASE3-PROMPT-CONFIG.md`](learning/PHASE3-PROMPT-CONFIG.md) | Prompt / YAML：策略藏在配置里 | 1–2 天 |
| 4 | [`learning/PHASE4-EXTEND.md`](learning/PHASE4-EXTEND.md) | 扩展：InteractiveAgent、换 Environment | 1–2 天 |
| 5 | [`learning/PHASE5-COMPARE.md`](learning/PHASE5-COMPARE.md) | 对照完整 SWE-agent（可选） | 2–3 天 |
| 6 | [`learning/PHASE6-CAPSTONE.md`](learning/PHASE6-CAPSTONE.md) | 毕业项目：自己写一个 &lt;300 行 mini-agent | 巩固 |

## 推荐阅读顺序（文件清单）

```text
1. README.upstream.md + AGENTS.md   ← 上游项目怎么自我介绍
2. docs/advanced/control_flow.md
3. agents/default.py          ← 心脏
4. exceptions.py
5. environments/local.py
6. run/hello_world.py
7. config/mini.yaml
8. models/litellm_model.py + utils/actions_toolcall.py
9. agents/interactive.py
10. environments/docker.py
11. docs/advanced/cookbook.md
```

仓库入口是根目录 [`README.md`](README.md)（学习版）；上游原 README 在 [`README.upstream.md`](README.upstream.md)。

## 怎么用这些笔记

1. 按 Phase 顺序读；每阶段先看「先读这些文件」，再跟端到端链路。
2. 勾掉验收清单再进下一阶段。
3. 官方 `docs/` 是项目文档站；`learning/` 是个人学习笔记，不进 MkDocs 导航。
