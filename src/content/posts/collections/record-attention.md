---
title: 演示视频：把「后期找镜头」换成「录制时记数据」
published: 2026-12-21
draft: false
description: 录三分钟演示要打两小时缩放关键帧？拆开 OpenScreen 的录制遥测、工程 JSON 与 headless CLI，看它怎么把「观众该看哪」变成可重算的数据，附五步实操与六方案对比
tags: [开源, 工具, 视频, 方法论]
category: 收藏
sourceLink: https://github.com/getopenscreen/openscreen
---

先说一个具体场景。

你录了三分钟软件演示，回放时光标在屏幕上乱窜，加载条停了十几秒，讲到「点这里」的时候镜头还停在整屏。想让它像那些产品视频一样，鼠标走到哪镜头跟到哪，字幕和旁白严丝合缝，得把素材拖进剪辑软件，一个缩放关键帧一个关键帧地打。

我为了复刻这个效果在本机写过一份 ffmpeg 配方。`zoompan` 表达式排 smootherstep 缓动，Pillow 生成字幕胶囊和黄色光标，逐条 `overlay` 配 `enable='between(t,...)'`。跑通了，12 秒样片抽帧确认镜头、光标、字幕都在。代价是每个缩放区间和每条字幕都要手填进 JSON，改一次镜头就重跑一遍渲染，换素材等于时间轴重写。

同一段时间里，我拆过一段 3024×1964、120fps 的 B 站教程录屏。自动推近的镜头、黄色圆形光标、底部橙色章节角标加逐句字幕，三者始终压在同一秒上。这种同步感不是剪出来的，是设计出来的。

## 判断：注意力数据在哪一刻产生

镜头跟随、光标平滑、字幕同步，三件事共用一份时间轴。时间轴的原料只有两种：录制时同步落盘的遥测，或者事后从画面像素里猜。

前一种能重算、能改颗粒度、能交给脚本；后一种只能人工标注，改一次重来一次。我的 ffmpeg 配方属于后者，所以它做出的是「一段片子」，不是「一条可维护的产线」。

`getopenscreen/openscreen` 把这一步放在录制时。`record` 默认 `--cursor editable-overlay`：系统指针被藏起来，指针轨迹写成 `<video>.cursor.json` 遥测文件。`export --auto-zoom` 拿这份文件按点击聚类生成缩放，`captions` 用本机 Whisper 转写同一条音轨，编辑阶段改的是工程 JSON 里的 `editor.zoomRegions` 和 `annotationRegions`，不碰像素。

所以挑这类工具的第一问不是缩放曲线顺不顺滑，是注意力数据在哪一刻产生、以什么格式落盘、编辑阶段还能不能重算。

成立条件得写清楚：你要反复出片，要让脚本或 agent 复现，要字幕与操作对得上。只发一次给同事看一段，遥测文件和工程格式都是负担，直接录屏发出去更快。

## 按使用顺序走一遍

仓库是社区续版：原作者 Siddharth Vaddem 在 v1.5.0 后归档了 `siddharthvaddem/openscreen`，经他同意由社区以同名同 MIT 协议继续。截至 2026-12-21，9798 stars、712 forks、30 位贡献者，最新稳定版 v2.5.0 发布于 12 月 11 日，主语言 TypeScript，另有约 420 万字节 Rust 用于原生采集与合成。

### 一、安装

macOS 走 Homebrew，或取 Releases 的 `.dmg`。1.9.0 之后的构建有 Developer ID 签名和公证，Gatekeeper 不拦。Windows 推荐 Microsoft Store 包（`winget install --source msstore OpenScreen`），独立 `.exe` 未签名，SmartScreen 会报未知发布者。Linux 有 `.deb`、`.rpm`、`.pacman`、AppImage 和 Nix flake 五条路。

系统要求是 macOS 13 Ventura 以上（ScreenCaptureKit 的门槛）、Windows 10 build 18362 以上、8 GB 内存起、推荐 16 GB。

### 二、授权与舞台

macOS 首次启动要在「系统设置 → 隐私与安全性」给两个权限：屏幕录制、辅助功能。README 明说两者不齐就不能开始录制；辅助功能还决定点击和指针形状能不能被记进遥测，缺了它点击自动缩放就没了。

舞台布置比参数更影响成片。仓库自带的 `openscreen-capture` skill 给了一套硬规矩：一个约 1600×1000 的干净窗口，网页用 `chrome --app=<url> --window-size=1600,1000 --user-data-dir=<临时目录>` 去掉浏览器外框；地址栏、书签栏、用户名、cookie 横幅、通知、真实客户数据一律不入镜；开拍前塞好可信的示例数据。

### 三、录制与遥测配对

编排规则写在 skill 里，全是能直接照做的数值：前 2.5 秒保持全景不动、只出结果，第一个动作在 2.5 秒之后；每次指针移动 700–900 ms，点击后等结果重绘完再停 1 秒；两次点击间隔不到 3 秒会被合并进同一个缩放，想各自成镜就把间隔拉到 3 秒以上；打字 55–70 ms 一个字符；收尾把指针挪开、留 2 秒静帧。

命令行路径是 `openscreen record --window "MyApp" --mic --duration 20 --project demo.openscreen --json`。`--window` 匹配标题子串并优先于 `--display`；`--mic` 决定后面有没有字幕可转写；`--json` 走 NDJSON，`done` 事件带 `screenVideoPath`、`cursorDataPath`、`durationMs`。

