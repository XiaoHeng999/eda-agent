# 09 · 为什么 atopile 能用求解器，TSX 却不能？——中间的 gap 与融合路径

> 这是整套分析里**最该想透的技术问题**。用户的直觉非常准：TSX 的体验和 scale 好，但"上限没那么高"；求解器是抬上限的方式。那为什么 `.ato` 能上求解器、TSX 不能？gap 在哪？能不能融合？
>
> 本文给出**精确的技术回答**，并用公开研究坐实论点（约束求解在 EDA 的真实先例、Rice 定理对静态分析的根本限制、硬件构造语言 Chisel/SpinalHDL 的同构对照）。

---

## 0. 一句话回答（先给结论）

> **求解器吃的"食物"是「符号化的、静态可提取的、声明式的、无副作用的、有界的约束系统」。`.ato` 这门语言被刻意设计成「本身就是这份约束系统」——编译器把 `.ato` 翻译成一张图，求解器在图上做符号推理。而 TSX 是图灵完备的、命令式的、有副作用的——按 Rice 定理，你无法在不运行它的情况下静态确定它表达了什么；而一旦运行，符号关系就坍缩成了具体的标量，于是没有任何"约束"留给求解器去解了。**
>
> **这个 gap 不是墙，是一道"执行坍缩(execution collapse)"——可以补，但要在 TS 世界里重建"声明式约束通道"。融合完全可行，本文给出 5 条路径和推荐架构。**

---

## 1. 先讲清楚：求解器到底"吃什么"

约束求解器（Cassowary、atopile 的符号求解器、SMT solver）本质上是在一个**约束系统**上做推理。一个约束系统由两部分组成：

1. **变量（variables）**：未知量，如 `r_top`、`r_bottom`、`v_out`、`max_current`。注意——是**符号**，不是值。就像代数里的 `x`。
2. **关系（relations）**：变量之间的等式/不等式/集合归属，如 `r_top = (v_in / max_current) - r_bottom`、`v_out within 3.3V ± 3%`、`r_top ∈ [9.5k, 10.5k]`。

求解器做的事：**在关系网上做全局传播**——把已知范围沿关系传播、归并、检测矛盾、抽出每个变量的可接受边界。它**不需要知道变量的具体值**；它推理的是**关系本身**。

**所以，让求解器能工作，输入必须满足五个性质：**

| 性质 | 要求 | 为什么求解器需要 |
| --- | --- | --- |
| **① 符号化 (symbolic)** | 变量以"数学符号"形式存在，带范围/集合，而非坍缩成具体数 | 求解器推理关系，不求具体值；坍缩成数=已经"解完"了，没空间反向求解 |
| **② 静态可提取 (statically extractable)** | 不运行程序就能把约束系统提取出来 | 求解器要在"求值之前"推理；如果必须运行才能知道约束，那就是在"结果"上而非"规格"上推理 |
| **③ 声明式/顺序无关 (declarative)** | 约束的意义与书写顺序、控制流无关 | 求解器做全局传播，不分先后；顺序敏感的意义无法传播 |
| **④ 无副作用/纯 (pure)** | 表达式不依赖 I/O、随机、可变状态 | 副作用让"同一表达式"在不同时刻意义不同，破坏关系的确定性 |
| **⑤ 有界/有限 (bounded)** | 约束系统的规模在"求值前"就确定且有界 | 无界（运行时才决定有多少约束）→ 求解器面对无限问题，发散 |

> **记住这五条**。下文就用它们逐一对照 `.ato`（满足）和 TSX（不满足）。

### 1.1 先例：约束求解在 EDA 不是 atopile 发明的

