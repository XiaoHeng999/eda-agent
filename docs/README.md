# EDA Agent 重做分析（tscircuit × atopile）

> 本目录是对 `tscircuit`（"React for Circuits"）与 `atopile`（"Write hardware like software"）两个开源 EDA 项目的**第三层分析**，目的是回答一个问题：
>
> **如果我要重做一个「很有意思的」EDA Agent，应该怎么设计？用什么技术栈？设计逻辑是什么？**
>
> 输入材料：`tscircuit/docs/projection/`（9 篇）、`tscircuit/docs/analysis/`（6 篇）、`atopile/docs/projection/`（7 篇），共 22 篇约 25 万字的源码级架构分析。本文不再复述它们，而是**提炼、对比、给出有立场的结论**。

---

## 一句话结论

> **两个项目不是「哪个更好」，而是两套关于「电路是什么」的本体论：atopile 认为电路是「可被求解的约束规格」，tscircuit 认为电路是「可被渲染的程序」。一个真正有意思的 EDA Agent，应该把 atopile 的 Agent 运行时（harness）当作蓝本，把 tscircuit 的 TSX 作者层 + 浏览器沙箱 + 多模态反馈当作执行底座，并用一张「类型化语义图 IR + 定向约束求解器」把两者的长处焊在一起——而不是在两条路线里二选一。**

更深一层（来自 atopile 自己的批判性评估，也是最该记住的一句话）：

> **没有任何输出格式能把 LLM 变成电子工程师。真正的瓶颈是「语义深度 + checker 覆盖率 + 生态库广度」，与作者语言无关。**
>
> 因此，Agent 的设计目标不是「换个更好写的语言」，而是：**① 把 LLM 往「检索 + 组装」上推（少创作、多编排）；② 把确定性 checker（ERC/DRC/求解器/仿真）做成 Agent 能调用的工具，抬高正确性天花板；③ 用 harness 对抗 LLM 的三类失败模式（过早收尾、漏掉需求、静默语义错误）。**

---

## 文档导航

| 文档 | 回答的问题 | 给谁看 |
| --- | --- | --- |
| [01-双范式对比与本体论](./01-双范式对比与本体论.md) | tscircuit 和 atopile 到底差在哪？两套「本体论」意味着什么？ | 想做架构决策的人 |
| [02-Agent设计精华提炼](./02-Agent设计精华提炼.md) | 两个项目里哪些 Agent 设计值得直接抄、哪些要避开？ | 想搭 Agent harness 的人 |
| [03-技术栈选型与论证](./03-技术栈选型与论证.md) | 用什么语言/框架/引擎/前端？为什么？ | 想动手开工的人 |
| [04-Agent架构设计](./04-Agent架构设计.md) | 我推荐的完整架构长什么样？分层、数据流、IR、求解器 | 想看整体蓝图的人 |
| [05-工具系统与反馈环](./05-工具系统与反馈环.md) | Agent 的「手」——工具集怎么设计？反馈环怎么收敛？ | 想设计工具层的人 |
| [06-执行模型与持久化](./06-执行模型与持久化.md) | Agent 的「脑」——checklist、消息追踪、行动偏好、容错 | 想做 Agent 行为契约的人 |
| [07-实现路线图](./07-实现路线图.md) | 从 MVP 到完整产品，分几步走？每步交付什么？ | 想排期的人 |
| [08-关键判断与风险](./08-关键判断与风险.md) | 哪些决策一旦定下就难回头？风险在哪？什么时候该止损？ | 想做风险评审的人 |
| [09-为什么ato能用求解器而TS不能-gap与融合](./09-为什么ato能用求解器而TS不能-gap与融合.md) | **专题**：为什么 `.ato` 能上求解器、TSX 不能？gap（执行坍缩）是什么？5 条融合路径 + 推荐架构 | 想把"求解器抬上限"接进 TSX 路线的人 |
| [10-技术选型决策-全栈TS还是Python加TS](./10-技术选型决策-全栈TS还是Python加TS.md) | **决策**：全栈 TS vs Python+TS（给定"你熟悉 TS"→ 全栈 TS）；选什么/为什么/好处/优势风险/创新点+合理性/逃生舱 | 要定技术栈、动手开工的人 |
| [11-用TS融合求解器与约束与picker-实现pipeline](./11-用TS融合求解器与约束与picker-实现pipeline.md) | **实现**：双通道设计（构造 TSX + 约束场景组件）；7 阶段 pipeline（render→solve→pick→writeback→verify）；逐模块 TS 代码；端到端示例 | 要动手写求解器/picker 融合代码的人 |
| [12-盘问纪要与修订决议](./12-盘问纪要与修订决议.md) | **权威**：8 刀结构盘问（Q1–Q8）+ 9 条审计补遗（B1–B9）+ 5 条不可逆铁律。**01–11 与 12 冲突以 12 为准** | 想知道"最终设计到底是什么"的人 |
| [13-checker覆盖矩阵与ERC移植设计](./13-checker覆盖矩阵与ERC移植设计.md) | **天花板**：14 类失败的 checker 覆盖矩阵 + atopile ERC→TS 移植设计（2 类型无关检查 + 类型归因层）| 想补 ERC / 抬正确性天花板的人 |
| [14-评测基准设计](./14-评测基准设计.md) | **可证伪**：把"checker=天花板"做成评测基准——Tier-1 确定性 grading + Tier-2 布线 + 任务分类 + LLM×harness ablation + 防污染 | 想做评测基准 / 让"我的 Agent 很强"可证伪的人 |

