# 04 · Agent 架构设计

> 基于前述技术栈，本文给出**完整的 EDA Agent 架构蓝图**：分层、数据流、IR、求解器、与用户的协作闭环。核心设计目标：**让 Agent 能从一句话走到一块可制造的电路板，且每一步可观测、可纠偏、可判定完成。**

---

## 1. 设计北极星

一句话：**Agent 是产品，电路引擎是它的"手脚"，求解器/checker 是它的"裁判"，TSX 是它说的话，circuit-json 是它思考的中间结果。**

四条不可妥协的设计约束（来自两个项目的教训）：

1. **代码即真相**：MVP 真相源 = **TSX（+ config）**，原理图/PCB/3D/BOM/Gerber 全是投影。（`manual-edits.json` 为 P2+ 预留的第二编辑面，MVP 不作编辑目标——见 §6.3 与 docs/12 §4 B4。）→ Agent 主路径只产 TSX，把"变成 PCB/Gerber"交给确定性流水线（LLM 不碰二进制 PCB）。
2. **确定性反馈**：Agent 的每一步都要能拿到**结构化 + 多模态**反馈（DRC/网表/放置/PCB 位图）。这是 agentic loop 能收敛的前提。
3. **可判定的完成度**：用 checklist + 消息追踪让"Agent 做完没有"成为系统状态，而非靠 LLM 自述。
4. **崩溃域软边界**：Agent 循环、电路引擎、构建、检索各在职责边界内；引擎跑 **Worker 线程**（非独立进程），隔离边界 = `CircuitRunner` 薄适配器（[doc12 铁律2](./12-盘问纪要与修订决议.md)），原生崩高频时可热换成 child_process，上层零改动。

---

## 2. 分层架构

```
┌─────────────────────────────────────────────────────────────────────┐
│  L5  交互层    React 前端（Agent 聊天 + circuit-json 多视图 + PCB 编辑）│
├─────────────────────────────────────────────────────────────────────┤
│  L4  Agent 层  TS · Hono（单 Bun/Node 进程）                          │
│       AgentRunner（ReAct 循环）· LLM provider · ToolRegistry           │
│       Checklist + Message Tracking · Mediator · CircuitBreaker        │
│       定向求解器 · picker · ERC（doc13）                               │
├─────────────────────────────────────────────────────────────────────┤
│  L3  编排层    工具适配器（把领域能力翻译成确定性工具调用）              │
│       build_run / check_* / render_pcb_png / export / layout_*        │
├─────────────────────────────────────────────────────────────────────┤
│  L2  引擎层    TS（复用 tscircuit）                                    │
│       @tscircuit/eval 沙箱 · @tscircuit/core 60 阶段 · autorouter      │
│       circuit-json IR · circuit-to-svg · 导出器                       │
├─────────────────────────────────────────────────────────────────────┤
│  L1  检索层    parts_search（LCSC/JLC/Digikey）· datasheet · registry  │
├─────────────────────────────────────────────────────────────────────┤
│  L0  持久层    SQLite（agent_events/messages/checklist/build_history） │
│                + 工作区文件系统（TSX/manual-edits/config/产物）         │
└─────────────────────────────────────────────────────────────────────┘
        ◄──── 事件总线（agent_progress / build_state / render_phase）贯穿 L2↔L4↔L5 ────►
```

### 各层职责边界（护栏）

| 层 | 只做 | 禁止 |
| --- | --- | --- |
| **L5 前端** | 渲染 + 发 action + 流式显示进度 | 不跑 LLM、不跑电路引擎 |
| **L4 Agent** | LLM 循环、工具编排、状态机、求解 | 不直接渲染几何、不直接写 PCB 二进制 |
| **L3 编排** | 把领域能力包成确定性工具接口 | 不内含业务推理（推理归 L4 LLM + 求解器） |
| **L2 引擎** | 跑电路、出 circuit-json、渲染、导出 | 不调 LLM |
| **L1 检索** | 查件、读手册 | 不改设计 |
| **L0 持久** | 存 | 无业务逻辑 |

