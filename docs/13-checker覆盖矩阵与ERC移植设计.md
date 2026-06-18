# 13 · checker 覆盖矩阵 + ERC 移植设计

> 本文是 [`doc12 §4 B5/Q5`](./12-盘问纪要与修订决议.md) 的兑现：**把"checker = 天花板"从口号变成一张可证伪的矩阵**，并把 atopile ERC 规则（源码核实于 `atopile/src/faebryk/libs/app/erc.py`）落到 TS/circuit-json 的具体移植设计。
>
> 核心论点不变（doc01§6/doc08§6）：**真正的天花板是 checker 覆盖率 + 生态库广度，与作者语言无关。** 本文让"覆盖率"可审计。

---

## 1. checker 覆盖矩阵（一等文档）

> 每格 = (失败类别 × 哪个 checker 抓 × 在 circuit-json/TSX 上怎么实现 × 现状 × 抓不到时谁兜底)。**绿色=已有，黄色=需移植/部分，红色=无人。**

| # | 失败类别 | 具体错误 | checker | 实现（circuit-json/TSX） | 现状 | 抓不到谁兜底 |
|---|---|---|---|---|---|---|
| 1 | 制造 DRC | 间距不足 | tscircuit `Clearance` | `pcb_*` 几何间距 | 🟢 已有 | — |
| 2 | 制造 DRC | 封装碰撞 | tscircuit `Overlap` | `pcb_footprint` 相交 | 🟢 已有 | — |
| 3 | 连通性 | 悬空脚/必需脚未连 | tscircuit `NetlistChecks`/`floating` | `source_port` 无 `source_trace` | 🟢 已有(轻) | LLM |
| 4 | 布线完成 | 网未布通 | tscircuit `unrouted` | autorouter 输出 | 🟡 概率收敛(Q6) | 人工收尾 |
| 5 | 高速/等长 | 走线长度/差分等长 | `check_trace_length` | `pcb_trace` 长度 | 🟡 checker(非 solver,B8) | LLM |
| 6 | 高速/阻抗 | 阻抗不匹配 | 阻抗 solver(D4) | 叠层+线宽 | 🟡 solver 待写 | LLM+web_search |
| 7 | **ERC-元件短路** | R/C/Fuse 两脚同 net | **NEW TS checker** | 2-pin passive 两 port 同 `source_net` | 🟡 **类型无关,易写** | — |
| 8 | **ERC-电源源冲突** | 多个 power_out 同 net（driver conflict）| **NEW TS checker** | 同 net 上 >1 `power_out` pin | 🟡 **需 pin 类型** | LLM |
| 9 | **ERC-类型不兼容** | 电源网接非电源信号 | **NEW TS checker** | power_net 含非 power_in/out pin | 🟡 **需 pin 类型** | LLM |
| 10 | **ERC-电源网无压** | power net 无电压 | **NEW TS checker** | net 归因为 power 但无 voltage | 🟡 **需电压归因** | LLM |
| 11 | 退耦完整性 | 电源脚缺退耦 | solver `solve_decoupling`+check | 每 power pin 查近旁 cap | 🟡 solver 规则 | LLM |
| 12 | 尺寸取值 | 分压/上拉/电流预算 | 定向 solver D4 | constraint-IR 求解(B/Q4) | 🟢 求解器(P2) | LLM 手算 |
| 13 | 选型合法性 | picked 件不满足约束 | picker + `check_constraints` | 范围交集/矛盾检测 | 🟢 picker(P2) | — |
| 14 | 产物完整 | BOM/Gerber/PnP 齐全 | `report_bom`/`manufacturing_*` | 导出器 | 🟢 tscircuit | — |
| 15 | 走线宽度/载流 | 走线太细载不动电流（发热/熔断） | solver `solve_current_budget`(算宽) + DRC checker(验载流) | 走线宽度 vs 电流 | 🟡 solver P2 / DRC checker 待补 | LLM+web_search |

**矩阵结论**：
- **🟢 已有**（#1,2,3,12,13,14）：tscircuit 底座 + D4 求解器/picker 覆盖。**#13 `check_constraints` 还兼任 writeback 后的物化值漂移检测**（picked 值不再满足声明约束即 build 失败，[doc12 Q10](./12-盘问纪要与修订决议.md)）。
- **🟡 需移植/部分**（#4,5,6,11,15）：高速/退耦/布线/载流——部分靠 tscircuit，部分靠 solver，冷门靠 LLM。**#15 走线载流 = solver 算宽 + DRC checker 验载流，非 ERC（atopile 无此检查，doc12 Q12）**。
- **🟡 ERC 四条（#7,8,9,10）= 本文档主体**：这是 Q5 戳出的洞，全部要补。其中 **#7 类型无关（最易）**，#8/9/10 需类型归因层。

> **"Agent 多能干"= 这张矩阵的绿色+黄色覆盖率。** 评测基准（doc03§9.1/doc07 P3）的"通过条件"只能测这张矩阵里有的 checker——所以 **ERC 不补，ERC 类任务就进不了基准**。这是补 ERC 的双重理由（抬高天花板 + 让基准可测电气象限）。