建议阅读顺序：**01 → 02 → 03 → 04**（建立立场与蓝图），再按需读 **05/06**（落地细节）、**07/08**（执行与风控）。**对"求解器融合"这个核心技术问题，直接看 09（它是 01/03 的深度展开）。** **要定语言/技术栈，直接看 10（它修正了 03 的 Python 建议，给出全栈 TS 的最终决策）。** **要看求解器+约束+picker 怎么用 TS 真正实现，直接看 11（实现级 pipeline）。**

---

## 两个项目 30 秒速览

### tscircuit —— 构造式 / TSX 路线

- **范式**：电路 = TypeScript + JSX（React for Circuits）。`<resistor>`、`<board>`、`<trace>`……像写前端组件一样写电路。
- **核心**：`@tscircuit/core` 用 **React Fiber 协调器 + 60 阶段拓扑渲染流水线**，把 TSX「编译」成一份扁平的 `circuit-json`（IR）。
- **IR**：`circuit-json` = 扁平元素数组，五层（source 网表 / schematic / pcb / cad 3D / simulation）+ `kicad_*` + `*_error`（DRC 是一等公民）。
- **执行**：`@tscircuit/eval` Web Worker 沙箱，天生为 LLM 设计（`enableFetchProxy` 注释明说「for restricted environments like ChatGPT」）。
- **AI 形态**：(A) Agent Skill（`SKILL.md` 注入任意代码 Agent）+ (B) 在线 AI 对话（chat.tscircuit.com 带 live preview）+ (C) 上下文文件（ai.txt/llms.txt）。**Agent 的智力主要来自「会写 TS 的通用 LLM + tsci CLI 确定性工具」**。
- **选型**：基于供应商实时库存，**非**电气约束求解。
- **短板**：自动布局/布线多引擎但复杂高密度板可能需手动干预（doc12 Q6）；**底座无任何电气规则检查（ERC）**（doc12 Q5/doc13）；单厂商（JLCPCB）；无 AI 评测基准；无约束求解器。

### atopile —— 声明式 / `.ato` + 图 + 求解器 路线

