---
title: 复刻一个软件：把「像不像」换成「凭什么说像」
published: 2026-11-30
draft: false
description: 45814 star 的 Craft Anything 不靠模型猜「像不像」：311 个工具把每次观察写成带置信、出处与局限的证据，Check 阶段逐项比对生成结果；默认净室模式主动不读原作内部，新工具一律先划到 Deep。从复刻自有网站、老游戏换引擎、合规行为学习等场景出发，附实操六步、七方案判据对比与本机核验记录
tags: [开源, 工具, 逆向, 净室, agent, 方法论]
category: 收藏
sourceLink: https://github.com/storytold/craft-anything
---

# 复刻一个软件：把「像不像」换成「凭什么说像」

给 AI 一张截图，让它「照着做一个」，几分钟后拿到一版能跑的页面。打开一看，颜色接近，间距差一点，下拉菜单没做，窄屏塌了。你说「再像一点」，它又改一版，你还是说不出哪里不像，只能凭感觉说「差不多」。

难处不在生成，在判定。没有一份清单写明原作有哪些页面、三个屏宽下各长什么样、哪些控件展开后会出现什么，就没有依据说新版本「还差三项」。

另一头还有个更麻烦的问题：为了做得像，工具到底被允许看多少？把原作的代码、资源、页面源码全读一遍，产出再像也很难主张是独立写的。

## 判断：先问凭什么说像，再问允许看多少

多数「截图转代码」的路子把判定权留在人的眼睛里，模型说「完成」就算完成。`storytold/craft-anything` 把这两件事都从感觉里挪出来。

第一问是**凭什么说像**。`crates/evidence/src/lib.rs` 的开头写着「Evidence: the one result type every Craft Anything tool returns」——311 个工具，每个返回的都是同一种记录：看了什么、问了什么、回来什么、有多确定、凭谁的权威、哪些没查到、指向目标哪里。

置信度只有三档，`Observed`（直接读到）、`Derived`（确定性函数算出）、`Inferred`（启发式或模型解释的最佳猜测），界面上翻成「Seen it / Worked it out / Best guess」。记录的 id 是它规范化 JSON 的 SHA-256，同一观察永远同一个 id，改一条就能被发现。

于是 Check 不再是一句「完成」，而是逐项比对：网站在三个屏宽下的截图、游戏自带的自测、程序自己跑起来的画面，生成结果和原作哪里不匹配就列出来，再改一轮。`docs/tool-status.md` 是 2026-10-16 在真实输入上做的逐工具审计，逐条标 Verified / Partial / Fixed / Unverified，还附了四个真实二进制跑出来的函数数、指令数、耗时。**纯取证不需要 AI**，README 把这句写在工具清单旁边；模型只在四步里的 Build 那一步干活。

第二问是**允许看多少**，这条更反直觉。`crates/engine/src/clean_room.rs` 是一张白名单，默认净室模式下只有名单里的 116 个工具能跑：会话与证据、提问卡与审批卡、构建方自己的项目文件、访客视角的网站截图与可见布局、窗口画面、运行录制、手机屏幕。原作的代码、文件、页面源码一概不读。

源码注释把规则写得比口号硬：「Every other tool, a plugin's included, needs Deep mode, so a new tool is Deep-only until it's added here」——新加的工具和插件默认看不到内部，要逐个显式加进名单。被拒时返回结构化错误，附上原因「This looks inside the original (its code, files or page source), which Clean room never does.」和修复方式（标题栏开关、Settings、`settings_set deep_mode true`、单次 `--deep`）。报告里也会写明「Clean room (nothing inside the original was read)」。

这条边界还顺着状态往下走。`craft.json` 里有个 `agent_session_deep` 字段，记着 agent 会话是在哪个模式下存的；早期没有这个标记的会话只按 Deep 恢复，因为它可能读过原作。

`AGENTS.md` 第 23 条把分工定成规则：操作专有软件的 agent 只许写行为规格，写代码的 agent 不许操作该软件、也不许读它的安装。连组织规范都是「看的人不写、写的人不看」。

