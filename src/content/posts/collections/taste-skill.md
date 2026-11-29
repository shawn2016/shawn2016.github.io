---
title: 让 Agent 建站：把「挑好看的」换成「过门禁」
published: 2026-11-29
draft: false
description: 12 万星的 taste-skill 不教模型审美。它把「选哪套配色」交给带历史去重的发牌脚本，把「算不算做完」交给 Stop 钩子上的浏览器检查。拆开 9 条硬规则、8 种门禁状态与 100 多项检查，附本机实跑记录、从零跑通的步骤和同类方案判据对比
tags: [开源, 工具, AI, agent, 设计, 方法论]
category: 收藏
sourceLink: https://github.com/Leonxlnx/taste-skill
---

# 让 Agent 建站：把「挑好看的」换成「过门禁」

把一段 brief 丢给 coding agent 做企业站，回来的东西大多长一个样：紫色渐变打底，三张等宽卡片，标题写着「开启全新体验」，页脚摆一个假地址和假电话。

你补一句「要专业、克制、有设计感」，它换一批形容词，页面还是那样。改到第三轮，你已经说不清哪一处是非改不可、哪一处只是它顺手换的口味。

卡住的不是模型的设计知识。它同时当选手和裁判：自己挑配色、自己排版面、自己宣布「已完成」。「专业」是形容词，形容词不产生约束力，你没法指着 diff 说哪条违规。

这篇想把判断往前挪一步：**挑这类能力包，第一问不是它装了多少设计知识，是它把「选哪个」和「算完成」放在谁手里**。

成立条件要说在前面：从零起一个要直接交给客户的站，手里只有一段 brief，没有设计稿，也没有人愿意逐屏 review。反过来，已有设计系统的改动、只要一个组件、或者手上就有 Figma 稿，这条判断不成立。

