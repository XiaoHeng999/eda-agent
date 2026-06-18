# 10 · 技术选型决策：全栈 TS，还是 Python + TS？

> 本文是**决策级**文档，回答你直接抛出的问题：既然你熟悉 TS，整个项目该**统一用 TS**，还是 **Python + TS** 双语言？并覆盖：选什么 / 为什么 / 好处 / 优势与风险 / 创新点 + 合理性评估。
>
> **重要**：本文会**修正** [`03-技术栈选型与论证`](./03-技术栈选型与论证.md) 里"Agent 运行时用 Python"的建议。03 的建议是基于"通用团队、想直接抄 atopile 的 Python harness"做的；**引入新约束"你熟悉 TS"后，结论翻转——全栈 TS 更优。** 下面讲清楚为什么翻转、翻转的 decisive factor 是什么。

---

## 0. 结论先行

> **全栈 TypeScript（all-in TS）。** 不要 Python + TS 双语言。

**三句话理由**：

1. **电路引擎本来就是 TS**（tscircuit `@tscircuit/eval` + `@tscircuit/core`）。Agent 若也是 TS，就能**进程内直接调用** `CircuitRunner`——**彻底干掉 Python+TS 方案里那套子进程/HTTP 桥**（spawn、JSON 序列化、端口管理、崩溃轮询、双运行时、双类型系统）。这是简化幅度最大的一笔。
2. **你熟悉 TS** → 把 atopile 的 Agent 模式（checklist / 消息追踪 / 安全编辑 / 熔断）从 Python 翻译成 TS 的成本，对你接近于零。atopile 的 Python harness 是**参考实现**，不是**依赖**——那些是算法模式，TS 同样写得出来。
3. **TS 的 Agent 生态已经成熟**：Anthropic TS SDK / OpenAI TS SDK / Vercel AI SDK，prompt caching、tool use、streaming 全是一等公民。加上前端也是 React/TS，**circuit-json 的 zod schema 前后端引擎三端共享**——这是双语言方案拿不到的端到端类型 DX。

**唯一例外**（Python 的"逃生舱"）：如果将来求解器从"定向纯函数"长成"完整符号求解（Z3/SMT、OR-Tools）"，Python 生态更强——那时**只**给求解器开一个 Python 子进程，**主体仍是 TS**。但这是远期可选，不是现在要做的决定（见 §7）。

---

## 1. 核心抉择：TS-only vs Python + TS

### 1.1 两种方案对照

| 维度 | 全栈 TS（推荐） | Python + TS（doc 03 旧建议） |
| --- | --- | --- |
| Agent↔引擎调用 | **进程内直接调 `CircuitRunner`**，事件总线直连 | 子进程/HTTP，JSON over stdio，要管端口/崩溃 |
| 类型共享 | **circuit-json zod schema 前后端引擎三端共享** | Python 后端要重新维护一套类型（Pydantic），易漂移 |
| 运行时数量 | **1 个**（Node/Bun） | 2 个（Node + Python），双部署/双监控 |
| 招人/心智 | 单语言 | 双语言 |
| 抄 atopile harness | 翻译成 TS（你熟悉，成本~0） | 直接抄 Python |
| 数据/ML 生态 | 够用（HTTP/SQLite/PDF/LLM SDK 都有） | 更丰富（但你这个项目用不上 pandas/numpy） |
| 端到端 DX | **极好**（同语言同类型） | 一般（跨语言边界要序列化） |
| **你熟悉 TS** | ✅ 直接上手 | ❌ 要写你不熟的 Python |

### 1.2 为什么 doc 03 推荐过 Python，现在翻转？

doc 03 §2 的论据是："atopile 的 Agent harness 是唯一成熟的开源蓝本，且是 Python，直接抄能省摸索。" 这个论据**在一个前提下成立**：**团队不熟 TS、想零翻译复用 atopile 代码**。

**但你现在给了新约束："我算是比较了解 TS 的语法"**——这个前提消失了：

- atopile 的 harness（`AgentRunner`/`Checklist`/`MessageLog`/`CircuitBreaker`/`Mediator`）**不是 Python 库依赖，是算法模式**。checklist 状态机、消息追踪 nudge、熔断计数器、双路工具分发——这些是语言无关的设计，TS 实现一样干净（见 §3.2 代码）。
- 翻译成本对你 ~0。而你换来的收益是"**干掉整个跨语言桥**"——这收益对项目复杂度是数量级的。