所以挑这类系统，第一问不是能生成多像，是**它靠什么判定像、它凭什么限制自己**。前者决定产出能不能验收，后者决定产出能不能被主张是自己的。这个判断换掉工具名照样成立：竞品分析、协议逆向、合规重写、按参考资料写综述，都要回答「依据是什么」和「允许引用到哪一层」。

成立条件得摆出来：目标要能被外部观察（有界面、能跑、有可见输出），产出的目标是可核对的近似而非逐字节还原，且你确实需要一条能审计的依据链。反过来，只想快速要个能跑的草稿、目标只有二进制没行为可看、或者要 1:1 像素完全一致，这套台账就是负担。README 也明说净室「不是操作系统沙箱」，它不隔离你的电脑，coding agent 仍以你的权限行动。

## 它实际交出什么

流程是写死的四步，Simple 界面上就显示这四格：Study（研究）→ Build（构建）→ Check（检查）→ Ready（就绪）。研究阶段用取证工具把原作变成证据；构建阶段把需求、证据和你指定的技术栈交给本机已登录的 coding agent；检查阶段跑生成结果并与原作比对；就绪后打开、试玩、预览，或在底部输入框继续提要求。

`crates/ai/src/rebuild/kinds/screenshot.rs` 里的 `SCREENSHOT_CONTRACT` 很能说明这套思路：为了让检查「看得见」一个没有网页可截图的程序，它在给构建方的 brief 里要求程序实现一个 `--screenshot <file.png>` 选项——正常启动、画约 120 帧、把窗口存成 PNG 再退出，检查阶段用这个选项跑一遍，图不是空白才算过。两张图缩到 640×360 用感知相似度比，源码里诚实标注这个数「advisory for now: it doesn't decide when to stop refining」，目前只是提示，不替你决定何时收工。

网站那条线更细：`kinds/website.rs` 里最多研究 12 条路由，`states/` 存起始页展开的菜单、弹窗、标签页，窄屏另有 `states-390`，检查在三个屏宽下比截图。应用与游戏则是跑自己的构建与测试（`check.rs` 用项目工具链的 cargo、npm 或游戏引擎命令），每轮结果落在 `checks/round-N/`。

工具层是同一个引擎的三张皮：egui 桌面应用、`craft-anything-cli`、MCP server，部分还能编成 WebAssembly 在浏览器里跑。生成的 `docs/tools.md` 列出 17 个 toolset、311 个 engine 工具，每个既是 CLI 子命令又是 MCP 工具，`craft-anything-cli commands` 按 toolset 全列出来，`craft-anything-cli mcp` 就能把整台引擎交给别的 agent 驱动。

项目文件夹本身就是台账：`craft.json`（请求、目标、状态、历史）、`capture/`（从目标录到的东西）、`app/`（生成的项目）、`checks/`（每轮比对）、`investigation.cany`（证据）、`inbox/`（待答的问题）。想跨版本比对或交接给别人，直接交这个文件夹。

## 从零跑通

按使用顺序给，每步都能照着做。

**一、备齐前置。** 源码构建要 Rust 1.97 或更新（本机 1.94.1，差一截，走安装包更快）；Debian / Ubuntu 装桌面版还要 `build-essential libxkbcommon-dev libwayland-dev libx11-dev libgtk-3-dev` 等一批系统库。构建阶段必须有本机已登录的 coding agent，Claude Code 排在第一位，用你自己的 `claude` 程序和自己的登录，Craft Anything 不碰你的账号；开工前它会查 `claude auth status`，没登录就停在一句「Sign in to Claude Code」。

**二、装。** 直接下 Releases 里的安装包最省事：macOS 是签名并公证过的 universal dmg，Windows 有 x64 / arm64 的 msi 与 portable zip，Linux 有 AppImage、deb、rpm、Flatpak 和 tarball，FreeBSD 有 tarball，另有纯静态的 Web viewer zip。