> atopile 的教训："server 崩溃即退出"是对的（不静默吞错）。**但本架构引擎不跑子进程**——L2 引擎对 L4 是 **Worker 线程 + 薄适配器**（崩溃域软边界，[doc12 铁律2/Q1](./12-盘问纪要与修订决议.md)）。构建执行也复用同进程的 `CircuitRunner`，原生崩高频时才把适配器热换成 child_process。

---

## 3. 核心数据流：一句话到一块板子

```
用户："做一个带 USB-C 供电的 ESP32-C3 最小系统"
   │
   ▼
[L4 Agent] planning（复杂任务）→ design_questions 批量问（用哪家 LDO？是否引出 USB D+/D-？）
   │  用户答完
   ▼
[L4 Agent] checklist_create（带可验证 criteria）
   │
   ▼
[L4 Agent] parts_search + web_search（研究参考设计）→ parts_install（建 wrapper）
   │
   ▼
[L4 Agent] 安全编辑写 main.tsx（按功能分组、连线、引出标准接口）
   │
   ▼
[L4 Agent] 求解器介入（可选"约束优先"模式）：
   │   电流预算求解 → LDO 额定 ≥ 负载和；退耦规则 → 每电源脚 100nF
   │
   ▼
[L4 Agent] build_run（fsMap 喂 L2 引擎）
   │
   ▼
[L2 引擎] @tscircuit/eval executeWithFsMap → renderUntilSettled → circuit-json
   │        （60 阶段：source 网表 → schematic → pcb → 布线 → DRC）
   │  事件流（autorouting:progress / render_phase）一路推回 L5
   ▼
[L3 编排] check_netlist + check_placement + render_pcb_png（多模态）
   │
   ▼
[L4 Agent] 读 DRC + 看 PCB 位图 → 改 layout/连接/封装 → 回到 build_run（迭代）
   │  （checklist 逐项 doing→done）
   ▼
[L4 Agent] 全部 done → export（gerbers/bom/pnp）→ report_bom / manufacturing_summary
   │
   ▼
一块可制造的板子（Gerber zip + BOM + P&P → JLCPCB）
```

**关键**：Agent **主路径只产 TSX**。它不直接生成 circuit-json、不直接画 PCB（布局微调除外）。TSX → circuit-json → Gerber 这条链是**确定性的**，把"变成可制造文件"交给流水线，LLM 不碰易错的二进制格式。这是 atopile 验证过的"降低出错面"策略。

---

## 4. IR 与"约束视图"（本架构的独到设计点）

### 4.1 主 IR：circuit-json

扁平 `AnyCircuitElement[]`，五层（source/schematic/pcb/cad/simulation）+ `kicad_*` + `*_error`。来自 tscircuit，直接复用。它是**序列化/渲染/导出/LLM 读改**的目标。

### 4.2 派生视图：constraint-IR（in-memory，build 期建，求解完弃，永不落盘）

circuit-json 的 source 层是网表，**坍缩后不承载"参数依赖"语义**（doc12 Q3 事实修正：从 circuit-json source 层已无可提取的符号关系）。求解器需要的符号关系，**只能从 TSX 约束组件派生**（doc12 Q4：主线程 swc AST 抽取约束组件的字面量 props）。拓扑/net 成员关系才取自 circuit-json。

**constraint-IR 结构（机制）**：
- 节点：Parameter（resistance/capacitance/voltage/current）· Net · Component
- 边：depends_on（参数依赖，来自约束组件声明的方程）、member_of（pin→net，取自 circuit-json）、bridges（串联关系）

**何时建**：build 时主线程从 TSX 约束组件字面量 props 抽取（doc12 Q4 决议 B），或 Agent 调求解器工具时（path D）显式喂入。求解完即弃，**不持久化、不落盘、不是可手编独立文件**（doc12 铁律4）。