所以：**doc 03 的 Python 建议在"通用团队"假设下没错；在"TS 专家 + TS 引擎"假设下，全栈 TS 才是最优解。** 本文据此修正。

### 1.3 翻转的 decisive factor：进程内调用干掉 IPC 桥

这是最硬的技术理由。对比两版"跑一次构建"的机制：

- **Python + TS 版（doc 03）——要一整座桥**：Python Agent 通过子进程或 HTTP 调一个 TS 引擎服务——要 spawn 子进程、把项目文件 JSON 序列化喂进去、解析 stdout/HTTP 返回的 circuit-json、管端口、轮询子进程是否崩溃、类型在 Pydantic 侧重新维护一套。
- **全栈 TS 版——直接进程内调，零桥**：Agent 和引擎在**同一个进程**（引擎跑在 Worker 线程），Agent 直接调引擎的高层 API、直接拿 circuit-json 对象、直接订阅事件总线（autorouting 进度、render 阶段）推前端。

**没有子进程、没有 JSON 序列化、没有端口、没有"引擎崩了吗"的轮询。** 这是 tscircuit eval **天生设计的用法**（它的 `CircuitRunner` 高层 API 就是给你这么调的）。

> 跨语言桥不是"小麻烦"，它是**一整类工程债**：序列化边界、双类型系统、双运行时部署、崩溃域协调、调试要跨进程。对一个 Agent 长任务（几十轮工具调用、秒级构建、事件流），这债会持续累积。**全栈 TS 从根上消灭它。**
>
> **崩溃域的诚实代价（doc 12 Q1）**：引擎从"独立进程"降为"Worker 线程"，崩溃域从进程级降为**线程级**。原生崩/OOM 仍是单进程风险。**缓解**：把 `CircuitRunner` 那层包成一个**薄适配器**——它既是崩溃域软边界，又是契约测试夹具；若将来原生崩高频出现，**只把这个适配器换成 child_process，上层零改动**。这是预留的逃生位，不是现在要付的债。明确**否定第三选项**（全栈 TS + child_process）——两头不靠。

---

## 2. 完整技术栈（all-in TS）

| 层 | 选什么 | 为什么 / 好处 |
| --- | --- | --- |
| **运行时** | **Bun**（首选，与 tscircuit 对齐）/ Node 22+（稳） | 见 §3.1。Bun 原生 TS、内置 SQLite、快；tscircuit 就跑在 Bun 上 |
| **Agent 主循环** | TS（自研 `AgentRunner`，移植 atopile 模式） | 模式语言无关；你熟 TS；见 §3.2 |
| **LLM SDK** | **Anthropic TS SDK** `@anthropic-ai/sdk`（首选）/ Vercel AI SDK（多 provider） | prompt caching、tool use、streaming 一等公民；见 §3.3 |
| **电路引擎** | **`@tscircuit/eval` + `@tscircuit/core`**（进程内） | 不重造 60 阶段流水线；进程内调零桥；见 §3.4 |
| **IR** | **circuit-json**（zod 定义，三端共享） | 好序列化/diff/LLM 读；zod schema 前后端引擎共享类型 |
| **约束求解** | **定向 TS 纯函数**（分压/上拉/电流预算/退耦） | atopile 独门思想的轻量版；纯函数易测；见 §3.5 |
| **元件选型** | **picker**（TS，约束→LCSC/JLC 参数化筛选） | 保留"约束选型"，非纯库存 |
| **持久化** | **SQLite**：`better-sqlite3`（Node）/ `bun:sqlite`（Bun）/ `node:sqlite`（Node22+内置） | WAL 模式；抄 atopile schema |
| **Web 框架** | **Hono**（首选，现代/快/WS 友好）/ Fastify（稳） | 低风险选择，见 §3.6 |
| **前端** | **React + Vite + Zustand + WebSocket-first** | 两边都是这套，业界验证 |
| **可视化** | 复用 tscircuit `circuit-to-svg` / runframe / viewers | 不自研渲染 |
| **多模态** | `tsci build --pcb-png` → Agent 看图 | tscircuit 杀手锏 |
| **类型契约** | zod schema 单一信源，`zod-to-ts` / 直接共享 | 禁手写重复接口 |

### 好处总览（全栈 TS 的结构性收益）