0.2.0 之后 CLI 已经打进 app，只有想脱离图形界面用命令行才单独下 macOS 的 CLI zip；浏览器下载的那个 zip 可能被 macOS 拦，改用终端 `curl -fLO ... && ditto -x -k ...` 或 `xattr -d com.apple.quarantine`。源码路线是 `git clone && cargo run --release -p craft-anything`，CLI 用 `cargo install --path apps/craft-anything-cli`。

**三、自检与选模式。** `craft-anything-cli doctor` 检查安装、coding agent 和引擎缺什么。界面分 Simple（默认，四格进度加大白话提问卡、审批卡）和 Advanced（`Ctrl/Cmd+K` 调全部工具，还有函数列表、伪 C、反汇编、调用图、证据台账）。

模式默认净室；要读内部就切 Deep——标题栏开关、Settings、`settings_set deep_mode true`，或单次 CLI 加 `--deep`，反之 `--clean-room`。

**四、跑第一次重建。** `craft-anything-cli rebuild https://example.com "Recreate this website"`；没有目标写 `-`，例如 `rebuild - "A snake game in Rust" --rounds 1`。继续已有项目用 `--continue-in "<项目文件夹>"`，在指定文件夹起项目用 `--project-folder "<目录>" --existing edit`（把已有文件当作要就地修改的 app）或 `start-from`（当作素材，app 建在旁边的 `app/`）。

`--build-with` 指定 unity / unreal / godot / rust，`--backend` 选 agent，`--rounds` 定精修轮数（默认 2）。新项目默认落在 `Documents/Craft Anything`。

**五、看结果并收敛。** 项目页列出四步里做到哪步、每项检查「还不一致」在哪、结果有多像；规则之外的动作弹审批卡（Allow once / Always for this project / Don't allow）。`docs/claude-code.md` 写了审批的边界：允许编辑 `app/` 内文件和固定构建命令，拒绝永不退出的 dev server，其余按 web、commands、outside_files、publish、delete_outside、system、other_tools 七类逐项目设定。

别忘了装依赖本身会跑代码——npm 的 install scripts、Rust 的 build scripts、Python 的 setup 都会执行，对不信任的项目别点 always allow，必要时 `npm install --ignore-scripts`。

**六、进阶与无人值守。** `craft-anything-cli setup` 把引擎接到 coding-agent 应用；`commands` 列全部工具，`mcp` 起 MCP server，大结果先给摘要再用 `core_evidence_browse` 分页。`--unattended` 让问题取第一个选项、审批一律拒绝，适合夜里批量跑，代价是项目外什么都不发生。

Web viewer 是纯静态站点，丢进去的文件只在浏览器里读、不上传，但只做「这文件是什么」这类纯 Rust 分析，要完整跑程序、接外部引擎或用 AI 还得桌面版。

## 八个场景，什么时候该用它

**一、复刻一个自己拥有、但没有源码的站点。** 三屏宽截图、展开的菜单、可见文本与量到的布局都进证据，`checks/` 每轮列出还差哪几项。比对着成品截图来回改有据可依。

**二、把老游戏的玩法挪到新引擎。** Unity、Unreal、Godot 都在支持列表，用 `--screenshot` 自测和游戏自带 self-test 当验收，而不是「看着差不多能玩」。

**三、内部老工具换技术栈。** 只按可见行为写规格，把「这个按钮点了发生什么」变成可核对的清单，再让 agent 在新栈里实现。旧代码不进上下文，交接材料也不必搬。

**四、合规要求不能读对方代码的行为学习。** 净室模式的价值就在这里：主动关掉能看内部的工具，产出还自带「读过什么、没读什么」的标记。它不等于法律意义上的独立创作证明，但至少把技术事实留全了。

**五、逆向自己的二进制、固件或抓包。** Deep 模式用自带的解码器、反汇编器、反编译器，装了 Ghidra 再叠一层；工具覆盖原生程序、.NET、Java、Android、Apple、Electron、网站、数据库、游戏文件、pcap。这条线和只做逆变换的工具是互补的，见 [解混淆：把变换倒着做一遍](/posts/collections/webcrack/)。

**六、给生成项目做可复核的验收。** `craft.json` 存历史，`checks/` 存每轮比对，`investigation.cany` 存证据，`core_evidence_export` 能导出。评审时交文件夹，不交「我觉得挺像」。

