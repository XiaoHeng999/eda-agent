# 11 · 用 TS 融合「求解器 + 约束 + 参数化 picker」：实现 pipeline（高层机制）

> 本文是**实现层**——把 [`09`](./09-为什么ato能用求解器而TS不能-gap与融合.md)（为什么有 gap + 融合路径）和 [`10`](./10-技术选型决策-全栈TS还是Python加TS.md)（全栈 TS 决策）落到**高层机制**。
>
> **写法约定（本文）**：只讲 **what / why / 机制**，不写任何代码与实现细节。具体代码、API、类型定义一律不在此文——它们是实现期产物。本文权威性以 [`12-盘问纪要与修订决议`](./12-盘问纪要与修订决议.md)（Q4/B1/B3/B5）为准：**凡与旧版"代码草稿"冲突处，以 doc 12 为准。**
>
> 回答你的核心问题：**怎么用 TS 把求解器、约束、参数化 picker 串起来，让 LLM 既能吃 TS 训练语料红利，又能拿到求解器级别的 agent 上限？逻辑和 pipeline 是什么？**

---

## 0. 结论先行（核心机制：双通道 + 主线程派生）

> **机制是一个"双通道 + 一条派生链"：**
>
> 1. **构造通道（constructional）**：标准 tscircuit JSX 拓扑——LLM 语料红利的主体（~90%）。这条通道吃满 TS 语料。
> 2. **约束通道（declarative，可选糖）**：一组场景化约束组件，每个对应一个定向求解器——把 atopile 的"求解器抬上限"接进 TSX。
> 3. **派生链**：build 时，**主线程**从 TSX 源码静态抽取约束组件（不经执行坍缩）→ 喂定向求解器 → 出参数范围 → picker 据此从 LCSC/JLC 参数化选真实料号 → 回灌进 circuit-json 与 TSX。
>
> **同时拿到两样东西**：LLM 吃 TS 语料（构造通道是标准 tscircuit），又拿到求解器上限（约束通道 + 求解器 + picker 做硬推理）。**gap 被"声明式约束通道"补上，而这条通道对 LLM 只是少量易学的场景组件——不需要它学新语言。**
>
> **铁律（doc 12 Q2/Q3）**：约束通道是**可选糖**，**path D（求解器即工具）是地板**——任何设计都能"只写拓扑 + 调求解器工具"跑通。约束组件只是把"工具调用"持久化进源码。

---

## 1. 设计核心：把"拓扑构造"和"尺寸求解"拆开

这是整套设计的**第一性原理**，也回应 doc 09 的"执行坍缩"问题。

| 关注点 | 谁负责 | 产物 | 坍缩吗？ |
| --- | --- | --- | --- |
| **拓扑**（有哪些件、怎么连） | 构造通道（标准 tscircuit JSX） | `circuit-json`（具体拓扑） | 是（具体值）——但拓扑不需要符号推理 |
| **尺寸**（值该是多少、满足什么关系） | 约束通道（场景组件 → 求解器） | `constraint-IR`（符号关系） | **否**（关系作为"数据"保留） |

**关键洞察**：execution-collapse（执行坍缩）之所以致命，是因为 atopile 把"拓扑+尺寸"都放进一个可被求解的图；tscircuit 把它们都坍缩成 circuit-json 标量。**我们的解法：拓扑让它坍缩（无所谓，拓扑不需要反解），尺寸单独走一条"不坍缩的声明式通道"。**

> **约束通道的精髓：约束是"数据"（metadata），不是"计算"。** 一个"分压"约束组件声明的是"这三个量满足分压方程"这个**关系**——它不在 render 时算出一个具体电阻值（那会坍缩），而是作为一个可被静态抽取的符号关系。求解器之后才把这个关系解成范围。

---

## 2. 约束通道怎么表达（场景化组件 = LLM 友好 + 类型安全）

### 2.1 What：LLM 写什么

同一个 JSX 文件里，LLM 写两类东西：
- **构造通道**：标准 tscircuit 拓扑（`Board`/`Resistor`/`Trace`/`Group`…），~90% 代码，吃满 TS 语料。其中待求解的被动件**留空（不写值）**——这是给求解器/picker 的"空洞"。
- **约束通道（可选）**：少量**场景化约束组件**，每个 1:1 对应一个定向求解器：分压、上拉、退耦、电流预算。它们描述尺寸关系。