**为什么不持久化**：避免 atopile 那种"图是 append-only 全局真相"的工程复杂度。constraint-IR 是 TSX 约束组件的"临时派生"，TSX + circuit-json 才是真相。这把 TypeGraph 的工程黑洞降维成一个可丢弃的派生结构。具体机制见 [doc11 §2.3/§4](./11-用TS融合求解器与约束与picker-实现pipeline.md)。

### 4.3 约束从哪来（两层）

1. **显式约束**：JSX 里用场景化约束组件声明约束（组件 props 必须是字面量，如"v_out 落在 3.3V ± 3% 内"、"LDO 最大电流 ≥ 各负载之和"）。build 时主线程用 AST 从这些字面量 props 静态抽取，不进入 circuit-json 主 IR，只进 build 期派生的 constraint-IR（不落盘，doc 12 铁律 4）。注意命名须避让 tscircuit 已有的几何 `Constraint` 组件（doc 12 Q4）。
2. **隐式约束**：求解器内置的 EE 规则（退耦规则、I2C 上拉惯例、电流预算）——不依赖用户声明。

> 这是 atopile「`.ato` 内建约束」思想在 TSX 上的**轻量化投影**：不求全图符号推理，只在高频场景给 Agent 一个"算得对"的脚手架。具体机制见 [`11`](./11-用TS融合求解器与约束与picker-实现pipeline.md)。

---

## 5. 求解器与 picker（独门能力，定向实现）

> **注意分类（doc 12 B8）**：等长检查是 **checker**（verify），阻抗才算（compute）归 solver。下面只列求解器。

### 5.1 求解器矩阵

每个求解器是**纯函数**：吃约束（带范围的参数 + 网络/负载上下文），输出"参数范围"或"无解（矛盾）"。四类定向求解器——**分压**（输入 vin/v_out/i 的范围 → 输出 r_top/r_bottom 的范围）、**上拉**（总线类型/电压轨/分布电容 → 上拉电阻范围，I2C≈4.7k、按键≈10k）、**电流预算**（各负载电流和[来源：wrapper `currentConsumption` / 约束字面量，[doc13 §2.3 ⑥](./13-checker覆盖矩阵与ERC移植设计.md)——circuit-json **无耗流字段**] + 余量 → 稳压器最小额定、走线宽度）、**退耦**（IC 电源脚数/频率 → 每脚 100nF + 大容量 bulk）。外加一个跨求解器的**矛盾检测**：范围无交集时报无解。

每个求解器可单测、可独立演进；实现必须配单测（含边界/矛盾用例）并对照 SPICE 抽检（doc 12 B1）。具体公式见 [`11 §4.2`](./11-用TS融合求解器与约束与picker-实现pipeline.md)（机制层，不含代码）。

### 5.2 picker（约束 → 真实料号）

求解器输出范围后，picker 拿范围 + part query（件类型/封装/公差/耐压）对 LCSC/JLC 做**参数化筛选**——选出有货、便宜、满足全部约束的具体料号（料号/LCSC 号/封装/库存/价格）。选中的 picked 值**物化进 TSX 空洞**（[doc11 §4.5](./11-用TS融合求解器与约束与picker-实现pipeline.md)）；circuit-json 的供应商字段由 re-render 从物化后 TSX 读出，**永远纯派生、非第二真相**（[doc12 Q10](./12-盘问纪要与修订决议.md)）。

- **这是 atopile 独门（约束选型）的"够用版"**，区别于 tscircuit 的"纯按库存选型"。picker 地基低风险——atopile 有生产可用的 JLC 参数化搜索可照搬（doc 12 Q5，标 P2）。

---

## 6. 与用户的协作闭环（steering）

EDA 设计必然有"中途纠偏"。架构必须支持：

### 6.1 异步 turn + steering

- 用户发消息 → `POST /runs` → 后台异步任务跑 turn（TS，AbortController 做协作式 interrupt/cancel，[doc12 Q8](./12-盘问纪要与修订决议.md)，取代 atopile 的 `stop_requested`）。
- 运行中可：**steer**（追加指导，如"把 LDO 换成 TLV75901"）、**interrupt**（打断）、**cancel**（`AbortController.abort()`）。
- steering 落地：`checklist_add_items(source="steering")` + 新增待处理消息 → Agent 续跑。