**七、把 311 个工具接进自己的 agent 流程。** 每个工具既是 CLI 子命令又是 MCP 工具，脱离 GUI 也能研究目标或跑完整重建。这跟「把关系抽一次落盘给 agent 用」是同一类取舍，见 [让 Agent 读懂一个仓库](/posts/collections/graphify/)。

**八、教学与文件考古。** Web viewer 拖进一个文件就能在浏览器里说清它是什么，纯 Rust 分析器、文件不出设备，需要 WebGPU 或 WebGL2；wasm 超过 24 MiB 会被打包脚本直接拒掉。

不适合的场景同样明确：要精确还原原作者的代码、注释与命名，工具给不了；目标带 DRM、登录或反作弊，README 明说不碰；本机没有登录的 coding agent，Build 那步就断；只想快速出个草稿，四步加台账太重；想批量上生产，它还是 early alpha。

## 本机核到什么，没核到什么

端到端没跑起来，理由记在下面。本机 `rustc 1.94.1`，低于要求的 1.97；`curl` 拉官方 macOS CLI zip 等了 180 秒收到 0 字节后超时，换 `gh release download` 也卡在 release-assets 的 TLS 握手。小文件是通的——`SHA256SUMS.txt`（5264 字节）拿到了，里面 CLI zip 的校验和是 `ddbae05f52a5526e149f656b0b44cf73a60ad9ec0a33d718f330bf231b988c2f`，但二进制本身没下下来。

没跑通不等于没核。我把四份真实文件拉到本机用 python 解析，数字可复现：

| 文件 | 本机解析结果 |
|---|---|
| `docs/tools.md` | 17 个 toolset，311 个 engine 工具，311 个唯一 id；core 37、native 55、browser 24、adb 24 |
| `crates/engine/src/clean_room.rs` | 白名单 116 个工具；拒绝原因与修复提示原文；`{"reason":"clean_room","tool":id}`；单测断言 `core_target_open`、`native_function_pseudocode`、`js_app_map` 等 7 个工具净室不可用 |
| `docs/schemas/craft.schema.json` | 28 个顶层字段；`approvals` 只允许 web / commands / outside_files / publish / delete_outside / system / other_tools 七类；`asset_budget_usd` 默认 5.0；`agent_session_deep` 记会话模式 |
| `docs/tool-status.md` | 13 行汇总表合计 134 Verified、11 Partial、11 Fixed、52 Unverified；Android adb、Apple、Frida 三行标注「no device」「run foreign code; not executed in the audit」 |

还核到一处信源不一致，值得单独记：英文 README 写 320 个工具（引擎里 300 个），中文 README 写 314 个（引擎里 298 个），而 `cargo xtask tools` 生成的 `docs/tools.md` 写 311 个 engine 工具。一个月里从 v0.1.0 推到 v0.6.1、还有 nightly，多语言 README 没跟上生成文档。文章取生成文档的数，README 里的「320」只当约数看。

中文界面的文案也从 `README.zh.md` 逐句对过：研究 → 构建 → 检查 → 就绪、净室 / 深度、简单 / 进阶、提问卡与审批卡、四步里已完成两步，不是靠英文猜的。

## 同类方案怎么选

对比按判据排，不按功能打分。分歧集中在两处：判定「像」的依据从哪来，以及事实要不要带出处与限制。