**注意命名避让（doc 12 Q4）**：tscircuit core 已有一个几何摆放用的 `Constraint` 组件，电气约束组件**必须改名**（如 `EEConstraint` 或场景化命名 `VoltageDivider`/`Pullup`/`Decoupling`/`CurrentBudget`），以免与几何 `Constraint` 撞车。

### 2.2 Why：场景化组件是甜点

| 方案 | LLM 友好？ | 类型安全？ | 实现成本 | 求解器映射 |
| --- | --- | --- | --- | --- |
| 通用表达式 DSL | 中（要学语法、易幻觉） | ❌ stringly-typed | 高（写解析器） | 要再编译到求解器 |
| **场景化组件** ✅ | **高**（命名场景、props 直观） | **✅**（JSX props + zod） | **低**（每个就是一次求解器调用） | **1:1** |
| 全图符号求解（atopile 式） | 低 | 高 | 极高（工程黑洞） | 全图 |

场景化组件**同时满足四个目标**：LLM 会写（少量、命名清晰、可 RAG 学会）、类型安全（JSX props）、实现便宜（直接调定向求解器）、天然映射求解器。**这是把 atopile 求解器思想"降维"到 TS 的最优形态。**

### 2.3 机制：约束是"数据"，怎么进出（doc 12 Q4 权威修订）

**旧版（已否决）**设想约束组件在 Worker 里把约束写进一个 registry、再从 `CircuitRunner` 取出。**doc 12 Q4 三证互强证明此路不通**：`CircuitRunner` 公开 API 无任何取 side-channel 的方法；Worker 出站消息是控制协议非通用数据通道；core 事件名是类型化有限联合，不能 emit 自定义事件。

**权威机制（doc 12 Q4 决议 B）**：**约束组件的 props 必须是字面量**（`vin="5V"` 而非 `{someVar}`）→ 因此约束关系**不需要经 render 执行**就能拿到 → **主线程用 AST 解析直接从 JSX 源码静态抽取**约束组件的字面量 props，建出 constraint-IR，**完全不进 Worker、不经执行坍缩**。

> 这条机制的好处（doc 12 "一因两果"）：约束 props 必须字面量这条铁律，**既保住 TSX 语料**（字面量是 JSX 最自然的写法，LLM 零学习成本），**又让主线程 AST 抽取成为充分解**（无需 tscircuit 协作，对上游抖动免疫）。

**约束数据结构（constraint-IR）的性质（doc 12 铁律 4）**：constraint-IR 是 **build 期从 TSX 约束组件派生的纯主线程数据，求解完即弃，永不落盘**。**不得**成为任何可手编的独立文件（如 `.constraints.json`）。拓扑/net 信息才取自 circuit-json；约束关系只来自 TSX。

### 2.4 约束通道的"可选糖"地位（doc 12 铁律 3 / Q11）

约束组件**不是必需作者面**。**path D（求解器即工具）是地板**：Agent 一次调用 `solve_and_pick(holes, constraints)` 工具，内部跑完 **solve→pick→writeback**——把 picked 值物化进 TSX 空洞（Q10），**让纯 path D 设计也能 export**（铁律 3 字面成立）。它**不持久化约束关系本身**（只留 picked 值）。约束组件 = **同一套机制 + 额外持久化约束关系**，换来 build 时自动重跑、可 Git/diff/review、`check_constraints` 漂移复验有据。`dry_run:true` 让 path D 工具只返回范围不 writeback（保留"探索方案"能力）。

**违反"可选糖"铁律 = 放弃 TSX 语料优势、退化为 atopile 的风险模型**（强求 LLM 学一套约束语法）。所以约束通道永远排在 path D 之上作为增强，而非地基。

---

## 3. 完整 pipeline（高层，7 阶段 + 反馈环）