### 6.2 build 完成回灌（关键时序设计）

Agent 触发的构建是秒级异步操作（跑在 Worker 线程）。Agent 不能傻等，也不能"忘掉"。**解法（doc12 Q8 统一事件总线）**：

```
Agent → build_run（异步，Worker 线程）→ 继续干别的
                          │
构建完成 → runner.on('build_completed')（跨 Worker→主线程桥，doc12 Q8）
                          │
              → 作为 steering 注入正在跑的 turn（主线程）
                          │
Agent 收到："我触发的构建完成了，结果是 X 个 DRC 错误"→ 据此迭代
```

> 这让 Agent 与它触发的异步构建形成**闭环感知**，而非 fire-and-forget。**事件总线统一规则（doc12 Q8）**：进程内事件（atopile `INTERNAL_EVENT_*` 风格）**只用于主线程内** Agent↔工具↔Mediator；凡涉及引擎的**跨线程事件一律走 `runner.on(...)` 这一条桥**——不搞两套总线打架。

### 6.3 人机共改同一 PCB（layout 双真相）—— P2+，MVP out of scope

> ⚠️ **本节功能（人在 GUI PCB 编辑器拖元件、与 Agent 改连接共存）延后到 P2+**，MVP 不做。见 [`docs/12 §4 B4`](./12-盘问纪要与修订决议.md)：MVP 选"纯 TSX 单编辑面"（选项 ii），Agent 靠 autorouter + 关键件 `pcbX/pcbY` + `render_pcb_png` 多模态反馈布局；GUI 共改编辑器是 P2+ 工程。

**事实修正**：tscircuit **没有 atopile 的 LayoutSync**（那是 atopile↔KiCad 机制）。tscircuit 的等价物是原生 **`manual-edits.json`**（`ManualEditsFile`/`ManualEditConflictWarning`——已内置冲突告警）。所以 P2+ 实现时**不是"造 LayoutSync"，而是复用 tscircuit manual-edits 合并 + 冲突告警**。

atopile 的"代码是连接的真相，PCB 是位置的真相"哲学（P2+ 落地时抄）：
- **路径 A（改连接）**：Agent 写 TSX → build → 合并进 manual-edits，**保留用户手摆的布局**。
- **路径 B（改位置）**：用户（或 Agent 的 layout 工具）在 PCB 编辑器里拖元件 → 写 manual-edits。
- 两者靠 tscircuit 的 manual-edits 合并 + `ManualEditConflictWarning` 对账：A 不覆盖 B 摆好的位置。

> P2+ 落地此功能时，Q3 铁律"TSX 唯一编辑面"才细化为"TSX + manual-edits 两对等编辑面（连接 vs 位置，正交域）"。**MVP 阶段 Q3 不改，manual-edits 不作为编辑目标。**

---

## 7. 事件总线（可观测性的命脉）

全程事件化，三层消费（前端实时显示、Mediator 翻译进度、Agent 观察"卡没卡"）：

| 事件源 | 事件 | 消费者 |
| --- | --- | --- |
| L2 引擎 | `render_phase:start/end`、`autorouting:progress`、`asyncEffect:*`、`render_complete`、`eval_error` | 前端进度条、Mediator |
| L3 工具 | `tool_start`/`tool_end`（含 +N/-N diff） | 前端 tool trace、Mediator activity summary |
| L4 Agent | `checklist_changed`、`message_status_changed`、`design_questions`、`compacting`、`done`/`stopped`/`error` | 前端 checklist/消息面板 |
| 构建 | `build_started`/`build_progress`/`build_completed` | 前端构建卡片、build 回灌 |

> **tscircuit 的"全过程事件化"是相对 atopile 的优势**，本架构直接接 tscircuit 引擎的事件流。

