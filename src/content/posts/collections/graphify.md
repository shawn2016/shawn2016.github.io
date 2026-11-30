---
title: 让 Agent 读懂一个仓库：把「找相似」换成「走关系」
published: 2026-11-30
draft: false
description: 15.5 万 star 的 graphify 不做向量库，用 tree-sitter 把代码、文档、SQL、PDF 抽成一张带置信标签的知识图谱。从接手陌生项目、改共享组件、查跨文件 bug 等真实场景出发，写清什么时候该查图、什么时候 grep 更快，附从零跑通的实操和同类方案判据对比
tags: [开源, 工具, AI, agent, 知识图谱, 方法论]
category: 收藏
sourceLink: https://github.com/Graphify-Labs/graphify
---

# 让 Agent 读懂一个仓库：把「找相似」换成「走关系」

接手一个没碰过的仓库，第一句话往往是「改这个组件会影响谁」。

把整仓丢给 coding agent，它会挑几个看起来相关的文件读一遍，给出一段听起来合理的回答。你追问第二句，它又读一遍；换个会话，从零开始。文件越多，重复读的次数越多，token 花在「重新认识同一个项目」上。

向量检索把这件事做得快一点，方向上没变：它返回的是「和你的问题相似的片段」。[graphify](https://github.com/Graphify-Labs/graphify) 换了另一个答案——不问哪段文字像，先问这个仓库里哪些东西连在一起。

## 判断：上下文补的是记忆，不是速度

给 agent 补代码上下文，第一问不是「检索得多准」，是「关系有没有被显式存下来、能不能跨会话再用」。

相似度是隐式的，每次提问都要重新算；结构是显式的，抽一次就落盘，第二次提问直接遍历。判断这类工具看三件事：

- **关系从哪来。** 确定性 AST 抽取能说清每条边是哪行源码给的；模型猜出来的边要打折，还得能标出来。
- **上下文落在哪。** 塞进会话窗口，关掉就没了；写成文件，下一次会话和同事都能接着用。
- **谁付成本、代码出不出本机。** 全程本地解析就不用 API key，也不用把源码送出去。

成立条件要说清：仓库大到读不完、要反复问、问题偏「连接、影响面、架构」。反过来的场景它并不划算。README 附带的 skill runbook 自己写着，没有图的时候，「X 定义在哪」「谁调用了 Y」这种普通规模的一次性定点查找，grep 加 Read 更快也更免费。docs/how-it-works.md 里的 token 表更直接：6 个文件的 httpx 语料压缩比约 1x，图在这时给的是结构清晰，不是省钱；52 个文件的混合语料才到 71.5x。

## 它实际交出什么

graphify 是 Graphify-Labs 的 Python 项目，Apache-2.0，2026 年 4 月 3 日建库。到 11 月 30 日是 155027 star、14922 fork、447 位贡献者、1770 个 open issue，默认分支叫 v8，最新版 v0.9.123 在 11 月 28 日发布，一个版本里合了 30 个社区 PR。近一个月从 0.9.100 发到 0.9.123，几乎一天一版。

三遍抽取写在 docs/how-it-works.md 里：

1. **代码结构。** tree-sitter 本地解析，约 40 种语言（33 种 grammar 加 8 种内置 parser），零 LLM、零 API 调用。SQL 单独处理表、视图、外键和 JOIN 关系。
2. **音视频。** faster-whisper 本地转录，转录提示词拿已抽出的 god nodes 播种。
3. **文档、论文、图片。** 交给 LLM 子代理并行读，输出节点、边、群组关系再合并成一张图。这一遍才烧 token。

纯代码语料会整遍跳过第 3 步。社区检测用 Leiden 算法按边密度分组，不额外做 embedding——语义相似边本身就在图里，图结构就是相似度信号。

产物只有三个文件，都在 `graphify-out/`：`graph.html`（浏览器里点节点、过滤、搜索）、`GRAPH_REPORT.md`（枢纽节点、子系统、意外连接）、`graph.json`（NetworkX node-link 格式，之后查询不用再读源码）。

`graph.json` 里每条边带 `relation`、`confidence`、`source_file`。置信度是三档标签：EXTRACTED 直接来自源码，固定 1.0；INFERRED 由解析推导，走 0.95 / 0.85 / 0.75 / 0.65 / 0.55 五档离散 rubric；AMBIGUOUS 存疑，进报告等人看。`graphify path` 给整条路径的置信度取最弱一跳。这套标注是它敢说「可审计」的底气，也是它和向量检索最实在的差别：相似度给不出「为什么这条边存在」。

## 从零跑通

按使用顺序，每步都能照做：

1. **装 CLI。** 需要 Python 3.11.5–3.14 加 uv。PyPI 包名是 `graphifyy`，两个 y，命令仍是 `graphify`；README 特意提醒别的 `graphify*` 包都不是官方的。
   `uv tool install graphifyy`，或 `pipx install graphifyy`。装完找不到命令就跑 `uv tool update-shell`。
2. **装进你的助手。** `graphify install` 默认认 Claude Code；别的要点名：`graphify cursor install`、`graphify install --platform codex`（Codex 里用 `$graphify` 唤起）、`graphify install --platform gemini`。20 多个平台的清单在 README 的「Pick your platform」。想让 skill 跟仓库走而不是装进用户目录，加 `--project`，会写到 `.claude/skills/graphify/SKILL.md` 并给出 git add 提示。
3. **建图。** 在助手里敲 `/graphify .`。也可以直接给路径、给 GitHub URL（它自己 clone）、给多个路径合成一张跨仓库图。只要代码、完全离线用 `--code-only` 或 `GRAPHIFY_BACKEND=none`；不要 HTML 用 `--no-viz`。
4. **看第一眼。** 打开 `graphify-out/graph.html`，颜色是 Leiden 分出的子系统；读 `GRAPH_REPORT.md` 里的 god nodes，先知道哪些概念是枢纽。
5. **日常查询。** `graphify query "what connects auth to the database?"`（默认 BFS，追一条链加 `--dfs`）、`graphify path "UserService" "DatabasePool"`、`graphify explain "RateLimiter"`。名字撞车时它不猜，列出候选并给退出码 3；查不到是 4。
6. **让它成为默认。** 再跑一次 `graphify claude install`，写入的 hook 会在助手读源码或 grep 之前把它推向查图。Claude Code 上 `--strict` 更硬：近 30 分钟没查过图，Read 和定向 Grep 会被拒绝一次，逼它先定位再动手。改完文件用 `/graphify . --update` 只重抽变动的（SHA256 缓存），或 `graphify watch` 自动重建、`graphify hook install` 挂在 commit 和切分支上。

进阶两条：给任何 MCP 客户端用，装 `graphifyy[mcp]` 后起 `graphify-mcp`，agent 拿到 `query_graph`、`affected`、`shortest_path`、`god_nodes` 等工具；团队共享就把 `graph.json` 提交，或用 `graphify merge-graphs a.json b.json` 合图。

## 亲手跑一遍能看到什么

本机是 Python 3.13.12 加 uv，`uv tool install graphifyy` 装到 0.9.123，和线上最新版对得上。造三个 Python 文件：`DatabasePool`、`UserService`（带一句 `# NOTE: pool is shared across all services`）、一个 `main()` 串起它们。

`GRAPHIFY_BACKEND=none graphify extract . --code-only` 两秒跑完，报 `3 code, 0 docs, 0 papers, 0 images`，写出 10 个节点、19 条边、2 个社区。再跑一次 `cluster-only` 才补齐 `GRAPH_REPORT.md` 和 `graph.html`——只跑 extract 是拿不到这两个文件的，README 的「三个文件」默认助手里那条完整链路才给全。

`graph.json` 里一条边长这样，和 how-it-works.md 写的字段一致：

```json
{"source": "main_main", "target": "pkg_db_databasepool", "relation": "calls",
 "confidence": "EXTRACTED", "confidence_score": 1.0,
 "source_file": "main.py", "source_location": "L5"}
```

`graphify explain "UserService"` 返回 6 条连接，其中 `DatabasePool [uses] [INFERRED 0.95] pkg/service.py:L5` 是推导的，其余是 EXTRACTED；`graphify path` 结尾明写 `Path confidence: EXTRACTED (weakest hop 1: imports)`，取最弱一跳不是文档里的说法，是打印出来的。那句 `# NOTE:` 也真的成了一个节点，标签就是注释原文，`file_type` 是 `rationale`。

代价也当场兑现：`cluster-only` 打印 `LLM backends disabled by GRAPHIFY_BACKEND=none; keeping Community N placeholders.`。零成本跑法下子系统只叫 Community 1、Community 2，想要「认证」「存储」这种能读的名字，得配一个后端，语义那一遍的钱省不掉。

## 七个场景，什么时候该查图

按「从接手到交付」排，每个都给命令和判据。

**1 · 接手陌生项目。** `/graphify .` 建完图先读 `GRAPH_REPORT.md` 的 god nodes 和子系统，不用按目录猜从哪读起。README 拿 FastAPI 举例，`graphify explain "APIRouter"` 返回 `Source: routing.py L2210`、`Community: 2`、`Degree: 47`，47 条连接逐条带标签。目录树告诉你文件在哪，图告诉你重心在哪。

**2 · 改共享组件前算影响面。** MCP 的 `affected` 或 `graphify path`，反向遍历「改了它会坏什么」，对应 README「When to reach for」表里的「Trace its callers and dependencies」。向量检索在这一步最弱：它按相似度排，不按依赖方向排，而你要的恰好是方向。

**3 · 排查跨文件 bug。** `graphify path "FastAPI" "ModelField"` 输出 3 跳，置信度取最弱一跳；`graphify query ... --dfs` 追一条具体链路。对应「Show the path between this endpoint and storage」。中间隔了几层、哪一层是推断出来的，一眼能看出来。

**4 · 找回当初为什么这么写。** `# NOTE:` / `# WHY:` 注释和 ADR、RFC 引用会变成 `rationale` 类型的节点连回代码，对应「Find the relevant design decisions and notes」。这一条向量检索基本做不到：设计理由和它解释的代码通常不在同一个文件里，相似度也不高。

**5 · 非代码材料进同一张图。** 文档、PDF、图片、视频转录、SQL schema、配置都在同一张图上，`/graphify add <arxiv-url>` 抓论文、`/graphify add <youtube-url>` 转录视频。可以问「这篇论文里的概念对应代码里哪个模块」。代价是这一遍要 LLM，几分钟加几万 token；纯代码才是零成本。

**6 · 换会话、换人、换 agent 不重来。** `graph.json` 落盘可提交，hook 让助手默认查图，MCP 让没装 skill 的 agent 也能查。这是「上下文落在哪」那一问的直接兑现：第一次抽取付过钱，之后每次提问读的是那张图，不是重新读一遍源码。

**7 · PR 评审排优先级。** `graphify prs --triage` 让模型排评审队列，`prs --conflicts` 找动到同一子系统的 PR（合并顺序风险），`prs 42` 看单个 PR 的图影响。always-on、跨仓库、Sentry 和 Jira 连接器在托管的 Graphify 服务里，开源 CLI 不含，选型时要分清边界。

七个场景有一条共同的线：问题问的是「两个东西怎么连」或「改一个会动到哪些」，不是「这个词在哪一行」。前者要遍历，后者 grep 就够。

## 同类方案怎么选

不按功能打分，按前面三问加两个现实维度：关系从哪来、上下文落在哪、代码出不出本机、成本、谁适合。

| 方案 | 关系从哪来 | 上下文落在哪 | 代码出本机 | 成本 | 适合 |
|---|---|---|---|---|---|
| grep / ripgrep + Read | 不存关系，每次现找 | 会话窗口，关掉即没 | 否 | 零，但反复读 | 小仓库、一次性定点查找 |
| 向量 RAG（`@codebase`、Copilot 索引） | 相似度，隐式 | 索引在服务端或本地库 | 看部署 | embedding 加召回 | 找相似片段、语义模糊的问题 |
| Aider repo map / ctags / LSP | 符号定义与引用，确定性 | 多半不落盘 | 否 | 低 | 定位符号、补全、跳转 |
| 手写 `CLAUDE.md` / `AGENTS.md` | 人写，会过期 | 文件，跨会话 | 否 | 人维护 | 团队约定、少量高层规则 |
| mem0 / supermemory 记忆层 | LLM 抽事实 | 记忆库 | 通常出 | ingest 费用 | 对话记忆、跨会话事实 |
| GraphRAG（LLM 建图） | LLM 抽实体关系 | 图加社区摘要 | 通常出 | 建图贵 | 非结构化文本语料 |
| graphify 本地 CLI | tree-sitter AST 确定性，带置信标签 | `graph.json` 落盘可提交 | 代码否，文档看后端 | 代码 0 LLM credit | 大仓库、反复问、要影响面 |

benchmark 是它自己跑的 harness，BENCHMARKS.md 更新到 2026-07-05，同模型同预算，双评审盲验（一致率 90.6%，Cohen's kappa 0.81）。LOCOMO recall@10 拿到 0.497，mem0 是 0.048、BM25 是 0.362；但 QA accuracy 45.3%，低于 supermemory 的 49.7%。它赢在召回和成本（ingest 约 $1.40 对 $15.67），不是答题准确率。ERPNext 跨工具的关键事实覆盖 82.0%，grep/read 基线 70.8%。这组数字要一对一对看，别只抄 0.497。

按成立条件套自己：

- 只问「X 在哪定义」、仓库不大：grep 加 Read，别装任何东西。
- 想找「跟这段类似的代码」：向量 RAG 更对路，图不擅长模糊相似。
- 要跳转、补全、符号定位：LSP 或 ctags，别用图。
- 团队要沉淀几条约定：手写 `AGENTS.md`，成本最低、人能读能改。
- 要跨对话记事实、语料是聊天不是代码：mem0 / supermemory。
- 语料是论文、合同这类非结构化文本，且接受 LLM 建图费用：GraphRAG。
- 仓库大到读不完、要反复问连接与影响面、又不想把源码送出去：这一格才是 graphify。

风险摆在表旁边：

- 项目才 8 个月，停在 0.9.x，默认分支 v8，1770 个 open issue，几乎一天一版。AST cache schema 频繁 bump（0.9.120 从 55 到 56，0.9.123 到 59），升级后首次构建会重抽受影响的语言。
- `query` 是字面匹配，没有词干、同义词、跨语言。`references/query.md` 明写中文提问或换个词会 0 命中，得先从节点标签导出词表、按词表扩词再查，还要求把扩词结果打给用户看。
- 语义那一遍要 API key 和 token，纯代码才真正零成本。PDF、图片、视频不配后端就抽不了，混合语料别照抄「零 LLM」这句话。
- 不装 `leiden` extra 时聚类静默退回 networkx Louvain，之后补装会 reshuffle 所有社区、要整批重命名；`export html` 超过 5000 节点只给聚合视图。
- 歧义扩展名（`.inc` / `.h` / `.m`）解析成错语言时不会报错，只出几个零星节点，「图看着有内容但真符号没了」，要在 `.graphifyrc` 里声明 `language.inc=php` 这类映射。
- 托管版和开源版边界要分清：always-on、跨仓库、形式化验证、Sentry 和 Jira 连接器在付费侧。

## 本次采集学到的判断

给 agent 补上下文，先分两种问题：找相似，和走关系。相似度每次重算、给不出出处；关系抽一次就落盘，能反向遍历、能标注是读到的还是推的。判断这类工具看关系从哪来、上下文落在哪、代码出不出本机，而不是看检索分数。

反过来也成立：一个宣称「让 AI 读懂仓库」的工具，如果每次会话都要重新读一遍文件，它补的是速度，不是记忆。