```
1. AUTHOR    LLM/人写 JSX：构造拓扑 + 空洞（未填值字段）+ (可选)约束场景组件
             ↑ 90% 是标准 tscircuit（语料红利）；约束组件是少量可选糖
2. EXTRACT   主线程 swc AST 抽取约束组件字面量 → constraint-IR（不坍缩、不落盘）
3. RENDER#1  AST 先把 sentinel 注入每个空洞（schema 必填、空洞永不裸露进 Worker）
             → 再 render → circuit-json（拓扑/net 上下文就绪；空洞以 sentinel 占位）
4. SOLVE     求解器在 constraint-IR + circuit-json 上下文上推理 → 每个"空洞"变量的可接受范围
             → 若约束矛盾 → 报无解（捕获 LLM/人的设计错误，防静默失败）
5. PICK      picker：范围 + part query（kind/package/tolerance/voltage）
             → 参数化搜 LCSC/JLC → 排序（有货/便宜/全约束满足）→ 选最佳（或 PickFailure）
6. WRITEBACK AST 把 picked 值覆盖空洞里的 sentinel（物化进 TSX；circuit-json 供应商字段由 RENDER#2 派生）
7. RENDER#2  带 picked 真实值再 render → 最终 circuit-json
8. VERIFY    DRC/ERC/连通性/退耦/等长（均需 circuit-json）→ 矛盾检测复验
             失败 → 结构化反馈（哪个约束/哪条 DRC/ERC）→ 回到 AUTHOR 让 LLM 改
9. EXPORT    Gerber / BOM / PnP
```

**三个关键性质**：
- **空洞永不裸露进 Worker + 两遍渲染**（doc 12 Q9）：schema 必填字段（如 `resistance`）无值会在 render 抛错——空洞永不以空进入 Worker，RENDER#1 前 AST 注入数值 sentinel 占位求上下文，WRITEBACK 覆盖后 RENDER#2 出真实值。保住 context-dependent solver（current_budget 推断负载 / 电压归因）的表达力。
- **解的回灌让 build 确定化**：picker 选的件物化进 JSX 后，下次 build 无空洞、不再求解（避免每次 build 结果漂移，doc 12 Q10）。
- **8→1 的反馈环是收敛的**：因为反馈是**结构化 + 多模态**（约束无解的细节 / DRC/ERC 错误 / PCB 位图），LLM 能据此改对。

---

## 4. 逐模块机制（what + why，无代码）

### 4.1 constraint-IR（符号关系的数据结构）

**What**：一个纯数据集合，承载约束关系——分压、上拉、退耦、电流预算四类，外加每类对应的"要选什么件"的 part query。

**Why**：求解器需要一个"符号关系图"作为输入（doc 09 §1 的五性质）。constraint-IR 就是这个图，但它**只活在 build 期主线程内存**，不落盘（doc 12 铁律 4），避免双真相升级为 IR 完整性危机。

### 4.2 求解器（定向纯函数）

**What**：四类定向求解器，每个是**纯函数**：吃约束 + 电路上下文，输出"变量范围"或"无解（矛盾）"。

**Why 定向而非全图**（doc 09 §5 / doc 12 Q5）：完整符号求解器（atopile 式）是工程黑洞。定向求解器覆盖高频场景（分压/上拉/退耦/电流），每个独立、可单测、可独立演进。**每个求解器实现必须配单测含边界 + 矛盾用例，并对照 SPICE 抽检**（doc 12 B1/R3 回归网）。

**分压求解器的数学（doc 12 B1 修正，仅讲机制不写代码）**：r_top = (vin − vout)/i，r_bot = vout/i。给定 vin、vout 的范围、i 的范围，对**联合范围**直接算 r_top/r_bot 的最小/最大——关键是端点配对应正确（r_top 最小当 headroom↓且 i↑，最大反之；r_bot 最小当 vout↓且 i↑，最大反之）。若任一区间倒挂 → 报矛盾。**旧版草稿把 imax 端点配反且忽略了 r_bot 与 i 的相关性，会区间倒挂、对合法分压器误报矛盾——已修正。**

### 4.3 picker（约束 → 真实料号）

**What**：吃求解器输出的范围 + part query，对 LCSC/JLC 做参数化筛选，选出有货、便宜、满足全部约束的具体料号（mpn/lcsc/footprint/库存/价格）。

**Why**：这是 atopile 独门能力（约束→选型）的 TS 实现，区别于 tscircuit 的"按库存选"（可能电气不满足）。picker 地基是**低风险**——atopile 已有生产可用的 JLC 参数化搜索实现可照搬（doc 12 Q5 标 P2）。

### 4.4 build 编排器（pipeline 主干）

**What**：把 render → AST 抽取约束 → solve → pick → writeback → verify 串成一条 build 流水线。**全在主线程 + Worker 线程内，进程内调用，零跨语言桥**（doc 10/12 Q1）。

**Why**：编排器是确定性流水线——LLM 只产 JSX，把"变成 PCB/Gerber/选好件"交给这条流水线，LLM 不碰易错的二进制格式（doc 04 §3 的"降低出错面"策略）。

### 4.5 writeback（让 build 确定化）