1. **零跨语言桥**——进程内调引擎，事件直连，无序列化边界。
2. **端到端类型共享**——circuit-json zod schema 前端/后端/引擎一份，改一处全编译检查。
3. **单运行时/单部署/单监控**——运维、CI、容器都简化一半。
4. **你直接上手**——无 Python 学习/调试成本。
5. **生态对齐**——tscircuit 跑 Bun、React 生态、Anthropic TS SDK，全在一个语言里丝滑。
6. **Agent 能深挖引擎**——同进程意味着 Agent 工具能直接读 circuit-json 对象、订阅任意阶段事件、甚至做增量渲染，而不被 IPC 吞吐限制。

> **"全栈 TS" 的诚实边界（经源码核验，doc12 Q1 未变但需显式说明）**：全栈 TS 指**应用代码语言是 TS**，不等于"零原生依赖"。tscircuit 的 PCB PNG 渲染链是进程内的（`circuit-to-svg` → `resvg`，3D 用 `poppygl`），但 `resvg`/`poppygl`/`krt-wasm` 是 **Rust/WASM 原生 addon**，需按平台分发预编译二进制（`darwin-arm64`/`linux-x64`…），且在 Worker 线程内加载。这**不违反全栈 TS**（应用逻辑是 TS；原生 addon 是可接受的"黑盒依赖"，与 `better-sqlite3` 同类），但带来跨平台二进制分发 + Worker 内加载 native 的稳定性风险（见 §5）。

---

## 3. 逐层论证（关键选择的 why + 机制）

> 本节讲每层选什么、为什么、机制是什么——**不写代码**。具体实现是落地期产物。

### 3.1 运行时：Bun（首选）还是 Node？

| | Bun | Node 22+ |
| --- | --- | --- |
| 原生 TS | ✅ 开箱即跑 | 需 `tsx`/`tsup` |
| SQLite | ✅ 内置 `bun:sqlite`（WAL） | `node:sqlite` 内置（实验→稳定）/ `better-sqlite3` |
| 速度 | 显著快（启动、I/O） | 成熟稳 |
| 生态对齐 | **tscircuit 就跑 Bun**（CLI 是 Bun bundle） | 通用 |
| 风险 | 较新，偶有 Node 兼容边角 | 最稳 |

**推荐 Bun**：与 tscircuit 对齐（少踩兼容坑）、原生 TS+SQLite、DX 最好。**兜底 Node 22+**：若踩到 Bun 特定兼容问题，切 Node（`better-sqlite3` + `tsx`）。这是个**低风险、可随时切换**的选择——因为你的代码是 TS，两边都能跑，不被锁死。

### 3.2 Agent harness 用 TS 写（证明 atopile 模式可移植）

**What**：atopile 的核心模式（checklist 状态机、消息追踪 nudge、熔断计数器、双路工具分发、ReAct 主循环）全部是**语言无关的算法模式**，TS 实现一样干净。

**机制（高层，无代码）**：
- **主循环**：一个有界 while 循环——调 LLM → 无工具调用则收尾返回；有工具调用则双路分发（纯状态工具走进程内快速路径，副作用工具走 registry→领域层）→ 结果作为 function_call_output 回灌下一轮 → 进度事件推前端。checklist 全 done/blocked 且无 pending 消息才结束 turn。
- **checklist 状态机**：`not_started → doing → done | blocked`，是纯数据查询。
- **熔断**：按工具名计数连续失败，超阈值即熔断，是纯计数器。
- **prompt caching**：system prompt + 工具定义挂缓存标记，复用平台缓存。

**Why**：这些是确定性逻辑、语言无关，TS 实现没有"必须 Python"的东西。atopile Python 实现是**阅读参考**，不是**运行依赖**。翻译成本对你（熟悉 TS）~0。

**移植的一个小坑（doc 12 Q7/D7）**：atopile 靠自建 skill loader 把 `SKILL.md` 注入 system prompt；纯 Anthropic SDK 下要重做这个注入机制——**行为契约（身份/行动偏好/checklist 纪律）常驻 system 不截断**，**参考知识只放描述 + 按需读取工具**（Mediator 在需要时建议读）。单一信源不变。

### 3.3 LLM SDK：Anthropic TS SDK + prompt caching

- **首选 Anthropic TS SDK**：tool use + streaming + **prompt caching** 一等公民。Agent 的系统提示（身份 + skill + 工具 schema）大且稳定，**必须缓存**，否则长任务成本爆炸。你仓库里有 `claude-api` skill 可参考缓存实现。
- **备选 Vercel AI SDK**：provider 无关（Anthropic/OpenAI/本地 vLLM 一套接口），适合想随时切模型。
- **上下文管理**：TS 侧自管消息数组 + 梯度缩放 function outputs + 超长则摘要压缩。
- **长任务缓存盲点（doc 12 B7）**：checklist 续跑可能跨分钟，Anthropic 默认 cache 5min TTL 会过期重读 system（含行为契约块）。长任务用 1h cache tier，或保证单 turn <5min、跨 turn 续跑。

