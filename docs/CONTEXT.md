# EDA Agent · 设计语境词表

本词表是 `docs/`（tscircuit × atopile EDA Agent 重做设计）的**唯一术语权威**。只定义概念「是什么」，不掺实现细节；实现决议见 `12-盘问纪要与修订决议.md` 与 `docs/adr/`。凡与他处措辞冲突，以本词表为准。

## 作者面（Authoring surface）

**construction channel（构造通道）**:
标准 tscircuit JSX 拓扑——作者面中吃满 TS 语料的主体，描述「有哪些件、怎么连」。
_Avoid_: 主通道、normal JSX。

**constraint channel（约束通道）**:
可选的声明式层，由若干约束组件表达电气尺寸「关系」（非具体值），把 atopile 的求解器上限接进 TSX。可选糖，非必需作者面。
_Avoid_: 约束系统、constraints layer。

**constraint component（约束组件）**:
小而命名清晰的 JSX 元素（如 `<VoltageDivider>`），声明一个尺寸关系、与一个定向求解器 1:1 对应。
_Avoid_: `Constraint`（tscircuit 原生几何摆放组件，语义不同、撞名）。

**hole（空洞）**:
构造通道中待求解器/picker 填补的未填电气值字段。因 schema 要求该字段（如 `resistance` 必填），空洞**不能裸露地进入渲染**——必须先被 sentinel 占位，否则 render 抛错。Agent 不手填、只走流水线。
_Avoid_: placeholder、undefined、TBD（TBD 是 sentinel，非空洞本身）。

**sentinel**:
让含空洞的 TSX 能通过渲染而临时填入的 **render-safe 数值占位**（schema 要求数值类型，故不能是 `"TBD"` 字符串——会 fail `string→number` transform）。第一遍 render 前由流水线强制注入、writeback 覆盖。空洞存在即强制注入，非可选。
_Avoid_: dummy value、TBD。

## IR 与坍缩（Truth layer）

**circuit-json**:
唯一持久化 IR——TSX 渲染产出的扁平拓扑+具体值数组。空洞不在其中。
_Avoid_: the JSON、source layer。

**constraint-IR**:
build 期从约束组件派生、求解完即弃的符号关系数据；永不落盘、不得成可手编文件（铁律 4）。
_Avoid_: 约束图、`.constraints.json`。

**execution-collapse（执行坍缩）**:
TSX 渲染成 circuit-json 标量时丢失符号关系——TSX 因此不能像 atopile 图那样被符号求解。
_Avoid_: 编译、flatten。

## 求解、选型与回写（Solve, pick & writeback）

**path D（solver-as-tool）**:
地板——任何设计都能只写拓扑 + 一次 `solve_and_pick` 工具调用（内部 solve→pick→writeback）就跑通到 export；它物化 picked 值进空洞、但**不持久化约束关系**。约束组件 = 同机制 + 持久化约束关系 = 纯糖。`dry_run` 只返回范围用于探索。
_Avoid_: fallback path（它不是降级，是地基）。

**solver**:
定向纯函数，**compute「需要多少」**——从约束算出某变量的取值范围（或报矛盾）、填空洞。**解取值**。
_Avoid_: checker（查合法性，不同象限）。

**solved value（解的值）**:
solver 为某空洞推出的取值范围——瞬态、永不回写落盘。
_Avoid_: picked value（具体料号值，落盘）。

**picker**:
按 solved value 的范围从 LCSC/JLC 参数化筛出有货、满足全部约束的真实件。
_Avoid_: parts_search（按库存搜，非约束选型）。

**picked value（picked 值）**:
picker 选定的具体料号 + 实际电气值，由 writeback **物化进 TSX 源码空洞**（circuit-json 由 re-render 纯派生，非第二真相）；流水线 owned、LLM 不手编。过期（不再满足声明约束）由 `check_constraints` 复验检出、build 失败。
_Avoid_: solved value。

**writeback**:
流水线唯一的写回动作——把 picked value 填进空洞。单一写手，Agent 不直接编辑空洞字段。
_Avoid_: edit、hand-edit。

**lock（锁定）**:
Agent 管理、picker/re_pick 尊重的「把某命名元件钉到某具体件、抗重选」的意图，以**源码标记**形式存在；picked 值已物化进 TSX 时，lock 是唯一让某件在显式重选中不被触动的方式。
_Avoid_: preselect、choose、pin。

## 校验（Verification）

**checker**:
确定性 **verify「已实现值达标没」**的合法性校验器（DRC、ERC、连通性、走线载流）。
_Avoid_: solver（解取值，非查合法性）。

> **compute/verify 对偶**（doc12 Q12）：多数 EE 关注点有两面——solver 算需求值（填空洞），checker 验已实现值达标。两者独立：solver 提议、checker 把关，故 solver 自算的结果仍须过 checker（求解器≠checker）。同一关注点（退耦、载流）常 solver+checker 各一份。

**electrical-quantity attribution（电气量归因）**:
为 tscircuit 底座**不原生携带**的电气量（pin 类型、net 电压、负载耗流）补"来源"的机制——优先级递减 fallback：wrapper 显式 prop（首选）→ net/名启发式 → KiCad 类型映射（改上游）→ 约束组件字面量（path D）→ OPTIONAL 作者标注 → LLM 兜底。solver 与 checker 都消费它；健全性 < atopile（语言层强制），诚实降级。
_Avoid_: 自动提取（字段不存在，不可行）。

**ERC（Electrical Rules Check）**:
一等 checker——移植 atopile 实有 4 类语义（元件/电源短路、类型不兼容、电源源冲突/driver、电源网无压，核验 `erc.py`）；tscircuit 底座无、须补。`current-capacity` 不属此（atopile 亦无，是 solver+走线 DRC）；`required-pin-driven` 即连通性。
_Avoid_: DRC（制造规则，象限不同）。

## 运行时（Runtime）

**harness**:
Agent 外壳运行时——checklist + 消息追踪 + 行动偏好 + 熔断 + mediator；移植自 atopile、引擎无关。
_Avoid_: the agent（agent 指 LLM，harness 是外壳）。

**crash boundary（崩溃域）**:
引擎四周的薄适配器边界——现为 Worker 线程，可热换成 child_process。软边界，非 OS 进程。
_Avoid_: sandbox、process boundary（不是进程）。

## 评测（Evaluation）

**deterministic grade（确定性评分）**:
基准的**一等 pass/fail**——只由确定性 checker 判（连通性/ERC/约束/选型/BOM），不含任何概率子系统（如 autorouter）。保证基准可重复，是"checker=天花板"论点的可证伪载体（Tier-1）。
_Avoid_: 通过率（概率子系统污染时不可重复）、0 DRC（autorouter 概率收敛，对 Agent 非可控）。

**routing attainment（布线达成，Tier-2）**:
autorouter 概率收敛下的制造可达性**附加分**（布线完成率 / "0 DRC 或 unrouted 标 manual-routing-required"），不阻塞 deterministic grade。
_Avoid_: 布线 pass（非一等指标）。