| 方案 | 凭什么判定「像」 | 事实带置信与出处 | 读不读原作内部 | AI 用在哪一步 | 产物能否复核 | 主要代价 |
|---|---|---|---|---|---|---|
| 人眼比对截图 | 感觉 | 无 | 看得见的才看 | 无 | 靠口头描述 | 说不清差在哪，无法迭代 |
| 通用 coding agent 直接看图写 | 模型说「完成」 | 否 | 取决于你喂什么 | 全程 | 弱 | 快，但没有验收依据 |
| 截图 / 设计稿转代码工具 | 单张图的相似度 | 否 | 通常不读 | 生成那一步 | 弱 | 多页面、多屏宽、交互状态基本顾不上 |
| 逆向工具（webcrack / Ghidra 等） | 不判定，只还原 | 部分是确定性的 | 必须读 | 通常不用 | 还原产物可查 | 只解决「原作是什么」，不解决「新版本像不像」 |
| 录制回放 / RPA | 步骤能否重放 | 否 | 读界面 | 无 | 有录屏 | 复现操作，不产出新代码 |
| 自己写检查脚本 + agent | 自定义断言 | 自己加才有 | 自己定 | 生成那一步 | 强，取决于写多少 | 每条规则都要自己维护 |
| Craft Anything | 三屏宽截图、自测、运行逐项比对 | 统一 Evidence，含置信 / 权威 / 覆盖 / 局限，SHA-256 id | 净室默认不读，Deep 才读 | 只在 Build | `checks/` + `craft.json` + 证据可导出 | early alpha、要登录 agent、311 工具里 52 个 Unverified |

按成立条件给清单：

- 只要一个能跑的草稿 → 通用 coding agent 或截图转代码，别上四步流程。
- 需要说清「还差哪几项」并逐轮收敛 → 挑带证据台账与逐轮比对的那类，判定依据要能落盘。
- 法务或合规要求不接触对方代码 → 净室白名单是硬条件，还要确认它默认拒绝、新工具默认不许看。
- 目标只有二进制、要看函数与伪 C → Deep 模式配逆向引擎，Ghidra 可选。
- 想把工具接进已有 agent 流程 → 看有没有 CLI 与 MCP 双通道，别被 GUI 锁住。
- 要精确还原原作者代码与命名 → 这些方案都不做，别把「复刻」理解成恢复源码。
- 已有自己的验收脚本 → 先比工具能不能导出结构化证据，别把两套台账并行维护。

目标方案的风险也得摊开，按五类列：

- 阶段：early alpha，`v0.6.1`（2026-11-12）距建库 2026-10-31 才一个多月，同期还有 nightly；`docs/STATUS.md` 有 456KB，把 works / partly / released / next 分列，但版本还很新。
- 覆盖：逐工具审计里 52 个 Unverified、11 个 Partial；Android adb 23 个、Frida 9 个、Runtime 5 个因没设备或「会跑外来代码」没在审计里执行；部分能力只用替身测过，行为检查对应用与游戏仍标 partly。
- 边界：净室是工具层策略，不是系统沙箱；`docs/claude-code.md` 自己写着「These raise the bar; they aren't a wall」，能跑任意命令的构建方仍以你的权限行动，且「Not yet checked live against Claude Code or an ACP agent」。只有 Claude Code 的权限收敛做全，Codex 适配器「hasn't been verified on a real install yet」，Kimi「hasn't been run live yet」，其他 ACP agent 在 chat 里不受同一约束。
- 成本与安全：要 Rust 1.97+ 或对应安装包，要自带并登录 coding agent；装依赖会执行包里的安装脚本，审批选了 always allow 就把一类命令全放开；图片与 3D 生成要自己的 fal.ai key，按项目预算（默认 5 美元）先问；Flatpak 版因沙箱起不了浏览器，研究网站得换别的包。
- 合规：README 要求只用于自己拥有或获准检查的软件，不绕过 DRM、登录或反作弊，构建方被告知不得复制 logo、照片或文字；工具给的是技术事实与边界标记，法律判断仍在你这边。

## 本次采集学到的判断

把「像不像」留在人眼里，就永远只能靠感觉迭代；把它换成一份带置信、出处和局限的证据清单，差异才变成能逐项消掉的条目。同样地，让工具什么都能看，产出再像也说不清依据；主动划出「不读什么」，反而让结果多了一层可以被追问、被声明的性质。

这个项目和前面几篇走的是同一条路：把确定性工作从模型手里拿回来。图谱不是向量检索，闸门不是模型自觉，逆变换不是读懂，这里的取证与比对也不是模型打分。

判断这类系统，问两句就够：它凭什么说自己做得对，它凭什么限制自己能看多少。第一句定验收，第二句定信任。