### 3.4 引擎集成：进程内高层 API（最大收益项）

见 §1.3 的机制描述。关键点：tscircuit eval 的 `CircuitRunner` 高层 API（执行 / 渲染到收敛 / 取 circuit-json / 订阅事件）就是为进程内调用设计的。Agent 工具层包一个**薄适配器**：喂项目文件 → 渲染到收敛 → 取 circuit-json + 错误 + PCB 位图（多模态）。

> 这个薄适配器就是"全栈 TS 决定性收益"的具象，也是 doc 12 的"三用红利"结构：**一处投入，三处回报**——既是崩溃域软边界（§1.3）、又是契约测试夹具（doc 12 Q6）、还是事件总线统一接点（doc 12 Q8）。**Agent 和引擎是同一个进程里的两个模块。**

### 3.5 约束求解：定向 TS 纯函数（+ 远期可选 Python 逃生舱）

- **现在**：5 个定向求解器写成 TS 纯函数（分压/上拉/电流预算/退耦/矛盾检测）。纯函数，`vitest` 单测，零依赖或仅 `@lume/kiwi`（Cassowary 约束求解的 TS 版，tscircuit 已在用）。
- **远期逃生舱**：若求解器要长成完整符号/SMT 求解（Z3、OR-Tools），那时**只**给求解器开一个 Python 子进程（`python-solver` 微服务），主体仍是 TS。**这是唯一一个 Python 可能登场的角落**，且是可选、远期、孤立的（见 §7）。

### 3.6 Web 框架：Hono（首选）还是 Fastify？

低风险选择。Agent 后端主要是 **REST + WebSocket + 异步 LLM 调用**：
- **Hono**：现代、轻、快、DX 好、WS 友好（`@hono/node-server` + ws），Node/Bun 都能跑。
- **Fastify**：成熟、插件多、稳，适合求稳的团队。
- **Express**：无聊稳定，但偏老。

推荐 **Hono**（现代 DX、与 Bun 契合），求稳选 Fastify。**这是低风险可逆决策，别纠结。**

### 3.7 类型契约：zod 单一信源（全栈 TS 的专属红利）

circuit-json 本身就是 zod 定义的。**前端、后端、引擎三端 import 同一份 zod schema**：
- 运行时校验 + 编译期类型，一份代码。
- 改 schema → 三端编译期全部报错，不会"前端少改一个字段"。
- WS/REST 载荷用 zod parse，**禁 stringly-typed**（atopile frontend skill 的硬约束）。

> 这是 Python+TS 方案**结构上拿不到**的——Python 那边只能用 Pydantic 重新维护一套，必然漂移。

---

## 4. 创新点清单 + 合理性评估

诚实列本设计的创新点，并逐个评估"是否合理 / 风险"。

### 创新点 1：TSX 构造 + 声明式约束通道的融合（核心创新）
- **是什么**：作者层用 TSX（吃语料红利），并行加一条声明式约束通道（`@constraint` 注释 / `<Constraint>` 组件 + 编译期抽取器 + 派生约束图 + 定向求解器），把 atopile 的"求解器抬上限"接进 TSX 底座。（详见 [09](./09-为什么ato能用求解器而TS不能-gap与融合.md)）
- **合理吗**：✅ **合理**。这是 atopile 自己评估文档点出的"两全"方向（TSX 作者层 → 编译 → 图 → 求解器），且约束求解在 EDA 有真实学术先例。
- **风险**：健全性(soundness)不及 atopile（TSX 图灵完备，抽不到不透明函数算的值）。**缓解**：矛盾检测 + DRC + 结果回写验证兜底；强制"要可解就显式声明约束"（这恰是 atopile 哲学）。

### 创新点 2：atopile 级 Agent harness 架在 tscircuit TSX 底座上
- **是什么**：把 atopile 最成熟的 Agent 行为契约（checklist 持久化 / 消息追踪 / 安全编辑 / 熔断 / mediator）整体移植到 TSX + tscircuit 引擎上。
- **合理吗**：✅ **合理且高杠杆**。harness 是引擎无关的算法模式，移植成本低（你熟 TS），收益是直接拿到"对抗 LLM 三大失败模式"的成熟方案。
- **风险**：移植工作量（checklist 续跑逻辑、nudge、双路分发），但都是确定性逻辑，可测。

