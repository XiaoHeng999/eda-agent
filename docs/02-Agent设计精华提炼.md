# 02 · Agent 设计精华提炼

> 两个项目里，**atopile 的内置 Agent 是目前开源世界最成熟、最工程化的 EDA Agent 蓝本**；tscircuit 则贡献了"让 LLM 安全执行 + 多模态反馈"的执行底座思想。本文把两边**真正值得抄的设计**抽出来，并标注哪些要避开。

---

## 1. atopile Agent：一个"被工程化约束的自主执行体"

atopile 的 Agent 不是"聊天机器人 + 工具"，而是把自己定位为：

> **一个比你更有条理、动手快得多的电子工程师。它把用户请求变成具体的项目改动——通过调用工具。它不是聊天助手，不描述"我会怎么做"——它直接做。**

这句话定下了整个 harness 的基调：**行动偏好（action bias）**。

### 1.1 它解决了 LLM 的三个致命失败模式（这是最该抄的）

| LLM 失败模式 | atopile 的解法 | 机制 |
| --- | --- | --- |
| **过早收尾**（"我做完了"但其实没做完） | **Checklist 作为主要持久化机制** | 只要还有未完成条目，runner 自动让 turn 续跑；turn 在所有条目 done/blocked 时才结束 |
| **漏掉需求**（用户说了 5 件事，只做了 3 件） | **消息追踪（Message Tracking）** | 每条用户消息有状态机 `pending→acknowledged→active→done`，必须显式处理，否则系统 nudge |
| **静默语义错误**（语法对、类型过、但电气勉强） | **确定性 checker 工具化**（ERC/DRC/求解器）+ LSP 反馈环 | checker 抓不到的错，谁都抓不到——把 checker 做强是唯一出路 |

> 这三点是 atopile Agent 区别于"套壳 GPT"的根本，也是任何 EDA Agent 都该有的**行为契约**。详见 [06-执行模型与持久化](./06-执行模型与持久化.md)。

### 1.2 harness 主循环（ReAct + 平台会话链）

**机制（高层，无代码）**：一次 turn 是一个有界循环——先组装系统提示（身份 + skill 状态）、取全部工具定义、把用户消息注册进 SQLite 拿 message_id；然后反复"调 LLM → 若无工具调用就收尾返回；若有工具调用就双路分发（纯状态工具走进程内快速路径，副作用工具走 registry→领域层），结果作为 function_call_output 回灌下一轮，并推一次进度事件给前端"，直到工具循环达上限或自然结束。

**关键判断**：
- **用平台原生会话链维持上下文**（OpenAI Responses 的会话链 / Anthropic 的自管消息+缓存），而非手搓消息数组——天然支持链路压缩。→ 这是个可抄的工程决策。
- **双路工具分发**：纯状态工具（checklist/message）走进程内快速路径，副作用工具走 registry→domain 层。职责清晰，纯状态工具不污染重逻辑。

### 1.3 容错（生产级，必须抄）

| 风险 | atopile 的解法 |
| --- | --- |
| 上下文超长 | 检测到 context length exceeded，function_call_outputs 按梯度缩 `(5000, 2500, 1200, 600, 300)` 字符 |
| 上下文膨胀 | `responses.compact()` 压缩会话链 |
| 工具连续失败死循环 | `CircuitBreaker` 熔断 |
| 残留 tool 链 | turn 结束时 `_close_provider_tool_chain()` 清理 |
| 限流/网络错 | 429 退避 + 重试 |
| 单点失败吞错 | server `CrashOnErrorMiddleware` 让未捕获异常**直接崩溃退出**，而非返回 500（宁可炸出来也不静默吞） |

> 这套容错是 atopile Agent 能在长任务里"不烧钱、不死循环"的前提。任何 Agent 都会被 LLM 的不确定性折磨，这些护栏不是可选的。

### 1.4 安全编辑协议（Safe Edit Protocol）——避免 diff 噪声与误删

这是 atopile Agent 处理"改代码"的最佳实践：

1. `project_read_file` 读取，得到带 **`LINE:HASH` 锚点**的行。
2. `project_edit_file` 配 `LINE:HASH` 锚点**精确改**，而非全文件重写。
3. 同文件多处相关编辑**合并进一次**调用。
4. 若返回 hash 不匹配的 remap，用 remapped 锚点重试（不重新读）。
5. **禁用** `project_write_file` 和 `project_replace_text`（太粗暴）。

> 好处：diff 干净、可 review、不会因为 LLM "重写整个文件"而误删别人/别处的代码。对 EDA 这种"一个 `.ato`/`.tsx` 文件可能几百行"的场景尤其重要。

### 1.5 作者化默认（Design Authoring Defaults）——把资深 EE 的工作习惯固化

这套默认把"高级工程师的工程惯例"焊进 Agent 的每一动作：