- **范式**：电路 = 声明式 DSL `.ato`（无控制流、无副作用、顺序无关）+ 一张强类型语义图（TypeGraph）。
- **核心**：`.ato`（`~` 同网、`~>` 串联桥接、带单位/公差的 `assert`）→ 编译成 TypeGraph → **约束求解器**符号化求解 → **picker** 自动选型。
- **IR**：TypeGraph（富边类型：组合/连接/trait/operand）—— 是**推理基底**，求解器/picker 跑在上面。Zig 后端保证大图性能。
- **执行**：Muster DAG 构建流水线（编译→实例化→求解→picker→同步 KiCad PCB→ERC/DRC→导出）。
- **AI 形态**：**内置在 VS Code 侧边栏的自主执行 Agent**（OpenAI Responses API），40+ 工具，checklist 驱动 + 消息追踪。**Agent 的智力主要来自「求解器/picker 做硬推理 + LLM 做编排」**。
- **选型**：基于电气约束的**参数化自动选型**（独门）。
- **短板**：`.ato` 训练语料稀缺（靠 RAG+LSP 反馈+作者化默认补偿）；强依赖 KiCad（不自建 PCB 引擎）；整套系统复杂（Zig/Python/TS 三语言）。

---

## 我的核心推荐（提前剧透）

| 维度 | 推荐 | 一句话理由 |
| --- | --- | --- |
| **Agent harness** | **移植 atopile 的设计**（checklist 持久化 + 消息追踪 + 行动偏好 + 安全编辑 + 熔断 + mediator） | 这是两套项目里**最成熟、最可迁移**的贡献，与电路引擎无关 |
| **作者语言** | **TSX/TS**（tscircuit 路线） + **可选的场景化约束组件**（path D 为地板，[doc11](./11-用TS融合求解器与约束与picker-实现pipeline.md)） | TS 语料优势决定性；约束求解是 atopile 独门，用约束通道接进来 |
| **IR** | **circuit-json（扁平 soup）为主**；**constraint-IR** 是 build 期从 TSX 约束组件派生、永不落盘的派生物（doc12 铁律4） | soup 好序列化/diff/LLM 读；constraint-IR 只在求解时建、求解完弃 |
| **求解器** | **定向求解器**（分压/上拉/电流预算/退耦，TS 纯函数），不造完整 TypeGraph | 独门价值大，但完整 TypeGraph 是工程黑洞 |
| **ERC（关键）** | **移植 atopile ERC 为一等 checker**（tscircuit 底座无 ERC，[doc13](./13-checker覆盖矩阵与ERC移植设计.md)） | ERC 缺失是静默语义错误最大来源；checker = 天花板 |
| **执行引擎** | **复用 `@tscircuit/eval` 沙箱**（Worker 线程，进程内调） | 不重复造轮子；沙箱天然对 Agent 友好 |
| **Agent 运行时语言** | **全栈 TypeScript**（单 Bun/Node 进程，引擎 Worker 线程，零跨语言桥） | 你熟悉 TS + 引擎本就是 TS → 进程内调干掉子进程/HTTP 桥（[doc10](./10-技术选型决策-全栈TS还是Python加TS.md)/[doc12 Q1](./12-盘问纪要与修订决议.md)） |
| **反馈环** | **确定性工具 + 多模态（PCB 位图）+ 结构化 DRC/ERC** | 三者缺一不可，是 Agent 能收敛的前提 |
| **前端** | **React + Vite + Zustand + WebSocket-first**（两边都是这套） | 业界已验证，两边都这么干 |

详见 [10-技术选型决策](./10-技术选型决策-全栈TS还是Python加TS.md)（权威）、[04-Agent架构设计](./04-Agent架构设计.md) 与 [12-盘问纪要与修订决议](./12-盘问纪要与修订决议.md)（权威修订）。

---

*本分析撰写于 2026-06-16，经 2026-06-17 盘问修订（[doc12](./12-盘问纪要与修订决议.md)）+ checker 矩阵补遗（[doc13](./13-checker覆盖矩阵与ERC移植设计.md)）。所有关于 tscircuit/atopile 内部机制的事实性陈述，出处见对应 projection/analysis 文档及 doc12/doc13 的源码核验。*