**What**：picker 选的件**物化进 TSX 空洞**（resistance/mpn 等字段，主线程 AST 变换）——**这是唯一写回目标**。circuit-json 的供应商字段随后由 RENDER#2 从物化后的 TSX 读出，**circuit-json 永远纯派生、非第二真相**（doc 12 Q10；修 doc04 §5.2 的 atopile 式措辞）。物化后空洞消失 → 常规 build 不再重解/重选（漂移检测见 §8）。

**Why AST 而非 LINE:HASH**（doc 12 B3）：LINE:HASH 是 **LLM 读改协议**（doc 05/06）；确定性 codegen（picker 写回值）该用 **AST 变换**。而且 doc 12 Q4 已定主线程 AST 抽取约束——**writeback 复用同一套 AST 工具**（定位目标元件节点、注入 picked 值）。**一处 AST 工具，抽取 + 写回两用。**

**所有权子规则（doc 12 B9）**：picker 写回使 JSX 有两个作者（LLM 写拓扑/约束 + 流水线写 picked 值）。约定：**picked-value 字段（resistance/mpn）流水线 owned，LLM 不手编**；LLM 只编辑拓扑 + 约束。AST writeback 只填空洞字段，不覆盖 LLM 的拓扑/约束。

---

## 5. 两种求解入口（并存，共享同一求解器内核）—— path D 是地板、填空洞（Q11）

| 入口 | 触发 | 做什么 | 地位 |
| --- | --- | --- | --- |
| **A. 已声明的约束**（场景组件） | build 时主线程 AST 抽取 + 自动求解 | solve→pick→writeback **+ 持久化约束关系** | 可选糖 |
| **B. path D 求解器即工具**（Agent 主动调 `solve_and_pick`） | Agent 显式喂 holes+constraints | solve→pick→writeback（**物化 picked 值、填空洞**，但不持久化约束关系）；`dry_run:true` 只返回范围 | **地板（铁律）** |

**两者共享同一套求解器内核**，都跑 solve→pick→writeback、都把 picked 值物化进 TSX（Q10）。**唯一差别**：A 额外持久化约束关系（→ build 自动重跑 / 可 Git-diff / `check_constraints` 漂移复验有据）；B 不持久化关系（→ picked 值无约束可违、永不报 stale，可自由 `re_pick`）。**path D 是地板**：拓扑 + 一次 `solve_and_pick` → 可 export 的板子（铁律 3 字面成立）。`dry_run` 保留"只算范围探索"的旧用途。

---

## 6. 为什么这样做（设计逻辑的 why）

1. **对抗 execution-collapse（doc 09 核心）**：约束通道把"尺寸关系"作为**字面量数据**走主线程 AST 抽取，不进 Worker、不经 render 坍缩 → 符号关系完整保留 → 求解器能反解。**拓扑让它坍缩（无所谓），尺寸不让它坍缩。**
2. **场景化而非通用表达式**：避免写解析器、避免 stringly-typed、避免 LLM 幻觉通用语法；每个组件 1:1 一个定向求解器，实现最便宜。
3. **双通道让 LLM 各取所长**：构造通道吃 TS 语料（LLM 强项），约束通道把硬推理交给求解器（LLM 弱项）。
4. **path D 为地板、约束为糖**（doc 12 铁律 3）：保住 TSX 语料优势不被"强求学约束语法"侵蚀。
5. **进程内、全栈 TS**（doc 10/12 Q1）：build 编排器与引擎同进程，零 IPC 桥；约束走主线程 AST 抽取，对 tscircuit 上游抖动免疫。

---

## 7. 优势

1. **语料红利 + 上限提升同时拿到**：LLM 写标准 tscircuit（90%）+ 少量约束组件（10%，可 RAG 学会），求解器抬上限。
2. **约束选型**（atopile 独门）：picker 吃求解器范围，选出真实有货、电气满足的料号——不是 tscircuit 的"按库存"。
3. **矛盾检测**：约束无解时报错，**捕获 LLM/人的设计错误，防静默语义失败**。
4. **build 确定化**：写回后不漂移，适合 CI（`--frozen` 思想）。
5. **类型安全**：约束组件是 JSX props + zod，编译期查。
6. **对上游免疫**：约束走主线程 AST 抽取，不依赖 tscircuit 任何协作 API（doc 12 Q4 决议 B）。
7. **渐进**：求解器可逐个加；path D 保证不上的场景 LLM 照样能写。

---