- **IC 必须包成 wrapper package**（MCU/gate driver/收发器等复杂引脚映射的）。
- **raw parts 放 `parts/`**；需要支撑元件或暴露高层接口的，生成 wrapper。
- **wrapper 暴露标准接口**（ElectricPower/I2C/SPI/CAN/UART），而非裸引脚。
- **顶层 `main.ato` 只 import wrapper，绝不 import 裸 `_package`**。
- **不发明项目本地接口**——stdlib 覆盖的边界先查库。
- **passive 用通用件 + 参数约束**，不选固定厂家 passive；IC/连接器/保护/机械件用具体包。
- **重复的退耦/上拉用数组/循环/模板**。
- **包级验证优先**：每个 wrapper 当独立可构建产品，先各自 build 绿，再做顶层集成（顶层构建主要测集成而非基础正确性）。

> 这套默认的深层意图：**让 Agent 多做"检索 + 组装"（LLM 强项），少做"新颖电路创作"（LLM 弱项 + 语料缺口）**。这正是对抗"`.ato` 语料稀缺"的核心策略，也适用于 TSX 路线。

### 1.6 执行范式（Execution Model）——行为契约

- **行动偏好**：简单任务直接干；复杂任务（2+ IC、新板子、需求不清）直接走 planning skill，不问"要不要规划"。
- **前置批量提问**：用 `design_questions` 一次性结构化收集**所有**设计决策（带建议选项），用户答完后端到端实现，不再停下来问。**绝不零散多轮问。**
- **改前先读、改后验证**：默默读相关文件再改；影响构建输出时跑构建看日志，不假设成功。
- **失败迭代**：工具失败就读错误、调整、重试；穷尽合理方法前不停下报错。

### 1.7 Mediator 系统——Agent 的"元认知"

atopile 在 Agent 主循环外包了一层"元认知"：

- **`suggest_tools`**：基于当前上下文建议下一步可能用到的工具（降低 LLM 漏工具概率）。
- **`update_tool_memory` / `get_tool_memory_view`**：维护"工具记忆"视图，随 turn 演进。
- **`ActivitySummarizer`**：把工具事件翻译成人类可读的"正在编辑/正在构建/正在研究"，喂给 UI 做实时进度。

> 这一层是"Agent 给用户看的"和"Agent 实际做的"之间的翻译层，体验上很值钱。

### 1.8 异步 turn + 中途纠偏（steering）

- **同步 turn**：`POST .../messages` → 等结果。
- **异步 turn（后台）**：`POST .../runs` → 后台任务跑 turn，支持运行中：
  - **steer**（中途追加指导）、**interrupt**（打断）、**cancel**（取消）。
- **build 完成回灌**：订阅内部事件 `INTERNAL_EVENT_BUILD_COMPLETED`，把"Agent 自己触发的构建完成了、结果是这样"作为 steering 注入正在跑的 run——**让 Agent 与它触发的异步构建形成闭环感知**。

> **移植注记（doc12 Q1/Q8）**：atopile 用 Python `asyncio` + `stop_requested` + 进程内 `INTERNAL_EVENT_BUILD_COMPLETED`。移植到本架构（全栈 TS）：异步用 TS 事件循环 + **AbortController** 取代 `stop_requested`；build 回灌改 `runner.on('build_completed')` 跨 Worker→主线程桥（不再用 atopile 进程内事件模型）。下面所有"抄 atopile"的项都按此 TS 化。

> "build 完成回灌"是个很巧的设计：EDA 构建是秒级到十秒级的异步操作，Agent 不能傻等，但也不能"忘掉"它触发了构建。回灌机制解决了这个时序问题。

---

## 2. tscircuit：执行底座的三个精华

tscircuit 没有内置自主 Agent（靠 Skill 注入通用代码 Agent），但它的**执行引擎**有三个对 Agent 至关重要的设计：

### 2.1 Web Worker 沙箱——天生为 LLM 设计

`@tscircuit/eval` 的两个开关直接证明它是 AI harness：

- **`enableFetchProxy`**：源码注释原话——*"Useful when running in restricted environments **(like ChatGPT)** where worker fetch requests are blocked."* 把 Worker 的 fetch 代理到主线程，让 Worker 在受限 Agent 环境也能抓依赖。
- **`disableCdnLoading`**：严格环境禁掉 jsDelivr CDN。

**核心 API（极简，对 Agent 友好）**：tscircuit eval 暴露一组高层能力——"喂入虚拟文件系统（项目可整体执行）、渲染到收敛（跑到所有异步关卡完成）、取结构化 circuit-json、订阅过程事件"。这四步构成一次完整的"执行 + 观测"。

> **虚拟文件系统 + 渲染到收敛是关键**：Agent 的多文件项目（含 import、依赖）可以整体执行，且 Agent 能等到"异步关卡"（如抓真实封装）收敛后拿到完整结果。这组能力包一层薄适配器，基本就是一个可用的"执行引擎接入点"。

### 2.2 多模态反馈——让 Agent "看" PCB

`tsci build --pcb-png preview.png` 把 PCB 渲染成位图给 Agent 看。

> 这是 tscircuit 路线相对 atopile 的明显优势：atopile 的 Agent 主要靠文本日志 + LSP 诊断，tscircuit 让 Agent 能"看图判断布局/布线/拥挤度"。**视觉反馈对 PCB 这种空间布局问题极有价值**——文本 DRC 报告很难让 LLM 理解"这块走线太挤了"，一张图秒懂。