---

## 2. ERC 移植设计（atopile → TS/circuit-json）

### 2.1 atopile ERC 真实规则（源码核实 `erc.py`）

atopile ERC 是 **trait-based 分阶段检查**（`implements_design_check` + CheckStage），4 条实质检查：

| atopile 检查 | 函数 | 机制 |
|---|---|---|
| 类型不兼容 | `find_interface_connection_errors` | 遍历 TypeGraph 的 `EdgeInterfaceConnection`，查接口类型兼容（类型集 ElectricPower/ElectricLogic/ElectricSignal；兼容对仅 {ElectricLogic,ElectricSignal}）|
| 元件/电源短路 | `_check_shorted_interfaces_and_components` | R/C/Fuse/ElectricPower 的两端(e1,e2)落在同一 bus(net) → 短路 |
| 电源源短路 | `_check_shorted_electric_power_sources` | 同一 ElectricPower bus 上 >1 个 `is_source` → 冲突 |
| 电源网无压 | `_check_additional_heuristics`/`ERCFaultElectricPowerUndefinedVoltage` | ElectricPower 节点 voltage 未解 |

### 2.2 移植映射（关键：2 个类型无关 + 2 个需类型层）

| atopile 检查 | 需电气类型? | TS/circuit-json 实现 |
|---|---|---|
| 元件短路 | ❌ **否** | **纯网表**：取所有 2 端 passive（`source_capacitor`/`source_resistor`/`source Fuse`），查其两个 `source_port` 是否同一 `source_net`。**零类型依赖，最易实现** |
| 类型不兼容 | ✅ 是 | pin 电气类型（`power_in`/`power_out`/`passive`/`bidirectional`/`input`/`output`）；一个 net 同时含 power 与非 power pin → 报错 |
| 电源源短路 | ✅ 是 | 同 net 上 `power_out` pin 数 >1 → driver conflict（"两个 LDO 输出并同一 3V3"）|
| 电源网无压 | ✅ 是 | net 含 power pin 但无 voltage 属性 → 报错 |

> **2 条类型无关的检查（元件短路 + 可顺手做的连通性增强）应最先实现**——零依赖、立刻抬高矩阵覆盖率。**类型相关的 3 条（#8/9/10）依赖下一节的类型归因层。**

### 2.3 类型归因层（移植的真正工程量）—— 经源码核验重设计

**问题**：circuit-json 是无类型扁平网表（net 靠名字、pin 无电气类型、无电压概念）。atopile 从 TypeGraph 直接拿类型，tscircuit 没有。

**源码核验结论（2026-06-17，实查 tscircuit 仓库，给到 file:line）**——这推翻了本节旧版"pin 类型来自 parts_install"的乐观假设：

1. **`source_port` 根本没有电气类型字段**。它用一堆 boolean 能力标志（`provides_power`/`requires_power`/`provides_voltage`/`requires_voltage`/`can_use_open_drain`…，定义于 `circuit-json` `SourcePinAttributes`）代替 KiCad 的单值 `electrical_type` 枚举。两者不是一一对应。
2. **KiCad 的 `PinElectricalType` 在解析层（`kicadts`）真实存在**，但**两个转换器（`kicad-to-circuit-json`、`kicad-component-converter`）在产出 circuit-json 时把它丢弃了**——根本不写进任何字段。这是个**可补的缺口**，但现状是空的。
3. **EasyEDA/parts-engine 在本仓库未安装**，无法证实会注入；按同类证据倾向"否"。
4. **手写 `<chip pinLabels={{...}}>` 几乎肯定无类型**（`@tscircuit/checks` 的 `checkAllPinsInComponentAreUnderspecified` 等于官方承认默认全 underspecified；pin 属性只来自用户显式 prop）。
5. **只有 net 名推断，没有 pin 名推断**：`GROUND_NET_REGEX`/`POWER_NET_REGEX`（core）→ `source_net.is_power`/`is_ground` 是现成可复用的；pin 端无任何启发式。

