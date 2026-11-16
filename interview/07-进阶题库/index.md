# AI Agent 进阶面试题库（266 题）

> 面向有 1–3 年开发经验、准备 AI Agent / LLM 应用 / RAG 工程岗位的进阶题库。相比基础八股，这套题更关注**生产环境里的取舍**：如何设计执行循环、如何评测、如何做安全边界、如何定位线上问题，以及如何在面试中讲清楚项目。
>
> **题目与参考答案整理自开源题库 [oujingzhou/agent-interview-questions](https://github.com/oujingzhou/agent-interview-questions)，版权归原作者所有。** 本站仅作学习整理与导航，如与原仓库内容不一致，以原仓库为准；如有侵权请联系删除。英文版见 [README_EN.md](https://github.com/oujingzhou/agent-interview-questions/blob/main/README_EN.md)。

---

## 这套题库怎么用

1. **第一轮：按章节过题。** 先读题，尝试自己回答，再看参考答案；不会的题目标记题号，不必逐字背。
2. **第二轮：按主题串联。** 把「执行循环 → 工具 → 上下文 → 评测 → 稳定性 → 安全」连成一条线，理解每个设计决策在解决什么问题。
3. **第三轮：用系统设计和项目复盘题模拟面试。** 重点练 Q77–Q86、Q151–Q176，把答案替换成你自己的项目细节。
4. **面试前：** 看[模型基础、指标与速查](./09-模型基础与速查.md) 里的指标表和一句话原则，快速回忆框架。

> 参考答案偏「工程实践版」，不是唯一标准答案。真正面试时，应结合岗位场景、团队约束和你的项目数据做调整。

---

## 题库地图

| 章节 | 覆盖题目 | 题数 | 核心内容 |
|---|---|---:|---|
| [Agent 基础与工具调用](./01-Agent基础与工具调用.md) | Q1–Q20 | 20 | Agent 定义与执行循环、ReAct、状态机、恢复与重放、HITL，以及 Tool 注册、校验、并发、超时、降级、审计和注入防御。 |
| [上下文工程、记忆与 RAG](./02-上下文记忆与RAG.md) | Q21–Q30 | 10 | Token 预算、多轮历史筛选、上下文压缩风险、状态隔离、短期/长期记忆、RAG 链路与指标、检索冲突和上下文回填。 |
| [模型工程、评测与稳定性](./03-模型工程评测与稳定性.md) | Q31–Q53 | 23 | Prompt 模板、模型路由、流式输出、降级与缓存、灰度实验、结构化输出；离线/过程/端到端评测、LLM-as-a-Judge、Bad Case 归因；压测、TTFT/P99、限流、熔断、重试与容量规划。 |
| [规划、多智能体与场景设计](./04-规划多智能体与场景设计.md) | Q54–Q83 | 30 | 任务分解、Multi-Agent 适用边界与架构、Agent as Tool、工作流引擎；搜索/推荐/问答/交易场景；向量索引、语义缓存、微调与数据闭环；MCP/A2A；7 道系统设计大题。 |
| [项目复盘、Runtime 与可靠性工程](./05-项目复盘与Runtime.md) | Q84–Q120 | 37 | 项目介绍、线上故障复盘、优化效果证明；Framework/Runtime/Harness、Sandbox 威胁模型、Durable Execution、多租户调度、凭证管理、Skill 渐进披露、三层记忆、Coding/Browser Agent 与 RAG 进阶。 |
| [编排、可靠性与安全](./06-编排可靠性与安全.md) | Q121–Q176 | 56 | Agentic Workflow 选型、Evaluator-Optimizer、Handoff Loop、pass@k/pass^k、Shadow/Canary/A-B、工具超时语义、副作用补偿、延迟与成本优化；项目全链路追问；上下文原子块、Errors as Observations、Lethal Trifecta、Browser Agent 安全。 |
| [上下文、交互与训练（上）](./07-上下文交互与训练-上.md) | Q177–Q217 | 41 | 能力瓶颈定位、Harness 价值、KV/Prompt Cache 友好布局、用户记忆评估、RAPTOR/GraphRAG、ACI、Skill 渐进披露、Artifact 模式、事件驱动 Agent、语音与 Computer Use、评测环境与模拟器、SFT/RL/蒸馏。 |
| [上下文、交互与训练（下）](./08-上下文交互与训练-下.md) | Q218–Q257 | 40 | 异步事件优先级、Agent 身份与授权、端到端语音定位、SoM/DOM 与视觉坐标、主观 Rubric、偏好非传递性、UI 树裁剪、灾难性遗忘、Credit Assignment、LoRA 记忆、RL rollout、多 Agent 组织病与共享文件系统、LATS、LangGraph Reducer、HyDE/MMR/MemGPT、Prompt Injection vs Jailbreak。 |
| [模型基础、指标与延伸阅读](./09-模型基础与速查.md) | Q258–Q266 | 9 | 幻觉、Prompt/Context/Harness Engineering、Embedding、Transformer、Chat Role、推理成本、轨迹记录与隐私、RAG 延迟、ChatMemory；指标速查表、一句话原则与延伸阅读。 |
| **合计** | **Q1–Q266** | **266** | Agent 基础、工具、上下文、RAG、工程化、评测、稳定性、Multi-Agent、系统设计、项目复盘、Runtime、安全与训练 |

---

## 与站内其他题库的分工

| 题库 | 定位 | 适合阶段 |
|---|---|---|
| [面试八股文（200+ 题）](/interview/01-面试八股文) | 基础概念、框架、RAG、工具调用、记忆、多智能体、大模型基础、工程化、Prompt | 入门到系统复习，建立知识骨架 |
| [项目面试问答集（92 题）](/interview/06-面试问答集) | 以企业级 Agent 项目为背景的 STAR 问答应答 | 有项目后，练「怎么讲项目」 |
| **进阶题库（266 题，本页）** | 生产工程、系统设计、评测、安全、Runtime 与高阶专题 | 冲刺大厂 / 中高级岗位，查漏补缺 |
| [STAR 面试稿](/interview/05-STAR面试稿) · [简历模板](/interview/04-简历模板) | 表达与材料 | 投递前准备 |

---

## 推荐刷题顺序

```text
基础执行链路与工具（Q1–Q20）
  → 上下文、记忆与 RAG（Q21–Q30）
  → 模型工程、评测与稳定性（Q31–Q53）
  → 规划、多智能体与场景设计（Q54–Q83）
  → 项目复盘与 Runtime（Q84–Q120）
  → 编排、可靠性与安全（Q121–Q176）
  → 高阶专题：上下文、交互与训练（Q177–Q257）
  → 模型基础与速查（Q258–Q266）
```

如果时间紧，优先刷：**Q1–Q20、Q27–Q30、Q38–Q53、Q77–Q86、Q121–Q150、Q151–Q176**。