## 8. 潜在风险 + 缓解

| 风险 | 说明 | 缓解 |
| --- | --- | --- |
| **约束与拓扑漂移** | LLM 改了拓扑（删了某电阻）但忘删引用它的约束组件 | build 时校验"约束引用的元件名都存在"；缺失 → 结构化报错反馈 LLM。注意（doc 12 Q3）：漂移被定性为**源码层 bug**（两段声明打架），非 IR 完整性危机 |
| **LLM 抽取约束错意图**（path D） | LLM 调求解器时喂错参数 | 求解器矛盾检测兜底；结果回写后 DRC/ERC 复验；**永不未经验证下单** |
| **场景覆盖不全** | 定向求解器只覆盖高频场景，冷门模拟前端算不了 | 推给 web_search + 人/LLM 推理（atopile 同款判断）；评测基准暴露盲区，逐步加求解器。**注意（doc 12 Q5）求解器≠checker**：求解器解取值，ERC 查合法性，不同象限——ERC 是独立要补的洞（见 doc 13） |
| **健全性 < atopile** | JSX 图灵完备，约束组件 props 理论上可写非字面量 | 铁律：约束 props 必须字面量（否则 AST 抽取失败 → 报错）；lint 强制；接受"尽力而为"而非"语言保证" |
| **picker 选不到件** | 约束太紧，LCSC 无满足件 | `PickFailure` 反馈给 LLM：放宽公差/换封装/换系列；这是特性（防选到电气不满足的件） |
| **写回破坏手动编辑** | AST 变换改 JSX 可能覆盖人手调的值 | 只写"空洞"字段（无值的才填）；picked-value 字段流水线 owned、LLM 不手编（doc 12 B9） |
| **picked 值漂移/过期** | 设计约束变了（vout 3.3→5V），已物化的 picked 值不再满足 | 每次 build `check_constraints`（doc 13 #13）复验物化值是否落在声明约束内；不在 → **build 失败**（结构化报 stale，对齐 atopile Contradiction + doc04 §8 不静默吞错）→ Agent 调 `re_pick` 重开空洞重选。常规 build 不重解（物化后无空洞）；删 `--keep-picked-parts` flag（atopile PCB 残留，单编辑面下不存在，doc 12 Q10） |
| **`lock` 语义** | 想把某命名元件钉死、不被重选触动 | 源码 `lock` 标记；`re_pick` 默认跳过 locked 件（CONTEXT.md `lock`，doc 12 Q10） |
| **求解器纯函数的正确性** | 公式写错会系统性误导 | 每个求解器纯函数 + 单测（含边界/矛盾用例）+ 对照 SPICE 抽检（doc 12 B1） |
| **无值空洞能否 render** | **已核验（doc 12 B5 收口 / Q9）**：`resistance` schema 必填（无 `?`/`ZodOptional`/`.default()`），无值电阻在 render 抛错、到不了 SOLVE | 空洞**永不裸露进 Worker**——RENDER#1 前 AST 注入 render-safe **数值** sentinel（非 `"TBD"` 字符串，schema 要求数值），WRITEBACK 覆盖；两遍渲染 pipeline（doc 12 Q9 / §3） |

---

## 9. 端到端示例（讲机制，不贴代码）

**场景**：设计一个 USB-C 供电、3.3V 输出的最小系统（LDO + 分压反馈 + 退耦 + 电流预算）。

**机制走查**：
1. **AUTHOR**：LLM 写构造拓扑（LDO、反馈分压上下臂电阻留空、退耦电容留空）+ 三个约束场景组件（分压：vin/vout/imax 范围、目标电阻；退耦：每脚 100nF + 10µF bulk；电流预算：LDO 额定 ≥ 负载和×余量）。
2. **RENDER**：tscircuit 出 circuit-json（拓扑齐，待解电阻/电容是空洞）；**并行**主线程 AST 抽取三个约束组件字面量 → constraint-IR（不落盘）。
3. **SOLVE**：分压求解器 → 反馈电阻范围；退耦求解器 → 电容值；电流预算 → LDO 最小额定。无矛盾。
4. **PICK**：picker 据范围参数化搜 LCSC → 选有货、满足约束的具体电阻/电容/LDO。
5. **WRITEBACK**：填 circuit-json 料号+值；AST 变换把值写回 JSX 空洞。
6. **VERIFY**：re-render + DRC/ERC → 0 错；render PCB 位图给 Agent 看。
7. **EXPORT**：Gerber + BOM（含真实料号）+ PnP。