### 创新点 3：求解器即工具 + LLM 当"抽取器"（path D）
- **是什么**：不静态抽取 TSX，让 LLM 读 TSX、理解意图、**显式**把约束喂给求解器工具。用 LLM 绕过 Rice 定理对静态分析的限制。
- **合理吗**：✅ **作为 MVP 合理**。把 atopile 里"编译器做约束抽取"降级成"LLM 做约束抽取"——不 sound，但实用、零静态分析成本。
- **风险**：LLM 抽取错意图 → 喂错约束。**缓解**：求解器矛盾检测（无解报错，捕获 LLM 错）+ DRC 兜底 + 结果回写验证。**永远不让求解器结果不经验证就下单。**

### 创新点 4：全栈 TS + 进程内引擎（本文新增的核心工程决策）
- **是什么**：Agent + 引擎 + 服务 + 前端全 TS，Agent 进程内直接调 `CircuitRunner`，消灭跨语言桥。
- **合理吗**：✅ **非常合理，且是最大简化**。tscircuit eval 本就是为此设计；你是 TS 专家；TS Agent 生态成熟。
- **风险**：把所有鸡蛋放 TS 篮子——若某天真需要 Python 的符号求解生态，要走逃生舱（§7）。但这是孤立的远期风险，不挡现在。

### 创新点 5：zod 类型三端共享
- **是什么**：circuit-json zod schema 前后端引擎一份，端到端类型安全。
- **合理吗**：✅ **合理**。全栈 TS 的专属红利，零额外成本，纯收益。

### 创新点 6：多模态反馈环（PCB 位图 + 结构化 DRC + 过程事件）
- **是什么**：Agent 不只读文本 DRC，还能"看" PCB 位图 + 订阅全过程事件。
- **合理吗**：✅ **合理**。tscircuit 杀手锏，对空间布局问题极有价值；atopile 没完全做到。

### 创新点合理性总评

| 创新点 | 合理性 | 主要风险 | 是否值得做 |
| --- | --- | --- | --- |
| 1 TSX+约束通道融合 | 高 | 健全性<atopile | ✅ 核心，分阶段 |
| 2 atopile harness 上 TSX 底座 | 高 | 移植工作量 | ✅ 高杠杆 |
| 3 LLM 当求解器抽取器 | 中高（MVP） | 不 sound | ✅ MVP，需兜底 |
| 4 全栈 TS+进程内引擎 | 很高 | 单语言篮子 | ✅ 最大简化 |
| 5 zod 三端共享 | 很高 | 无 | ✅ 纯收益 |
| 6 多模态反馈环 | 高 | 无 | ✅ tscircuit 已有 |

> **没有"为了创新而创新"的点**。每个创新都对应一个真实痛点（语料/上限/收敛/复杂度/类型/DX），且都有兜底。这是**合理的工程创新组合**，不是赌徒式押注。

---

## 5. 优势与风险总表

### 优势
1. **零跨语言桥**（进程内调引擎）——最大简化。
2. **端到端类型共享**（zod 三端）——纯 DX 收益。
3. **单运行时/单部署**——运维减半。
4. **你直接上手**——无 Python 成本。
5. **生态对齐**——tscircuit/React/Anthropic SDK 同语言丝滑。
6. **求解器抬上限**（创新点 1/3）——补 TSX"上限低"的短板。
7. **atopile 级行为契约**（创新点 2）——对抗 LLM 失败模式。
8. **多模态反馈**（创新点 6）——空间问题看图秒懂。