[taste-skill](https://github.com/Leonxlnx/taste-skill) 把这两项权力收得最干净。仓库名下的 skill 叫 `design-taste-frontend`，2026 年 2 月 19 日建库，11 月 29 日查询 122,779 star、8,283 fork、33 个 open issue，MIT，主语言 JavaScript，体积约 103 MB。最新版本 v2.5.1（11 月 7 日），最近一次 push 在 11 月 26 日；24 位贡献者里 Leonxlnx 一人 280 次提交。它不装依赖、不用 API key，门槛是 Node 22+ 加本机的 Chrome、Edge 或 Chromium。

## 一、把「选」从模型手里拿走

提升成品审美的办法，不是让模型更懂审美，是取消它的选择权。

SKILL.md 第 4 节那句命令叫 `Deal, never choose by taste`。`start.mjs deal` 按行业发三套配色和三组字体，`assets/layout/deal.mjs` 从 11 种 hero 布局里发一种，`moments.mjs pick` 发一到两个页面「时刻」。词库我数过：`palettes.json` 64 套、`type.json` 39 组配对、`heroes.json` 里 `heroes: 11`。

本机实跑了一次。把 `start.mjs`、`library/` 和 `assets/effects/fx.js` 按 kit 原本的目录关系摆好，跑 `node start.mjs deal --page place --trade cafe`：第一套是 `offwhite-bottle-yellow`，底 `#f7f7f7`、墨 `#0d2a1c`、黄 `#f6e016`，后面标着 `made for cafe`；第二、三套是 `moss-sand` 和 `rose-grey-green`。字体从 Bricolage Grotesque / Figtree 打头。

输出里明写「take the first, the next only when the first clashes with the client's own logo or photographs」，还要求把「为什么这套配色适合咖啡馆」写成 plan 第 2 行的一句话，并且 `never a fact the brief does not give`。拿走选择权之后，连解释都被框成了不许编事实的格式。

同一份 history 再跑一次，头三张牌全换了（`linen-harbour`、`chalk-tomato`、`offwhite-bottle-yellow`），字体从 bricolage / source-serif / figtree 变成 outfit / literata / rethink，`history.json` 的 `dealt` 里累积了 6 个 id。同一次发牌还在项目里建出 `.taste-skill/build.json`：拿走选择权的那一步，顺手把门禁装上了。

代价跟着来。随机加历史去重换来「每页不同」，也换来不可复现，同一份 brief 隔天再跑不是同一个站。要复现就得把 `.taste-skill/` 一起提交；客户已经给了品牌色，改用 `start.mjs brand` 把颜色写死。

## 二、把形容词写成阈值

九条 house rules 是九条能判定的约束，不是九句口号。

图片下面不许有 caption 或说明，授权信息只进一条 footer 行；每个视觉在 1440、1024、768、390 都要真的画出来；桌面一屏一个 section，例外只有 `photo-chapters` 的三到四屏；左右内容边缘必须对齐；链接卡片 hover 抬 2px，照片在框内放大 1.02–1.03，卡片循环 2.5–4 秒，禁用 tilt、轮播和定时 tab；照片要真实、图标要真实全彩；shader 和滚动场景只给 software、tech、gaming；地址只写街道和区，不写门牌号、邮编、坐标，电话不能是真实格式，联系邮箱落 `.example`；整页禁紫和淡紫。

`consistency.mjs` 是约 1 MB 的单文件（1,015,117 字节），changelog 自述 100 多项浏览器检查，跑 1440、1024、820、768、390 五档，320 再走一遍溢出与点击区。阈值都是数：点击目标 44px，旁边 8px 内有别的靶子时低于 32px 直接 FAIL；section 留白 35% 是 WARN、50% 是 FAIL；WebGL 上下文最多 4 个；tech 页每屏正文 60–80 词；place 页全页 12–20 张照片。

`copy-lint.mjs` 不开浏览器，约 30 毫秒一页，数的是「模型腔」里可数的痕迹：残留的 `[NEED]` 和 markdown、老一套 slop 词、放之四海皆准的 stock phrase、两段式标题、virtue words、虚构的数字条。

这个也实跑了。写一个 18 词的假页面，标题 `Welcome to our seamless experience.`，正文放 `unlock your potential`、`cutting-edge`、`Elevate your journey`。`node copy-lint.mjs demo.html --kind place` 回 `1 FAIL, 0 WARN`，逐条列出 elevate、unlock、seamless、cutting-edge，连 `<meta name="description">` 里的 seamless 也单独算一条，修法写的是「用它代替的那个事实替换：步数、数字、材料、地点」。

它不判断文案好不好，只判断像不像模型写的。可证伪的口味长这样。

## 三、不让模型自己宣布完成

`gate.mjs` 挂在 Claude Code 的 Stop hook 上，Codex 和 Antigravity 走各自的 hook 文件。每次结束回合它都跑一遍：1440 与 390 的 checker、layout check、copy-lint、320 溢出、kit 文件是否被改过、页面代码有没有在找 headless 浏览器。它只放行本地页面。

源码里能数出 8 种 `GATE:` 状态：`PASS`、`FAIL`、`OPEN`、`SETUP`、`ERROR`、`OFF`，另有用户说「就这样发」时的 `DONE` 和轮次之间不算一轮的 `QUICK`。SKILL.md 与 changelog 对外只写 6 种。`--rounds` 默认 3、上限 10；三轮用满还有 FAIL 就 `GATE: OPEN`，要求把未关的 FAIL 和豁免写进报告后收工，不许再修。

误报只能写进 `.taste-skill/waivers.json`，一条 finding 一条、写明理由，最多 5 条；改 kit 文件或者骗过 checker 换来的豁免不算。报告格式也被收口：第一行必须是 `GATE:` 那一行，后面是每条豁免及理由、每个未关的 FAIL、行业判定、发了什么牌、文案声卡、没能检查的部分、每个 `data-assumed` 的假设事实、每张替身照片与客户要补的素材。

三个测试脚本把这套纪律反扣到作者自己身上。`tests/frontmatter.mjs` 严格解析每个 SKILL.md 的 YAML，注释里写着「一个没引号的 `word: word` 就够让 skill 被静默丢掉」；`tests/kit-clean.mjs` 要求 kit 自带的 11 个 hero 样例、starter 和 moment 样例先过自己的 checker；`tests/text-encoding.mjs` 守 UTF-8，起因是有 PR 把 `library/type.json` 存成 Latin-1，JSON 照样能解析，别的检查全抓不到。

串起来才是那条判断：**选择权交给发牌器，完成权交给外部程序，模型只负责在两者之间把页面写出来**。把 taste-skill 换成任何别的工具，只要它同样把「谁来选」和「谁说了算」从模型手里搬走，这篇文章照样成立。

## 四、从零跑通：安装到交付

按使用顺序走一遍，每步都能照做。

1. **备环境。** Node 22 以上（本机 v24.22.1），装好 Chrome、Edge 或 Chromium，非标准位置设 `CHROME_PATH`。ffmpeg 可选，用来出 WebP 照片和 hero 的手机裁图。不需要 API key。
2. **装。** `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`。Claude Code 插件路径是 `/plugin marketplace add Leonxlnx/taste-skill` 加 `/plugin install taste-skill@taste-skill`；Codex 用 `codex plugin marketplace add` 加 `codex plugin add`；从 clone 用 `./install.sh --all-agents` 做软链，`git pull` 即升级。装完重启会话。有个实测边界：把 `start.mjs` 单独摘到 `/tmp` 跑，报 `Cannot find module '../assets/effects/fx.js'`，这些脚本引用 kit 内别的文件，必须整包安装，不能只拷一个脚本。
3. **判行业，先武装门禁。** 六选一：`software / gaming / tech / product / service / place`，写在 plan 第一行，同时声明到 `<html data-type>`、`<meta name="page-type">` 和 `<meta name="site-kind">`。空目录从 `assets/starter.html` 起；现有 React、Vue、Svelte、Astro、Tailwind 项目把 kit 放 `public/assets`；Next.js 做静态导出，检查时用 `--root out`。`node scripts/gate.mjs --start index.html --kind place --category "咖啡馆" --primary "订位"`，或直接跑发牌，它也会 arm 门禁。
4. **文案先于页面。** 按 `copy-voice.md` 写事实表、声卡和每屏的词数预算；h1 点名品类与买家，首屏给一个硬事实，按钮写成「动词 + 宾语」。不许发明事实，例外只有自造品牌名（先搜过、记进 `names.json`）和 place 页的营业时间、价格（标 `data-assumed`）。
5. **发牌，别挑。** 依次跑 `assets/layout/deal.mjs --type <page type>`、`start.mjs deal --page place --trade cafe --history .taste-skill/history.json`、`moments.mjs pick --page place --count 1`。取第一套，写进 plan 第 2 行和 `<body>` 顶部注释；只有撞客户 logo 或照片才换下一套，紫色一律重发。客户给了自己的色就走 `start.mjs brand`。
6. **搭页面、挂素材。** 只复制 `hero-<id>.html` 里那段 hero section；UI 片段从 `assets/ui/*/fragment.html` 粘来后把名字、数字、logo 全改成客户的；最后跑 `icons.mjs scan index.html --out assets/icons --colour`，把页面提到的每个图标落成文件；照片由 `photos.mjs` 发，来源与授权写进一条可展开的 footer 行；`shoot.mjs` 出分享图。
7. **逐个检查。** 一次只开一个 headless Chrome、每个脚本自带 profile 并按 PID 关掉；页面文件由脚本自己走 127.0.0.1 的 http，不用 `file://`。顺序是 `copy-lint.mjs index.html --kind place` → `consistency.mjs index.html --widths 1440,1024,820,768,390 --rhythm-widths 1440,820,768,390 --page place` → `assets/layout/check.mjs --url index.html --sizes 1440x900,1024x768,820x1180,768x1024,390x844` → `shoot.mjs` 拍五个宽度 → `perf.mjs`。修订轮用 `consistency.mjs --quick --widths 1440,390`。
8. **过门禁。** `node scripts/gate.mjs index.html`，修到 `GATE: PASS`，或三轮用满拿到 `GATE: OPEN` 并如实报告。Claude Code 里 Stop hook 会自动再跑一次。用户说停，用 `gate.mjs --done "原话"` 关单，把未关的 FAIL 写进报告。

进阶三件事：`TASTE_SKILL_RECENT=<file>` 让多个项目共享最近用过的照片与配色，避免两家咖啡馆撞图；构建产物用 `--root dist` 检查；`photos.mjs search` 从 Wikimedia Commons 找 CC0、CC BY、CC BY-SA 或公有领域的同类替身照，排除 NC/ND、绘画、地图、logo 和渲染图，每张替身照都要在报告里点名是替身。

## 五、同类方案怎么选

对比不按功能打分，按前面那条判据来：**品味落在哪、谁决定长相、谁宣布完成、能不能证伪**。

| 方案 | 品味落在哪 | 谁决定长相 | 谁宣布完成 | 能否证伪 | 前提与代价 |
|---|---|---|---|---|---|
| 长提示词 / role prompt | 模型上下文 | 模型 | 模型 | 否 | 零成本，每次漂移 |
| 组件库 / UI Kit（shadcn/ui、Tailwind UI） | 零件与 token | 人挑组件，模型拼 | 人（编译加眼睛） | 部分 | 保证一致性，不管整页节奏 |
| 设计规范型 skills（jakubkrehel/skills） | 规则文档与阈值 | 人（手动触发） | 人（review） | 是（证据加行号） | 依赖已有设计系统，方案仍由模型自选 |
| 设计稿驱动（Figma 转码、v0 / Stitch 类） | 人给的设计稿 | 人 | 人对稿 | 是 | 得先有一份稿 |
| taste-skill | 发牌脚本、浏览器检查、门禁 | 脚本（历史去重） | 外部程序（Stop hook） | 是（五宽度加 FAIL 列表） | 约 103 MB、Node 22 加 Chrome、口味被固化 |

按成立条件对号入座：

- 已有设计系统、要能进 review 的改动：规范型 skills，别上整页发牌。
- 有 Figma 稿或品牌手册：设计稿驱动；`start.mjs brand` 只解决配色，其余硬规则仍会跟品牌打架。
- 手里只有一段 brief、要一个能直接给客户的完整站：taste-skill 这条路线最省人。
- 只改一个按钮、一个表单：组件库，整页门禁是负担。
- 要在 CI 里复现、bisect：谨慎。发牌带历史去重，结果随机器和时间变，得把 `.taste-skill/` 纳入版本管理。
- 真实地址、法定披露、指定品牌色必须原样出现：先改规则再谈自动化，house rule 9 会直接挡。

## 六、边界和代价

12 万星是热度，不是验收。changelog 里那句「44-site test of 2.5.0」是作者自述，没有第三方复现；2.5.0 是一次 complete rebuild，2.1.x 的 `draw.mjs`、`assets.mjs`、`lint.mjs`、`inspect.mjs`、`scenes.mjs` 整条流水线被换掉，两天后 2.5.1 又补了一轮。装了就得跟着升级，方向会大改。

维护节奏也集中：24 位贡献者里多数只有 1 次提交。资源门槛真实：约 103 MB 仓库、`consistency.mjs` 单文件约 1 MB、每个脚本各开一个 headless Chrome、整轮十分钟上限；Stop hook 目前覆盖 Claude Code、Codex、Antigravity。

口味被写成硬规则：禁紫、禁图注、地址禁门牌号、place 页零 WebGL、一屏一 section。这些是作者的判据，不是行业普适标准。品牌指定紫色、本地商家必须写完整门牌、页面要放地图坐标时，会跟规则直接冲突。

门禁也不是绝对拦截。三轮用满 `GATE: OPEN` 会放行仍带 FAIL 的页；豁免最多 5 条；「不得修改 kit 文件」意味着 kit 自带的问题只能等上游。README 里有 TasteCode 桌面版导流和六个赞助位，末尾专门声明「没有官方 token、币或加密项目」，看到同名代币别当官方。

这次核验停在源码、README、CHANGELOG 和本机两个脚本的实跑：发牌与 `copy-lint.mjs` 跑通，完整的五宽度浏览器检查和 Stop hook 没在本机走完一轮 build。上面的步骤按 SKILL.md 第 4 节和脚本自带的 help 整理，实际耗时取决于页面与浏览器。

## 本次采集学到的判断

把审美搬进流水线，关键不是给模型补设计知识，是取消它的两项权力：「选哪个方案」交给带历史去重的发牌脚本，「算不算完成」交给它自己无法宣布通过的外部门禁。写成形容词的品味不产生约束力，写成阈值和 FAIL 列表的才产生。代价是口味固化成硬规则，换品牌得先换规则集。