**注意**：整个过程 LLM **没有手算**任何电阻值/电容值/电流预算——它只写了拓扑 + 几个约束组件。**硬推理全由求解器+picker 做。这就是"上限提升"的具象。**

（EE 正确性：分压组件应套在"可调稳压器的反馈网络"上，而非固定输出 LDO——doc 12 B2 已纠正旧版草稿的 EE 不符示例。）

---

## 10. 与 atopile 能力对照（这套 TS 方案补齐/还差什么）

| 能力 | atopile | 本 TS 方案 | 说明 |
| --- | --- | --- | --- |
| 从需求反解参数 | ✅ 全图符号求解 | ✅ 定向求解器 | 覆盖高频场景；冷门场景仍靠人/LLM |
| 参数化选型 | ✅ picker | ✅ picker（照搬 atopile JLC 实现，doc 12 Q5 标 P2） | 约束→LCSC 范围筛选 |
| 矛盾检测 | ✅ 求解器 | ✅ 求解器（每个定向） | 防静默失败 |
| 电气规则检查（ERC） | ✅（atopile 本有） | ⚠️ **tscircuit 底座无 ERC，须移植** | doc 12 Q5：ERC 升格一等 checker，见 doc 13 |
| 顺序无关/无控制流 | ✅ 语言保证 | ⚠️ 约束组件约束（非语言保证） | 健全性 < atopile，靠字面量铁律 + lint |
| LLM 语料 | ❌ `.ato` 稀缺 | ✅ TS 决定性优势 | 构造通道吃满语料 |
| 端到端类型 | ✅ TypeGraph | ✅ zod 三端共享 | 全栈 TS 红利 |
| 工程复杂度 | 🔴 Zig+ANTLR+全图 | 🟢 TS 定向函数 | 实现成本低一个量级 |
| 全图符号推理 | ✅ | ❌（刻意不做） | 换简化；高频场景够用 |

> **一句话**：本方案用 ~20% 的 atopile 工程量，拿到 ~80% 的 atopile"求解器上限"价值，**同时保住 TS 的全部语料与生态红利**。**ERC 是 tscircuit 底座丢掉、必须单独补回的象限（doc 12 Q5 / doc 13）**——它不在求解器职责内。健全性确实不及 atopile（接受"尽力而为"），但用矛盾检测 + DRC/ERC + 结果回写验证兜底，对板级设计够用。

---

## 11. 终极回答（直接回你）

> **Q：怎么用 TS 链接好求解器、约束、参数化 picker？**
>
> **A：双通道 + 主线程派生链。** 同一个 JSX 文件里，LLM 写**构造通道**（标准 tscircuit 拓扑，吃语料，待解件留空）+ **约束通道**（可选的场景化组件，每个 1:1 一个定向求解器）。build 时**主线程用 AST 从 JSX 静态抽取**约束组件的字面量 props（不进 Worker、不经坍缩）→ 喂定向求解器 → 出范围 → picker 据此从 LCSC 参数化选真实料号 → AST writeback 回灌进 circuit-json 与 JSX 空洞 → re-render + DRC/ERC 验证。
>
> **Q：如何既吃语料红利又提上限？**
>
> **A：分工 + 地板。** path D（求解器即工具）是**地板**——保证"只写拓扑也能跑通"，TSX 语料优势不被侵蚀。约束组件是**可选糖**——把"一次性求解器调用"持久化进源码。LLM 写它擅长的（TSX 拓扑 + 少量易学约束组件），求解器做它做不到的（符号求解 + 矛盾检测 + 约束选型）。
>
> **pipeline**：AUTHOR → RENDER（circuit-json + AST 抽取 constraint-IR 双产物）→ SOLVE → PICK → WRITEBACK → VERIFY → EXPORT，带 6→1 的结构化反馈环。

---

*衔接：理论基础见 [`09`](./09-为什么ato能用求解器而TS不能-gap与融合.md)，语言决策见 [`10`](./10-技术选型决策-全栈TS还是Python加TS.md)，权威修订（AST 抽取/字面量铁律/ERC/公式修正）见 [`12`](./12-盘问纪要与修订决议.md)（Q2/Q3/Q4/Q5/B1/B3/B5/B9），ERC 移植与 checker 矩阵见 [`13`](./13-checker覆盖矩阵与ERC移植设计.md)，落地路线见 [`07`](./07-实现路线图.md)（P2 阶段）。*