---

## 8. 容错与安全（生产护栏，不可省）

| 风险 | 机制 |
| --- | --- |
| Agent 死循环烧钱 | `max_tool_loop` 上限 + `CircuitBreaker`（连续失败熔断） |
| 上下文超长 | 检测 context length exceeded → function_call_outputs 梯度缩 `(5000,2500,1200,600,300)` → 仍超则 compact |
| 工具失败雪崩 | 单工具失败不拖垮 turn；读错误→调整→重试 |
| 文件越界 | `resolve_project_root`——工具只能操作项目根内文件（沙箱） |
| 误删代码 | 安全编辑（`LINE:HASH` 锚点）；禁全文件重写 |
| 静默吞错 | server 崩溃即退出（不返回 500 静默吞）；改后必验证 |
| 发布/下单误触发 | 默认不 `push`、不下单（atopile/tscircuit 共识）；需用户显式确认 |
| PCB 数据丢失 | `manual-edits.json` 合并 + `ManualEditConflictWarning` 对账备份（**非 LayoutSync**，tscircuit 无此机制，doc12 B4）；`--frozen` CI 模式 |

---

## 9. 模块清单（对应实现位置）

| 模块 | 语言 | 职责 | 参考 |
| --- | --- | --- | --- |
| `agent/runner.ts` | TS | AgentRunner 主循环（ReAct + AbortController） | atopile `runner.py`（移植） |
| `agent/provider.ts` | TS | LLM provider 接口 + Anthropic/OpenAI 实现 | atopile `provider.py` |
| `agent/tools.ts` | TS | ToolRegistry + 双路分发 | atopile `tools.py` |
| `agent/checklist.ts` | TS | Checklist 状态机 + 状态迁移 | atopile `checklist.py` |
| `agent/message_log.ts` | TS | 消息追踪 + nudge | atopile `message_log.py` |
| `agent/mediator.ts` | TS | suggest_tools / tool_memory / activity summary | atopile `mediator*.py` |
| `agent/circuit_breaker.ts` | TS | 熔断 | atopile `circuit_breaker.py` |
| `agent/solver/` | TS | 定向求解器矩阵（纯函数） | atopile solver 思想（简化） |
| `agent/picker.ts` | TS | 约束→参数化选型（LCSC/JLC） | atopile picker |
| `checker/erc.ts` | TS | ERC（移植 atopile 规则 + 自建归因层） | doc13 |
| `engine/` | TS | tscircuit 薄适配器（fsMap→circuit-json + 事件 + png + export） | tscircuit `CircuitRunner` |
| `frontend/` | TS/React | 聊天 UI + 多视图 + PCB 预览 | atopile `ui-server` + tscircuit runframe |
| `model/sqlite.ts` | TS | 持久化 schema（better-sqlite3/bun:sqlite，WAL） | atopile `sqlite.py` |

---

## 10. 这套架构"为什么对"（四条结构性优势）

1. **复用最大化**：电路引擎（tscircuit）、Agent harness 骨架（atopile）、前端范式（两者）、求解器思想（atopile）——全是站在巨人肩上，自造的只有"定向求解器 + ERC 移植 + 集成胶水 + 领域工具"。
2. **崩溃域软边界**：Agent/引擎/构建/检索职责分离，引擎在 Worker 线程 + 薄适配器隔离（[doc12 铁律2](./12-盘问纪要与修订决议.md)），原生崩高频时可热换成 child_process。
3. **可判定完成 + 可纠偏**：checklist + 消息追踪 + steering，让 Agent 既能端到端跑、又能随时纠偏、还能可靠判断"做完了"。
4. **TSX 语料红利 + 求解器护栏**：上层吃 atopile 最成熟的 Agent 设计，底座吃 tscircuit 最快上手 + 对 LLM 最友好的执行，求解器补 atopile 独门的"算得对"。

---

下一站：[05-工具系统与反馈环](./05-工具系统与反馈环.md)——Agent 的"手"长什么样。