这不是 atopile 的独创。在**模拟集成电路综合（analog synthesis / sizing）**领域，约束驱动的自动定尺寸（constraint-driven sizing）是成熟研究方向：用 Lagrange 方法、几何规划、凸优化在器件尺寸与性能指标之间求解（[TUM《模拟电路仿真与优化》课程](https://www.ce.cit.tum.de/eda/lehrveranstaltungen/tum-asia/simulation-and-optimization-of-analog-circuits/)；[Floorplan-aware analog sizing](https://www.sciencedirect.com/science/article/abs/pii/S0167926014000534)）。atopile 做的是把这套思想从"IC 内部晶体管尺寸"搬到"板级元件选型"，并用一门 DSL 把约束"原生化"。**所以"求解器抬上限"在 EDA 里有坚实的工程与学术依据。**

---

## 2. 为什么 `.ato` 满足这五条（语言被设计成"就是约束系统"）

`.ato` 不是"恰好"能被求解——它是**被倒推设计**成求解器的输入的。逐条对照：

| 性质 | `.ato` 怎么满足 | 机制 |
| --- | --- | --- |
| ① 符号化 | **字面量本身就是集合(Set)**：`10kohm +/- 5%` 不是数 10000，是范围对象 `[9.5k,10.5k]`；`assert` 里的参数是符号变量 | 求解器的 Sets/Literals/Parameters 类型系统（atopile solver skill） |
| ② 静态可提取 | **编译器把 `.ato` 翻译成 TypeGraph**——每个参数/连接/约束都是图里的显式节点/边，**不运行就有** | ANTLR → AST → TypeGraph → Linker |
| ③ 声明式 | **无控制流、无副作用、顺序无关**（atopile 04 文档原文："no control flow, no side effects, order-independent"） | 语言设计 |
| ④ 纯 | 同上，无 I/O/随机/可变状态 | 语言设计 |
| ⑤ 有界 | `for` 循环是**精化期(elaboration)**展开、确定性有界；约束数在编译期可定 | DeferredExecutor |

**关键证据：`assert` 是一等约束原语。** 在 `.ato` 里，一条断言（如"r_top 等于 (v_in / max_current) − r_bottom"、"v_out 落在 3.3V ± 10% 内"）在编译时直接挂成 TypeGraph 里的一条求解器操作数接线边。求解器拿到的不是"代码"，而是**一张已展开的关系图**：

```
r_top ──depends_on── v_in, max_current, r_bottom   （等式关系）
v_out ──within── [2.97V, 3.63V]                     （范围约束）
```

然后符号求解器在上面做：传播范围、归并、消除同余(congruence)、子集/超集合并、矛盾检测，最后 `try_extract_superset()` 抽出 `r_top` 的边界 `[lo,hi]`，交给 picker 去 LCSC 选满足的真实料号。**全程不运行电路、不求具体值——纯符号推理。**

> 这就是 atopile 能做"从电流/纹波需求**反解**电阻值"的根本：**它的语言把"声明"直接编译成了"可被符号推理的图"，没有经过"执行"这一步坍缩。**

---

## 3. 为什么 TSX 不满足这五条（gap 的技术内核）

这是本文的核心。逐条对照，每条都致命：

| 性质 | TSX 的情况 | 后果 |
| --- | --- | --- |
| ① 符号化 | `resistance="10kohm"` 被 props 解析成**标量 10000**；类型系统里没有"范围/集合/符号变量"这一等公民 | 一进 IR 就坍缩成数，没有符号关系可推理 |
| ② 静态可提取 | **图灵完备 + 命令式 + 副作用 → 按 Rice 定理不可静态确定语义**（见 §3.1） | 必须"运行"才知道电路长什么样 |
| ③ 声明式 | React 自顶向下渲染，**有循环/条件/副作用**，顺序敏感 | 意义依赖执行，无法全局传播 |
| ④ 纯 | 允许 hook、fetch、随机、可变状态 | 同一表达式不同时刻不同意义 |
| ⑤ 有界 | 运行时才决定渲染多少节点（`Array.from({length: runtime_n})`） | 约束数运行时才知，求解器面对动态规模 |

### 3.1 为什么"静态可提取"这关 TSX 过不去——Rice 定理

这是最硬的理论根据。[Rice 定理](https://en.wikipedia.org/wiki/Rice%277s_theorem)说：

> **任何图灵完备语言程序的非平凡语义性质，都是不可判定的(undecidable)。**

意思是：**不存在一个通用算法，能在不运行一个 TS 程序的情况下，确定它表达了什么电路**（"这个 `<resistor>` 最终会被渲染吗？""`resistance` 最终是多少?""它依赖哪些其他参数?"——这些都是非平凡语义性质，不可判定）。

实践含义（搜索结果也确认）：静态分析工具只能用**sound 近似、有界分析、启发式**来"逼近"——永远做不到像 `.ato` 编译器那样**完整、可靠地**提取约束系统。

具体到 tscircuit，考虑一段完全合法的 TSX：电阻的**数量**由一次网络请求的结果决定（运行时才知道），某个阻值由一个不透明函数 `pickResistorBasedOn(...)` 算出，另一个阻值由 `computeDivider(...)` 算出，整组元件用 `Array.from` 按运行时数量循环渲染。

**你无法在不运行它的情况下**知道：渲染了几个电阻？阻值是多少？`computeDivider` 的输出依赖什么？这些问题的答案藏在那几次网络请求和不透明函数的运行时行为里。**静态分析到此为止。**

### 3.2 而一旦你"运行"它——符号信息就没了（执行坍缩）

这是 gap 的本质。tscircuit 的 React Fiber 跑 60 阶段流水线，把 TSX **执行**成 circuit-json。执行的过程是**坍缩**：

```
TSX 里的符号关系：  r_top = (v_in / max_current) - r_bottom        ← 有关系，可反解
        │  执行（React render + props 解析）
        ▼
circuit-json：     source_simple_resistor { resistance: 10000 }     ← 关系没了，只剩具体值
```

执行后，circuit-json 里 `r_top` 就是一个数 10000。"10000 是怎么来的？它和 `v_in`/`max_current` 什么关系？"——**这些信息在坍缩中丢失了**。剩下的只是"一个 10k 电阻"这个具体事实，**没有任何约束留给求解器**。

> **circuit-json 是"渲染/序列化目标"，不是"推理基底"**（见 [01 §3](./01-双范式对比与本体论.md)）。它是执行的**结果**，不是规格。在结果上你只能"验证"（DRC），不能"反解"。

### 3.3 同构对照：tscircuit 就是"PCB 版的 Chisel/SpinalHDL"

这个类比极有说服力。[Chisel](https://www.chisel-lang.org/) / SpinalHDL 是 Scala 嵌入的**硬件构造语言(Hardware Construction Language)**：你写 Scala 程序，它**执行(elaborate)**出硬件图，再 lower 成 Verilog。它们是**生成式/构造式**的——"你写一段会运行的代码去**建造**硬件"。

关键：**Chisel/SpinalHDL 不做约束求解**。它们 elaborate（执行）出一个确定的电路，不反解参数。为什么？因为它们和 tscircuit 同构——都是"通用语言嵌入的生成器"，都是构造式，都通过执行产出具体结果。

> **tscircuit = "PCB 版的 Chisel"。** 它用 React Fiber 代替 Scala 来"执行建造"，本质同构：**写一段会运行的代码 → 执行 → 出具体电路**。Chisel 不求解，所以 tscircuit 也不求解——这不是 tscircuit 漏了功能，是构造式范式天然不产生可解的约束系统。

而 atopile 走的是另一条路：**声明式约束语言**（类比 SQL/Prolog，"声明要什么，求解器解出合法解"）。这才是求解器能登场的范式。

### 3.4 一句话定义 gap

> **gap = "执行坍缩(execution collapse)"：TSX/Chisel 通过执行把符号关系坍缩成具体标量；`.ato` 通过编译把声明保持为符号关系。求解器只能在后者上工作。**

---

## 4. gap 的可视化：同一段意图，两种命运

```
                       用户意图："3.3V ± 3% 输出，最大 100uA 的分压器"
                                       │
                ┌──────────────────────┴──────────────────────┐
                ▼                                             ▼
        写成 .ato（声明式）                            写成 TSX（构造式）
   assert v_out within 3.3V +/- 3%                  <VoltageDivider
   assert max_current within 10uA to 100uA            vout="3.3V" imax="100uA" />
   r_top = (v_in/i) - r_bottom
                │                                             │
        编译（不执行）                                  执行（React render）
                ▼                                             ▼
        TypeGraph（符号关系图）                     circuit-json（具体标量）
   r_top ──depends_on── v_in,i,r_bottom             source_resistor{r_top:10000}
   v_out ──within── [3.2V,3.4V]                     source_resistor{r_bot:33000}
                │                                             │
        求解器符号推理                                  ❌ 没有关系可推理
   → r_top ∈ [85k,105k], r_bot ∈ [30k,36k]            只能验证（DRC），不能反解
        │                                             只能按库存选型，不能按约束选型
        ▼
   picker 选满足约束的真实料号
```

**左边能反解、能选型、能矛盾检测；右边只能验证、按库存选。这就是"上限差距"的来源。**

---

## 5. 能融合吗？能——五条路径（经 doc12 收敛）

好消息：**gap 不是墙，是可补的"约束通道缺失"。** atopile 自己的评估文档（`atopile/docs/projection/06`）就明确点了第三条路："TSX 作者层 → 编译 → atopile TypeGraph → 求解器"。下面给出 5 条融合路径，按"实现成本 / 上限提升 / 健全性(soundness)"评估。

> **⚠️ doc12 收敛决议（[doc12 §1 铁律3/铁律4 + Q4](./12-盘问纪要与修订决议.md)）——读这 5 条路径前先记住**：① **path D（求解器即工具）是地板/铁律**，任何设计都能"只写拓扑 + 调求解器工具"跑通；A/B/C 都是 path D **之上的可选糖**，不是平行替代。② 约束抽取机制定为 **B=主线程 swc AST 抽取 JSX 约束组件的字面量 props**（否决了"运行时 registry 跨 Worker"——CircuitRunner 无取 side-channel 的 API）；约束组件**必须改名**（避让 tscircuit 已有的几何 `Constraint`，用 `EEConstraint` 或 `VoltageDivider`/`Pullup` 等场景化命名）。③ **constraint-IR 永不落盘**，是 build 期派生物。下文 5 条路径是"探索"，最终机制以 [doc11](./11-用TS融合求解器与约束与picker-实现pipeline.md)/doc12 为准。

### 路径 A：约束抽取（constraint extraction）——TSX 内嵌声明式约束通道（可选糖）

**思路**：让 TSX 继续负责"建造拓扑"，但**额外**用一个声明式子语言表达约束。约束不经过执行，由**主线程 swc AST** 直接从约束组件的字面量 props 提取成 constraint-IR。

**做法**：注释、装饰器、专用组件三种载体，共同点是**约束只承载字面量数据**（一个"分压"约束就声明 v_in/v_out/imax 三个量的关系，不调任何运行时函数）。**主线程 swc AST** 在 build 时（不运行 React、不跨 Worker）扫这些字面量 → 建 constraint-IR（不落盘，doc12 铁律4）→ 喂定向求解器。

- ✅ 成本：低（一个解析器 + 派生图）。
- ✅ 上限：中高（覆盖分压/上拉/电流预算/退耦等高频场景）。
- ⚠️ 健全性：**只能抽"显式声明"的约束**。若阻值是 `computeThing()` 算的，抽不到——但这正是"推 Agent 往组装走"要的：要可解，就显式声明约束，别藏进不透明函数。

### 路径 B：受限 TSX 子集 → 编译成图（atopile-hybrid，终态）

**思路**：定义一个 TSX 的**受限子集**（或 JSX 方言），用编译器**保证**它是声明式的，然后翻成约束图（类似 atopile gentypegraph）。

**限制**：render 里禁副作用、禁不透明函数算参数、禁无界循环、参数必须来自约束字面量或求解变量。

- ✅ 上限：高（健全，编译器保证可解）。
- 🔴 成本：高（要写 JSX→图的编译规则 + 强制限制的 linter/checker；React 组件树 ≠ module/interface/trait 图，映射非平凡）。
- 🔴 代价：失去 TS 的图灵完备灵活性（这正是 atopile 押注、tscircuit 放弃的东西）。

> 这是 atopile 评估里说的"两全但代价真实"的终态。**不建议 MVP 阶段做**，适合长期、且团队愿意维护一个受限方言时。

### 路径 C：双重表示（TSX 构造 + 图推理，并行同步）

**思路**：TSX 正常跑出 circuit-json（具体）；**同时**从并行声明式通道（路径 A 的约束 + 内置 EE 规则）建约束图。求解器在图上推理，结果**回灌** TSX：求解器算出"r_top ∈ [9.5k,10.5k]"，codegen 生成 `<resistor resistance={picked} />`，picker 填具体值。

- ✅ 两种表示各司其职：TSX 给人/LLM，图给求解器。
- ✅ 上限：高。
- ⚠️ 成本：中（要维护两套表示的同步——靠 refdes/name 对账）。
- ⚠️ 风险：两套表示可能漂移（TSX 改了拓扑但忘了改约束）。**缓解**：把约束和元件绑在同一个文件/组件里（场景化约束组件引用同组件内的元件名）；build 时校验"约束引用的元件名都存在"（doc12 Q3：漂移是源码层 bug，非 IR 完整性危机）。

### 路径 D：求解器即工具（solver-as-tool）——MVP 首选

**思路**：**根本不去静态抽取 TSX**。让 LLM 当"抽取器"：Agent 读 TSX、理解意图，**显式**把约束作为参数喂给求解器工具。一次调用就是一次"解分压"或"选电阻"——输入是约束（如 vin/v_out/imax 的范围），输出是参数范围，再交给 picker 选具体件。

- ✅ 成本：最低（求解器是纯函数，不碰 TSX 静态分析）。
- ✅ 上限：中（覆盖高频场景；复杂约束靠 LLM 拆解）。
- ⚠️ 健全性：**LLM 抽取不 sound**——LLM 可能理解错意图、喂错约束。**缓解**：求解器做矛盾检测（无解时报错，捕获 LLM 的错）；结果回写 TSX 后用 DRC 兜底。

> **这正是 [03/04 文档](./03-技术栈选型与论证.md) 推荐的 MVP 路线**。它把 atopile 求解器的"算得对"能力，以最低成本嫁接到 TSX 底座上。

### 路径 E：符号执行/抽象解释（研究级，不建议）

**思路**：用**抽象解释器**跑 TSX，把值追踪成符号范围而非具体数（程序分析里的 symbolic execution）。理论上能从命令式代码恢复符号信息。

- 🔴 成本：极高，一般情况不可判定（Rice 定理），只能有界/启发式近似。
- 🔴 结论：**不适合工程实践**，列出只为完整性。

### 路径决策矩阵

| 路径 | 实现成本 | 上限提升 | 健全性 | 适用阶段 |
| --- | --- | --- | --- | --- |
| **D 求解器即工具** | 🟢 低 | 🟡 中 | 🟡 LLM 抽取(不 sound) | **MVP（现在做）** |
| **A 约束抽取（注释/组件）** | 🟢 低 | 🟡 中高 | 🟡 仅显式声明 | **MVP 后扩展** |
| **C 双重表示** | 🟡 中 | 🟢 高 | 🟡 需同步 | **规模化** |
| **B 受限子集编译** | 🔴 高 | 🟢 高 | 🟢 编译器保证 | **终态（长期）** |
| **E 符号执行** | 🔴 极高 | 🟢 高 | 🟡 有界近似 | ❌ 不做 |

---

## 6. 推荐的融合架构（分阶段，D→A/C→可选 B）

把"求解器抬上限"的能力，**渐进地**接入 TSX 底座：

### 阶段 1（现在）：路径 D —— 求解器即工具

- 实现 5 个定向求解器（分压/上拉/电流预算/退耦/矛盾检测）+ picker（见 [04 §5](./04-Agent架构设计.md)）。
- Agent 显式调用，LLM 做意图→约束的翻译。
- **立刻拿到 atopile 80% 的"算得对"价值，零静态分析成本。**

### 阶段 2（扩展）：路径 A —— 约束组件 + 主线程 swc AST 抽取（doc12 Q4）

- 引入场景化约束组件（`<VoltageDivider>`/`<Pullup>`/... 或 `<EEConstraint>`，**改名避让 tscircuit 几何 `Constraint`**，doc12 Q4）。约束组件 props **必须是字面量**（铁律）。
- 写一个**主线程 swc AST 抽取器**（非运行时 registry、非跨 Worker）：扫约束组件字面量 props → 建 constraint-IR（in-memory，**永不落盘**，doc12 铁律4）→ 喂求解器。
- 好处：约束**持久化在 TSX 里**（可 Git/diff/review），不再只活在 Agent 的一次调用里；求解器能在 build 时自动跑（不依赖 Agent 记得调）。

### 阶段 3（规模化）：路径 C —— 双重表示 + build 时自动求解

- circuit-json（具体）与 constraint-IR（符号，build 期派生）并行，靠 refdes/name 对账。
- build 流水线里**自动**跑求解器 + picker：用户/Agent 写完 TSX，build 时求解器自动算退耦、反解阻值、选 passive、检测矛盾。
- 这时 TSX 路线就**追平了 atopile 的核心能力**，同时保住了 TS 语料与生态。

### 阶段 4（可选/长期）：路径 B —— 受限子集

- 仅当发现"约束必须健全保证可解"成为刚需（如安全关键/自动量产），才投入受限方言 + 编译器。多数场景阶段 3 已够。

### 架构图（阶段 3 终态，doc12 Q4 对齐）

```
TSX 作者层（人/LLM 写）
   ├── 构造拓扑：Board / Resistor(name,无值) / Trace …（吃语料，待解件留"空洞"）
   └── 声明约束：场景化约束组件 <VoltageDivider vin vout imax …>（props 字面量，可选糖）
        │
        ├──► 执行（Worker 线程，React Fiber 60 阶段）──► circuit-json（具体标量+空洞）──► 渲染/Gerber/DRC/ERC（验证）
        │
        └──► 主线程 swc AST 抽取（不执行、不跨 Worker）──► constraint-IR（符号关系，不落盘）──► 求解器 ──► picker ──┐
                                                                                                                    │
        回灌（双写）：填 circuit-json 供应商料号 + 实际值 ◄──────────────────────────────────────────────────────────┘
        回灌（B3）：swc AST 把 picked 值写回 TSX 空洞字段（流水线 owned，LLM 不手编，doc12 B9）
```

**两条链并行**：执行链产出具体电路（tscircuit 强项），抽取链产出符号约束（atopile 强项）。**这就是融合。**（path D 为地板：不写约束组件时，Agent 直接调求解器工具也能用上求解器。）

---

## 7. 上限提升的量化：没有求解器 vs 有求解器

用户问的"上限"，可以具体化为这些能力。融合后 TSX 路线能补齐：

| 能力 | 纯 TSX（无求解器） | 融合后（+求解器） | 差距来源 |
| --- | --- | --- | --- |
| 从需求**反解**元件值 | ❌ 必须人/LLM 拍值 | ✅ 求解器解方程组 | 符号关系 |
| 参数化**自动选型** | ⚠️ 按库存（可能电气不满足） | ✅ 按约束筛选 | 符号范围 |
| **矛盾检测**（选不到件时报错） | ❌ 静默失败 | ✅ 求解器报无解 | 全局传播 |
| **退耦/上拉自动生成** | ❌ 人/LLM 手写 | ✅ 规则求解器 | EE 规则引擎 |
| **电流/热预算校验** | ❌ 无 | ✅ 电流预算求解 | 符号传播 |
| 验证（DRC/连通性） | ✅ | ✅ | （两者都有） |
| 流畅度/语料/生态 | ✅ TS 决定性优势 | ✅ 保留 | TSX 底座 |

> **结论**：融合后，TSX 路线**既保住"流畅度/规模"的上限（TS 语料），又补上"正确性/自动化"的上限（求解器）**——这正是用户想要的"两全"。代价是阶段 2/3 要建约束通道（抽取器 + 派生图），但远比"从零造 TypeGraph"轻。

---

## 8. 诚实的风险声明

1. **LLM 抽取不 sound（路径 D）**：Agent 可能理解错意图、喂错约束。**缓解**：求解器矛盾检测兜底 + DRC 兜底 + 结果回写后验证。永远不要让求解器结果不经验证就下单。
2. **约束通道漂移（路径 A/C）**：TSX 改了拓扑/参数但忘了改约束 → 约束图与电路不一致。**缓解**：约束绑定 refdes（同组件内引用）；build 时校验"约束引用的 refdes 都存在"。
3. **不透明函数抽不到（路径 A）**：若阻值由 `computeThing()` 算，抽取器无能为力。**这恰恰是特性而非缺陷**——它强制"要可解就显式声明"，推设计往声明式走（atopile 的同款哲学）。
4. **健全性永远不及 atopile（除非走路径 B）**：TSX 路线的求解器是"尽力而为"，atopile 是"语言保证"。对安全关键场景，承认这个差距，或最终走路径 B。
5. **求解器覆盖有边界**：定向求解器覆盖高频场景，冷门模拟前端/复杂约束仍需人/LLM 推理。这不是融合能解决的——是 EE 语义深度本身的天花板（见 [01 §6](./01-双范式对比与本体论.md)）。

---

## 9. 终极结论

> **1. 为什么 `.ato` 能用求解器、TSX 不能？**
> 因为求解器吃"符号化、静态可提取、声明式、纯、有界"的约束系统；`.ato` 被设计成"编译后就是这份约束系统"（TypeGraph），求解器在图上符号推理。TSX 图灵完备+命令式+副作用，按 Rice 定理无法静态确定语义；一旦执行，符号关系坍缩成具体标量（circuit-json 是渲染目标，非推理基底），于是没有约束可解。tscircuit 与 Chisel/SpinalHDL 同构——都是"执行建造"的生成器，天然不产生可解约束系统。
>
> **2. gap 是什么？**
> **"执行坍缩(execution collapse)"**：构造式语言通过执行把符号关系坍缩成具体值；声明式语言通过编译把声明保持为符号关系。求解器只能活在后者。
>
> **3. 能融合吗？能。**
> 在 TSX 底座上**重建一条声明式约束通道**（求解器即工具 → 约束注释/组件 + 静态抽取器 → 双重表示并行）。这样既保住 TS 的语料/规模/体验上限，又补上求解器的正确性/自动化上限。代价是建抽取器+派生图，远比造完整 TypeGraph 轻；健全性不及 atopile（除非走受限方言终态），但用 DRC + 矛盾检测 + 结果验证兜底，对绝大多数场景够用。
>
> **一句话**：**TSX 的"上限低"不是因为 TS 差，是因为构造式范式不产生可解约束；补上声明式约束通道，上限就上来了——而且你不用放弃 TS 的任何优势。**

---

## 参考资料

- [Rice's theorem — Wikipedia](https://en.wikipedia.org/wiki/Rice%277s_theorem)（图灵完备程序非平凡语义性质不可判定 → 静态分析根本限制）
- [Simulation and Optimization of Analog Circuits — TUM EDA](https://www.ce.cit.tum.de/eda/lehrveranstaltungen/tum-asia/simulation-and-optimization-of-analog-circuits/)（约束/优化驱动的模拟电路定尺寸，求解器在 EDA 的先例）
- [Floorplan-aware analog IC sizing and optimization](https://www.sciencedirect.com/science/article/abs/pii/S0167926014000534)（constraint-driven analog synthesis）
- [Chisel — Constructing Hardware in a Scala-Embedded Language](https://www.chisel-lang.org/)（硬件构造语言，elaboration 生成式，tscircuit 的同构对照）
- [The Future of Circuit Boards: Code, Constraints, and LLMs — Electronics.dev](https://electronics.dev/p/the-future-of-circuit-boards-code-constraints-and-lls)（atopile × tscircuit 创始人对谈，约束 vs 代码的范式分野）
- [Atopile vs tscircuit — Hacker News 讨论](https://news.ycombinator.com/item?id=43799806)
- 本仓库源码级分析：`atopile/docs/projection/{01,02,05,06}`、`tscircuit/docs/projection/{02,03,05}`、`tscircuit/docs/analysis/02`（求解器/TypeGraph/circuit-json 的实现细节出处）

---

*衔接：本文是对 [01-双范式对比与本体论](./01-双范式对比与本体论.md) §6「混合路线」与 [03-技术栈选型与论证](./03-技术栈选型与论证.md) §5「定向求解器」的深度展开。落地实现见 [04-Agent架构设计 §4-5](./04-Agent架构设计.md)。*