### 风险 + 缓解
| 风险 | 缓解 |
| --- | --- |
| 单语言篮子（求解器生态不如 Python） | 定向 TS 求解器够用 80%；远期可给求解器开 Python 逃生舱（§7） |
| Bun 兼容边角 | 代码是 TS，可随时切 Node 22+ + better-sqlite3 |
| atopile harness 移植工作量 | 分阶段（P0 跑循环 → P1 加 checklist/消息追踪）；都是确定性逻辑可测 |
| LLM 抽取约束不 sound | 矛盾检测 + DRC + 结果回写验证；永不未经验证下单 |
| tscircuit 上游不稳定 / autorouter 概率收敛 | 三层锁（doc12 Q6）+ 适配器契约测试；checklist 判据分级（doc12 B6）；接受复杂板手动干预 |
| 原生 addon（resvg/poppygl/krt-wasm）跨平台 + Worker 内加载 | PNG 渲染虽进程内但依赖 Rust/WASM 原生模块，需按平台分发预编译二进制、在 Worker 线程内加载。缓解：CI 覆盖目标平台二进制；P0 实跑一次验证 resvg 在 Bun Worker 线程稳定性；必要时把渲染挪到独立子进程（仍主体 TS） |
| ERC 缺失（tscircuit 底座洞） | 移植 atopile ERC 为一等 checker（doc13）；注意经核验须自建归因层、健全性 < atopile |
| TSX 图灵完备藏 bug | 作者化默认推"组装"走 + 求解器/checker 兜底 |
| LLM 成本失控 | prompt caching 必开 + max_tool_loop + 熔断 + 上下文自动缩 + SQLite 遥测 |

---

## 6. 给"我了解 TS"的人的落地次序（高层）

按这个次序搭起来（具体命令/包名是落地期细节，不在此列）：

1. **运行时**：Bun 起步，遇兼容问题切 Node 22+。代码写 TS，两边可跑。
2. **引擎**：把 tscircuit eval/core 引入，进程内通过薄适配器调高层 API。
3. **Agent 循环**：自研 AgentRunner（§3.2 机制），用 Anthropic TS SDK + prompt caching。
4. **Web**：Hono + WS。前端 React+Vite+Zustand。
5. **持久化**：SQLite（bun:sqlite / better-sqlite3），抄 atopile 的 5 张表（agent_events/messages/checklist/build_history/build_logs）。
6. **类型**：circuit-json zod schema 放共享包，三端共享。
7. **求解器 + picker**：先做 path D（求解器即工具）+ 4 个定向求解器（配单测）；picker 照搬 atopile JLC 参数化搜索（doc 12 Q5 标 P2）；ERC 移植（doc 13）。
8. **从最小闭环起步**（见 [07 P0](./07-实现路线图.md)）：一个电阻+线的 JSX → 进程内 build → circuit-json → PCB 位图。

---

## 7. 什么时候重新考虑 Python（逃生舱触发条件）

预先约定信号，避免 sunk cost，也避免过早引入复杂度：

| 信号 | 含义 | 应对 |
| --- | --- | --- |
| 定向求解器覆盖 < 60% 真实需求，且缺的是**符号/SMT**能力 | TS 求解生态不够 | 给求解器开**孤立 Python 子进程**（Z3/OR-Tools），主体仍 TS |
| 需要大量 ML/数据分析 agent 日志 | Python 数据栈优势 | 仅日志分析用 Python 离线脚本，不进主链路 |
| 团队扩张引入强 Python ML 工程师 | 人力变化 | 重新评估，但默认仍全栈 TS |

> **关键**：即使触发逃生舱，也是**"主体 TS + 一个孤立的 Python 求解器子进程"**，不是"回到 Python+TS 双语言主架构"。主架构始终是 TS。

---

## 8. 终极回答（直接回你）

> **Q：是否统一使用 TS 去编写代码？**
>
> **A：是。全栈 TypeScript。** Agent、引擎、服务、前端、求解器、持久化——全是 TS，单 Bun/Node 运行时，进程内调 tscircuit 引擎，zod 类型三端共享。
>
> **Q：还是 Python+TS？**
>
> **A：不要。** 你熟悉 TS + 引擎本来就是 TS → 全栈 TS 干掉整座跨语言桥，是数量级的简化。doc 03 推荐 Python 是"通用团队"假设下的建议，**你的"熟悉 TS"这个约束让结论翻转**。Python 唯一可能的角落是远期可选的"求解器逃生舱"（Z3/SMT），且是孤立子进程，不改变主架构。
>
> **一句话**：**你是 TS 专家，引擎是 TS，那就全栈 TS——把 atopile 的 Agent 大脑用 TS 重写，进程内驱动 tscircuit 的电路底座，用定向求解器补上限，用 zod 串起端到端类型。这是你这条路线上复杂度最低、DX 最高、最快能跑起来的选择。**

---

*衔接：本文修正 [`03-技术栈选型与论证`](./03-技术栈选型与论证.md) §1–2 的"Agent 运行时=Python"建议；求解器融合的深度论证见 [`09`](./09-为什么ato能用求解器而TS不能-gap与融合.md)；落地路线见 [`07`](./07-实现路线图.md)。*