### 2.3 事件总线——Agent 观察"编译过程"

`renderable:renderLifecycle:${Phase}:start/end`、`autorouting:start/progress`、`asyncEffect:start/end`、`board:renderPhaseStarted`、`solver:started`、`renderComplete`。

> Agent 不仅能拿**终态结果**，还能观察**过程**（"现在布线到 60%"、"卡在抓封装"）。这让 Agent 能做分阶段反馈、能判断"是不是卡住了"。tscircuit 把全过程事件化是 atopile 没有完全做到的。

---

## 3. 精华清单：直接抄 / 改造后抄 / 避开

### ✅ 直接抄（atopile，与电路引擎无关，可移植）

| 设计 | 为什么抄 |
| --- | --- |
| Checklist 作为主要持久化 | 对抗 LLM 过早收尾，让"是否做完"成为可判定状态 |
| 消息追踪 + nudge | 对抗 LLM 漏需求 |
| 双路工具分发（managed vs registry） | 纯状态工具快速路径，副作用工具走 domain 层 |
| 安全编辑（`LINE:HASH` 锚点） | 干净 diff、防误删 |
| 作者化默认（IC 包 wrapper、passive 通用、包级验证优先） | 把资深 EE 习惯固化，推 Agent 往"组装"走 |
| 熔断 + 上下文自动缩 + 崩溃即退出 | 生产级容错，防死循环烧钱 |
| Mediator（suggest_tools + tool_memory + activity summary） | 降漏工具率 + 实时进度翻译 |
| 异步 turn + steering + build 完成回灌 | 中途纠偏 + 异步构建闭环感知 |
| `design_questions` 批量前置提问 | 不零散多轮问，省用户时间 |
| LLMProvider Protocol（provider 无关） | 不绑死 OpenAI/Anthropic |

### 🔧 改造后抄（融合两边）

| 设计 | 怎么改 |
| --- | --- |
| atopile 的 `.ato` 检索栈（stdlib_list/examples_search） | 改成对 **TSX + circuit-json** 的检索：库符号查询、示例包、parts 检索 |
| atopile 的 `parts_search`/`parts_install`（LCSC 参数化） | 保留——这是真实可制造的命脉，对接 JLCPCB/LCSC/Digikey |
| atopile 的 picker（约束→选型） | **核心保留**，但对接 circuit-json 的 source 层做参数化筛选 |
| tscircuit 的 `fsMap` + `renderUntilSettled` | 作为执行引擎接入点，让 **TS Agent 主线程经薄适配器调引擎**（Worker 线程，进程内，doc12 Q1） |
| tscircuit 的 `--pcb-png` 多模态 | 接进 Agent 反馈环（让 Agent 看图） |
| tscircuit 的事件总线 | 接进 Mediator 的 activity summary |
| atopile 的 LSP 反馈环 | 对 TSX 用 tscircuit/LSP 诊断；对电路用 check/build 反馈 |

### ⛔ 避开（坑）

| 坑 | 为什么避开 |
| --- | --- |
| 从零造完整 TypeGraph（atopile 的 Zig+ANTLR+求解器全栈） | 工程黑洞。三语言（Zig/Python/TS）、自研语法/解析器/LSP——除非团队很大且长期投入，否则 MVP 期内不可行 |
| 让 LLM 写大量**新颖**的冷门 IC wrapper | 语料弱 + 静默语义错误风险高。用作者化默认把 Agent 推向"组装现成包" |
| GUI 拖拽作为 Agent 输入面 | 传统 EDA（Altium/KiCad）的痛点：AI 无法点像素。坚持**代码优先** |
| 把"选型"做成纯按库存（无电气约束） | tscircuit 的弱点——会选出"有货但电气不满足"的件。必须保留约束维度 |
| 静默吞错 / 假设成功 | atopile 的"崩溃即退出"哲学：宁可炸出来。改后必须验证 |
| 把全部 3D/布线/求解强制打进单文件 bundle | tscircuit 的体积债（10MB+ 强制内联 three.js）。按需 lazy-load |

---

## 4. 一个关键澄清：作者层语言 ≠ Agent 强弱

容易混淆的一点：**atopile 的 Agent harness 强，不等于 `.ato` 语言强。** atopile 的 Agent 设计（checklist/消息追踪/安全编辑/熔断/mediator）**与它用 `.ato` 还是 TSX 无关**——这套 harness 完全可以架在 TSX 作者层上。

同样：**tscircuit 的 TSX 语料强，不等于它的 Agent harness 强。** tscircuit 的 Agent 形态（Skill 注入通用 Agent）相对简单，它没有 atopile 那套自主执行的护栏。

> **这正是本分析的核心机会**：**把 atopile 的 Agent harness（上层）嫁接到 tscircuit 的 TSX + 沙箱 + 多模态（底座）上。** 上层用 atopile 最成熟的部分，底座用 tscircuit 最快上手 + 对 LLM 最友好的部分。详见 [04-架构设计](./04-Agent架构设计.md)。

---

下一站：[03-技术栈选型与论证](./03-技术栈选型与论证.md)——具体用什么技术栈，每个选择为什么。
