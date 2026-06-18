# EDA Agent 设计（tscircuit × atopile）

> 回答一个问题:**如果重做一个「很有意思的」EDA Agent,应该怎么设计?用什么技术栈?**
>
> 本仓库是对 `tscircuit`(电路 = 可被渲染的程序)与 `atopile`(电路 = 可被求解的约束规格)两个开源 EDA 项目的第三层分析,提炼、对比、给出有立场的结论——而不是复述它们。详见 [`docs/README.md`](./docs/README.md)。

一句话结论:把 **atopile 的 Agent 运行时(harness)当蓝本**,把 **tscircuit 的 TSX 作者层 + 浏览器沙箱 + 多模态反馈当执行底座**,用「类型化语义图 IR + 定向约束求解器」把两者焊在一起。

---

## 仓库结构

| 路径 | 是什么 |
| --- | --- |
| [`docs/`](./docs) | **核心资产**——14 篇编号设计文档 + README + CONTEXT(术语权威) + adr/ |
| [`atopile/`](./atopile) | git submodule · atopile 参考源码(声明式 `.ato` + TypeGraph + 求解器路线) |
| [`tscircuit/`](./tscircuit) | git submodule · tscircuit 参考源码(构造式 TSX + circuit-json 路线) |
| [`.claude/skills/`](./.claude/skills) | 项目 Claude Code 技能配置(mattpocock/skills) |
| [`skills-lock.json`](./skills-lock.json) | 技能版本锁文件(类似 package-lock.json,纳入版本控制) |

> `atopile/` 与 `tscircuit/` 是**可核验源码**:docs 中关于两个项目内部机制的事实性断言,均可回到这里读源码核验,而非只信文档。

---

## 快速开始(初始化)

首次 clone 后,需额外拉取两个 submodule(合计约 **1 GB**;atopile 走 gitcode 镜像,tscircuit 走 github):

```bash
# 方式一:clone 时一并拉取
git clone --recurse-submodules <repo-url>

# 方式二:已 clone 的仓库补拉
git submodule update --init --recursive
```

验证参考源码已就位:

```bash
git submodule status
# 预期:atopile  固定在 619eda7f (v0.2.0-1854)
#       tscircuit 固定在 301209271 (v0.0.1777-210)
```

> 这两个 submodule 固定在文档分析时引用的具体 commit。更新到上游最新:`git submodule update --remote`——但**更新后设计文档中的版本出处可能失配**,请谨慎。

---

## 文档导航

权威关系:**CONTEXT = 术语权威**;**doc12 = 设计权威**;**doc12 与 01–11 冲突时以 12 为准**。

- [`docs/README.md`](./docs/README.md) — 文档总导航 + 30 秒速览 + 核心推荐矩阵(**先读这个**)
- [`docs/CONTEXT.md`](./docs/CONTEXT.md) — 设计语境术语词表(唯一术语权威)
- [`docs/12-盘问纪要与修订决议.md`](./docs/12-盘问纪要与修订决议.md) — 8 刀结构盘问 + 9 条审计补遗 + **5 条不可逆铁律**(最终设计权威)

建议阅读顺序:**01 → 02 → 03 → 04**(立场与蓝图),再按需 05/06(落地)、07/08(执行与风控)。核心技术问题看 09;定语言/技术栈看 10;看求解器+约束+picker 的 TS 实现看 11。

---

*分析撰写于 2026-06-16,经 2026-06-17 盘问修订(doc12)+ checker 矩阵补遗(doc13)。*