**重设计后的分级归因策略**（优先级递减，逐级 fallback；①已从"自动"降级为"需自建/需补缺口"）：
- **① net 类型（现成）** ← net 名正则（`GROUND_NET_REGEX`/`POWER_NET_REGEX`）→ `source_net.is_power`/`is_ground`。**唯一无需新建、直接可用的信号。**
- **② pin 类型（需自建）** ← 两条腿：(a) **pin 名启发式**（`VCC/VDD/VIN/VOUT`→power、`GND/VSS`→ground、`SDA/SCL/MOSI...`→逻辑，**新写**）；(b) **用户显式 prop**（`providesPower`/`requiresPower` 等 boolean，**手写件唯一可靠来源**）。
- **③（可选、需改上游）KiCad 类型映射** ← 在 `kicad-to-circuit-json`/`kicad-component-converter` 里把 `power_in`→`requires_power`、`power_out`→`provides_power` 等做映射写进 source_port。**这是把"丢弃的 KiCad 类型捡回来"的缺口修复**，能显著提升真实器件的 ERC 信号——但是改上游、需评估。作为 P2 可选项。
- **④ net 电压** ← 电源源件电压参数（LDO vout）/ net 名启发式（"3V3"→3.3V）。
- **⑤（OPTIONAL）作者标注** ← 约束通道（Q2 铁律：OPTIONAL）：推断 miss 时显式标注某 net 是 power、电压多少。
- **⑥ 负载耗流（Q13，2026-06-18 推广）** ← tscircuit **无耗流字段**（仅有 `currentRating` 额定能力 + `CurrentSource.current`），故耗流同 type/voltage 走显式声明：wrapper 显式 prop `currentConsumption`（首选，与 ②(b) 同源）→ 约束组件字面量（path D）/ 工具参数 → net 名启发式（弱，几近 miss）→ OPTIONAL 标注 → LLM 兜底。`solve_current_budget` 读它汇总；#15 走线载流 checker 用它验已实现走线宽。**作者化默认第三次兑现价值**（语料→ERC 类型→耗流）。

**与既有设计协同**：
- ②(b) + ⑤ 依赖 D7 作者化默认"IC 必须包成 wrapper package"——wrapper 由人/LLM 显式标 `providesPower`/`requiresPower`，是手写件 ERC 类型的**唯一可靠源**。**作者化默认第二次证明价值**（第一次是语料，这次是 ERC 类型源）。
- ⑤ 是 Q2"约束通道 OPTIONAL"的合法用途——**net-type 标注是糖，不是必需**；推断了就不写。
- 类型缺失的件 → ERC 降级为"尽力而为"（不报类型错，但元件短路/连通性照查）+ LLM 兜底。**健全性 < atopile（atopile 类型是语言层强制），这是 tscircuit 底座的结构性短板，doc13/08 必须诚实标注。**

### 2.4 实现机制（无代码）

ERC checker 是一组**纯函数**：吃 circuit-json，输出结构化 violations（`*_error` 风格，与 tscircuit 错误一等公民对齐，UI 可高亮、Agent 可据此改）。内部流程：先把 port 按 net 分组 → 跑类型无关的短路检查（2-pin passive 两 port 同 net）→ 跑归因层得到 pin/net 类型与电压 → 跑带类型的三个检查（同 net 多个 power_out 冲突、power↔non-power net 不兼容、power net 无电压）。每个 checker 纯函数、可单测、含矛盾/边界用例（接 Q5 回归网）。作为 Agent 工具 `run_erc` 暴露 + build pipeline 自动跑（同 `check_netlist`）。

---

## 3. 实现优先级（接 doc07 P2，经核验修订）

1. **P2-a（先做，零依赖）**：元件短路（#7）+ 连通性增强——立刻拿 2 格覆盖率。
2. **P2-b（自建归因层）**：net 名正则（现成）+ pin 名启发式（新写）+ 读用户 `providesPower`/`requiresPower` prop。**不依赖 parts_install 自动类型（已证不存在）。**
3. **P2-c（带类型的 ERC）**：#8/9/10 三个 checker——信号强度看 P2-b 归因质量。
4. **P2-d（可选、改上游缺口）**：在 `kicad-to-circuit-json`/`kicad-component-converter` 补 `power_in`→`requires_power` 等映射，把丢弃的 KiCad 类型捡回来——显著提升真实器件 ERC。需评估改上游成本。
5. **P2-e（OPTIONAL 标注）**：约束通道糖（标 net 是 power/电压），Q2 铁律。
6. **P3**：ERC 任务进评测基准（补 ERC 后才可测）；类型相关项的通过率单独统计（与类型无关项分开，反映归因层健全性）。

---

## 4. 与 atopile 能力对照（ERC 子项）

| 能力 | atopile | 本 TS 方案 |
|---|---|---|
| 元件短路 | ✅ | ✅ 纯网表（更简单）|
| 类型不兼容 | ✅ TypeGraph 原生 | ✅ pin 类型归因（健全性<atopile，手写件降级）|
| 电源源冲突 | ✅ | ✅ power_out 计数 |
| 电源网无压 | ✅ | ✅ 电压归因 |
| 类型健全性 | ✅ 语言保证 | ⚠️ 尽力而为（真实件全、手写件降级 + LLM 兜底）|

> **一句话（经源码核验修订）**：ERC 移植用 atopile 的规则集 + 自建归因层（net 名正则现成 + pin 名启发式新写 + 用户 prop + 可选 KiCad 类型映射缺口修复 + OPTIONAL 标注 + LLM 兜底）。**类型无关项（#7）几乎白送；类型相关项（#8/9/10）的信号强度取决于"是否补 KiCad→circuit-json 类型映射缺口"与"wrapper 是否显式标 pin 能力"。** 健全性不及 atopile（语言层强制类型）——这是 tscircuit 底座的结构性短板，诚实降级表述，不夸覆盖率。

---

*兑现 doc12 §4 B5/Q5。矩阵是活文档，每加一个 checker 更新一行；评测基准通过条件引用本矩阵。*