驱动方式决定遥测来源。真实鼠标由系统记录；Playwright/CDP 脚本不动真指针，得把每个动作的 `at`、`x`、`y`、`click` 记成日志，再用 `setPointerTrack` 交给工程。仓库甚至带了一个 headless 配方：按两倍显示比例逐帧截图（1280×720 视口出 2560×1440），编码成 30fps MP4，同时写出指针日志，桌面上不开任何窗口。

### 四、日常编辑出片

skill 给的编辑顺序有因果，不能换：先定画幅，再裁切，再剪掉死时间，然后加缩放、加标注、遮隐私、转字幕，配乐与配音放在末尾。因为一次裁切会移动它后面所有的标尺秒数，标注写在输出帧上不随画面缩放漂移，而模糊框用的是录制画面的百分比，缩放时才能盖住该盖的东西。

缩放深度 `depth` 取 1–6，对应 1.25× 到 5×，文档建议 `depth: 1` 用于动作和结果分处两地、`depth: 2` 用于单个结果，更深的只留给小字；镜头要在动作发生前完全推到位，保持至少 1.5 秒。字幕流程是 `transcribe`（本机 Whisper，首次下载模型约 264 MB）、`setCaptionSettings` 打开样式、导出时烧进画面。

### 五、进阶：交给脚本和 agent

CLI 的四步自动化在 `website/docs/cli.md` 里给全了：`record` 写工程，Node 一行改 `zoomRegions`/`annotationRegions`，`captions` 转写，`export --auto-zoom --json` 渲染。想用 TTS 代替真人旁白，就 `say -o voice.m4a ...` 再 `export --audio voice.m4a --audio-mode replace`；但文档提醒，`captions` 读的是录制音轨，混进来的配音拿不到字幕。

再上一层是 agent。README 开头那句话可以直接粘给 Claude Code 或 Codex：`npx skills add getopenscreen/openscreen --skill openscreen-demo -y`。装好 MCP 后，agent 写分镜表、录制、用 OpenScreen 自己的编辑工具改片、导出、逐帧检查，再挂到 PR 上。分镜表规定一条片子只讲一件事，前 3 秒出结果，每个节拍一个动作加不超过 6 个词的标注。PR 视频 10–30 秒，发布视频 20–60 秒；发布到 X 的帖子只在你明确说「是」之后才发出去。

## 同类方案对比

判据维度比功能打分更有用：注意力数据从哪来、编辑单位是什么、谁决定镜头、出片能否复现、代价落在哪。

| 方案 | 注意力数据 | 编辑单位 | 谁定镜头 | 复现能力 | 代价 |
|---|---|---|---|---|---|
| Screen Studio（商业） | 录制时采集 | GUI 时间线 | 自动跟随 + 人工 | GUI 导出 | macOS only，订阅制 |
| getopenscreen/openscreen（MIT） | `<video>.cursor.json` 遥测 | `.openscreen` 工程 JSON | 点击聚类 + 人工 + agent | headless CLI / MCP / CI | 格式与 CLI 可能破坏性变更 |
| webadderallorg/Recordly（AGPL-3.0） | 光标活动建议缩放区间 | `.recordly` 工程 | 自动建议 + 人工拖拽 | GUI 时间线 + 分享链接 | 个人免费，官方包商用需授权 |
| connerkward/screenstudio-alt-skill（MIT） | `events-log.swift` 60Hz 记录光标/点击/按键 | `--regions` JSON + 本地 studio 时间线 | 点击聚类，ffmpeg `zoompan` | 纯命令行，可脚本化 | 事件必须录制时开，事后无法还原 |
| ffmpeg + Pillow 自配 | 事后从像素猜 | 手写 JSON + 滤镜链 | 全部人工 | 命令链可复现，时间轴不可复用 | 每条字幕每个镜头手填 |
| revideo / Remotion | 不适用，画面由代码生成 | TypeScript 场景 | 代码写死 | 参数化批量渲染 | 不是录屏工具；Remotion 公司 >3 人付费 |

按成立条件选：

- 要反复出片和 CI 复现，看工程格式与 CLI 是否稳定，选 OpenScreen 或 screenstudio-alt。
- 要中文离线字幕和一键成片，看 Whisper 是否在本机跑，OpenScreen 与 Recordly 都满足。
- 只想免订阅做出 Screen Studio 那种观感，且只在 macOS 上用 GUI，Recordly 的时间线更顺手。
- 每次发版要生成一批参数化视频，看代码化方案，别拿录屏工具硬凑。
- 只发一次、只要一个静止镜头，直接用系统录屏，别引入工程格式。

目标方案的风险要照 README 和 CLI 文档直说。项目自己写着处于活跃开发期，`.openscreen` 工程格式和 CLI 会在版本间发生破坏性变更，升级后要复查脚本。CLI 不是服务器工具：每条命令都启动 Electron，需要显示服务器；无屏 Linux 上 `export` 可以靠 `xvfb-run` 加 lavapipe 跑，`record` 不行，Wayland 的 portal 每次还要人点选窗口。

字幕只烧进视频，不导出字幕文件；MP4 固定 H.264、默认 60fps，没有码率选项。平台差异也真实存在：macOS 15 之后系统会周期性重问屏幕录制权限；Windows 10 上录制条点不动要设 `OPENSCREEN_DISABLE_CONTENT_PROTECTION=1`；Linux Wayland 的点击特效需要 evdev 读权限，否则每次光标采样都只是移动。

换掉工具名，这条判断还在：先确认「观众该看哪」是在录制时变成数据，还是在后期靠人补。前者能重算，后者只能重做。
