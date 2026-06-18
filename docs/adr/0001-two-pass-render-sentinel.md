# 0001 · Pipeline 时序：两遍渲染 + 强制 sentinel

**Status**: accepted（2026-06-18）

build pipeline 采用**两遍渲染**：`AUTHOR → EXTRACT → RENDER#1（主线程 AST 先向每个空洞注入数值 sentinel）→ SOLVE → PICK → WRITEBACK（覆盖 sentinel）→ RENDER#2（真实值）→ VERIFY → EXPORT`。

## 为什么

核验 `@tscircuit/props` 证实 `resistance` 等 value 字段是 **schema 必填**（`ResistorProps.resistance: number|string` 无 `?`，Zod schema 无 `ZodOptional`、无 `.default()`）——无值 `<Resistor/>` 在 render 阶段就抛错，根本到不了 SOLVE。doc11 旧图"RENDER 产出带空洞的 circuit-json"不可行。

同时部分 value-solver（`solve_current_budget` 汇总**推断负载**、电压归因）需要 circuit-json 上下文，构成"**RENDER 要值 ↔ SOLVE 要上下文**"的循环依赖。两遍渲染 + 强制 sentinel 同时解开两端：第一遍用 sentinel 占位求上下文，第二遍用真实值求产物。

## 考虑过并否决的方案

**单遍 pre-fill**（SOLVE/PICK/WRITEBACK 全在 RENDER 之前、无 sentinel）。更简单、只 render 一次，但逼迫所有 value-solver 上下文无关——放弃 current_budget 的推断负载与电压归因，掏空 solver 的差异化价值（doc04 §5.1 明确把 current_budget 列为 context-dependent）。

## 后果

- 每次带空洞的 build 付出**双 render 成本**（tscircuit `renderUntilSettled` 增量性可缓解）。
- sentinel 必为 **render-safe 数值**——schema 要求数值，字符串如 `"TBD"` 会 fail `string→number` 的 ZodEffects transform。需要一个有界的数值约定设计（实现期定）。
- 空洞在 Worker 线程视角下永远是 sentinel，永远不会是 `undefined`。

详见 [`doc12 §2.9 Q9`](../12-盘问纪要与修订决议.md)、[`doc11 §3`](../11-用TS融合求解器与约束与picker-实现pipeline.md)。
