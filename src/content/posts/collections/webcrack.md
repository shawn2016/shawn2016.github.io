---
title: 解混淆：把「让模型读懂」换成「把变换倒着做一遍」
published: 2026-11-30
draft: false
description: 3097 star 的 webcrack 零 LLM，用 Babel AST 把 obfuscator.io、webpack、Babel 留下的确定性变换逐条写回。从只有 dist 的老项目、线上报错定位、第三方脚本审计等真实场景出发，写清判断这类工具看的是「还原排版还是还原变换」和「为拿结果要不要执行不可信代码」，附本机五组实跑与七方案判据对比
tags: [开源, 工具, 逆向, JavaScript, AST, 方法论]
category: 收藏
sourceLink: https://github.com/j4k0xb/webcrack
---

# 解混淆：把「让模型读懂」换成「把变换倒着做一遍」

线上一个第三方脚本抛错，堆栈指向 `bundle.js` 第 1 行第 48321 列。下载下来是一整行 `function _0x1a2b(){var _0x3c=['\x48\x65']...}`，变量名是十六进制，字符串拆成数组，控制流被拍平成一张 switch 表。接手一个只有 `dist/` 没有 `src/` 的老项目也一样，代码能跑，但没人说得清某个模块原本叫什么、被谁引用。

这两件事的难点都不是语法看不懂。浏览器 DevTools 的 Pretty print 十年前就能给一行代码加换行和缩进，加完之后 `_0x1a2b` 还是 `_0x1a2b`。真正缺的是**原来那段人写的样子**：`console.log`、`if (x) { ... }`、`require('./utils/color.js')`、`<div><span>Hello {name}</span></div>`。

## 判断：还原不是理解，是认出工具留下的痕迹

压缩、混淆、打包、转译都是确定性程序做的。Terser 把 `!0` 写成 `true` 的反向，obfuscator.io 把字符串抽成数组再加一个解码函数，webpack 把每个模块包成 `(module, exports, __webpack_require__) => {}`，Babel 把 `a?.b` 降级成 `a === null || a === undefined ? undefined : a.b`。这些变换有固定形状，也就存在固定的逆变换。

webcrack 的全部依赖是五个 Babel 包、`@codemod/matchers`、`commander` 和 `debug`——没有模型，没有 embedding，没有网络调用，没有向量库。`packages/webcrack/src/unminify/transforms/` 下 24 个文件，一个文件管一条逆变换：`yoda.ts` 管 `1 == x` 写回 `x == 1`，`void-to-undefined.ts` 管 `void 0`，`json-parse.ts` 管 `JSON.parse("[1,2,3]")` 写回数组字面量。`concepts/unminify.md` 里那句话说得很直白：多数站点只是格式化代码，webcrack 把语法也转回去。

所以挑这类工具，第一问不是「模型够不够聪明」，是**它还原的是排版还是变换**。格式化改空白，逆变换改写写法；前者对任何代码都成立却没有信息增量，后者只在认得出工具痕迹时成立，一旦认出就能把丢掉的写法拿回来。这个判断换掉工具名照样成立：反编译、反格式化、sourcemap 缺失时恢复模块名、把 minified CSS 拆回选择器层级，都是同一个结构。

第二问是**为了拿到结果，它有没有执行不可信代码**。字符串数组可以静态内联，但带 RC4 编码、数组旋转、self-defending 的解码函数推不出来。

`deobfuscate/vm.ts` 的做法是把字符串数组、解码器、旋转器拼成一段 `setupCode`，丢进 isolated-vm 真跑一遍取返回值，`timeout: 10_000`。里面还有一行注释——生成代码时强制 `compact: true` 并去掉注释，因为 self defense 会用正则去匹配 `someFunction.toString()`。连反混淆里最像「理解」的环节，用的也是执行而不是推理。

代价紧跟着来。执行不可信代码就得有隔离沙箱，沙箱是有原生二进制的依赖：README 把 Node 版本锁在 22 或 24，注释解释 isolated-vm 不建议用奇数版本，`common-errors.md` 备好了 ABI 崩溃、`--no-node-snapshot`、pnpm 10 不跑 postinstall、堆内存溢出四种排查路径。仓库还有一条 high 级公告 GHSA-ccqh-278p-xq6w：Windows 下拆恶意 bundle 可任意文件写。

`v2.6.3` 从 vm2 迁到 isolated-vm，也是因为上游漏洞。**能力上限和信任边界是同一件事换来的**。

成立条件得说清：变形必须来自已知工具且形状没被手工改乱，逆变换才认得出；有 AST 和作用域分析，改写才敢下手；结果只承诺「尽可能接近原样」，注释、类型、变量命名这些在压缩时就被丢掉的信息，谁也变不回来。`concepts/unpack.md` 明写多 chunk 包还不支持，`jsx.md` 明写 JSX 反编译只对 React UMD build 有效，打包进 bundle 的 React 不行。`guide/introduction.md` 的 Planned Features 里才出现「可能用 GPT-3.5 做更聪明的变量重命名」——当前版本是零 LLM 的。

## 它实际交出什么

主流程在 `src/index.ts` 里是一个写死顺序的 stages 数组，每一步都能单独关掉。parse 用 Babel 且开了 `errorRecovery: true`（残缺语法也尽量救回来），接着 prepare 跑三条预处理变换——源码注释说单独一次 `traverseFast` 比合并进 visitor 快约 4 倍，还能把每个 AST 节点的内存占用减半。

之后是 deobfuscate（异步，唯一需要沙箱的一步）、`transpile` 加 `unminify`（顺序不能反，注释写着 unminify 是若干 deobfuscate/unpack/jsx 变换的前置）、可选的 mangle，然后才是 selfDefending、debugProtection 与 JSX 反编译（必须放在 unminify 之后才检测得到），收尾才 `generate` 出代码。

拆包放在生成代码之后，注释给了理由：unpackAST 会改同一棵 AST，可能让 import 落到非顶层，所以得先把代码生成出来。产物是 `deobfuscated.js`、`bundle.json`（类型、入口 id、模块 id 与路径）和按模块拆出的 `index.js`、`1.js`、`2.js`……`__webpack_require__(id)` 被重写成 `require('./relative/path.js')`。

`v2.16.0` 加了 Plugin API，`src/plugin.ts` 暴露五个挂载点 `afterParse / afterPrepare / afterDeobfuscate / afterUnminify / afterUnpack`，把 Babel 的 `parse`、`types`、`traverse`、`template`、`matchers` 直接交给插件。这等于承认内置逆变换覆盖不全，把认不出的痕迹留给使用者自己写——比宣称「万能还原」诚实。

## 从零跑通

按使用顺序给，每步都能照着敲。

**一、确认环境。** `node --version` 得落在偶数主线：README 与文档写 22 或 24，仓库 master 的 `engines` 已放到 26，奇数版本会因为 isolated-vm 的 ABI 起不来。本机是 v24.22.1 / npm 11.19.1。

**二、安装。** `npm install -g webcrack@latest`；用 pnpm 要加 `--allow-build=isolated-vm`，否则原生模块不会被构建。库形式 `npm install webcrack@latest`，ESM 与 CommonJS 都能用，本机在临时目录装了 46 个包、7 秒完成。

**三、不装也能试。** 打开 `webcrack.netlify.app`，纯浏览器运行，代码不出本机。`Alt+Enter` 跑一遍，`Shift+Enter` 把选中的表达式求值替换成值（`[[3+4]][0]` → `[7]`），`Ctrl+Shift+Enter` 按原文替换，`Ctrl+S` 下载当前 tab，`F1` 开命令面板。

URL 可带 `?code=`（上限约 1.6 万字符）或 `?url=`，文档提醒用 `?url=` 时 netlify 与 corsproxy.io 会看到那个地址，别用来传敏感代码。

**四、单文件日常处理。** `webcrack input.js > output.js`，或直接 `curl https://.../raw/script.js | webcrack`。日志走 stderr、代码走 stdout，所以重定向不会混进调试信息，也能被 Python 之类用 subprocess 管道调用。

**五、拆整包。** `webcrack bundle.js -o output -f`（`-f` 允许覆盖已有目录）。不带 `-o` 时终端只打印 `result.code`，有 bundle 会提示模块没显示、要用 `--output` 存盘。

**六、按需关能力与进阶。** `--no-deobfuscate / --no-unminify / --no-unpack / --no-jsx` 逐项关，`-m` 把变量名压短。库里对应 `webcrack(code, { jsx, unpack, unminify, deobfuscate, mangle, plugins, mappings, sandbox, onProgress })`：`mangle` 可传过滤函数只改特定前缀，`mappings` 用 matchers 给模块指定稳定路径（跨版本 diff bundle 时很有用），`result.bundle.modules` 是 `Map`，能按 id 取 `path` 和 `code`。

浏览器里反混淆字符串数组必须自己传 `sandbox`。文档给的极简实现是 `eval` 并附了 CAUTION「别拿它跑不可信代码」，playground 自己用的是 sandybox + `default-src 'none'` CSP + 10 秒超时。

## 八个场景，什么时候该用它

**一、只有 dist 没有 src 的老项目。** 拆 webpack/browserify 恢复模块边界和相对 require，比在单文件里 grep 快得多。多 chunk 包目前拆不动，先确认产物形态。

**二、线上报错定位到压缩后的一行。** 先把这一段 unminify 到可读，再谈断点；`1/0` 变 `Infinity`、`console["log"]` 变 `console.log` 之后，堆栈里的列号才对得上人脑。

**三、审计第三方脚本到底做了什么。** obfuscator.io 的 domain lock、debug protection、self defending、console disabler 会干扰观察，去掉之后才看得到真实行为。样本要在隔离环境跑，别直接连着生产网络。

**四、确认一段代码被哪些选项处理过。** 能去掉哪些痕迹反推开了哪些开关，这比猜「这大概混淆过」有用；认不出的形状说明是别的工具或手工改的，别硬套。

**五、排查构建产物里混进了什么。** `bundle.json` 给出模块清单和路径，配合 `mappings` 固定命名后可以做版本间 diff，回答「这次发版多了哪个依赖」。

**六、找回 React 组件结构。** `React.createElement('div', null, ...)` 反编译成 JSX，读组件树比读嵌套调用快。只对 React UMD build 有效，打包进去的 React 会漏。

**七、把降级过的写法还原成现代语法。** Babel/TS 产物里的 `arguments.length > 0 && ... ? ... : 1`、`x || (x = y)`、`a !== null && a !== undefined ? a : b` 分别回写为默认参数、`||=`、`??`，移交维护时省一轮人工翻译。

**八、给 agent 备可读上下文。** 把还原后的代码落盘再喂给 coding agent，比让它硬读混淆文本省 token 也少幻觉。这条是配合关系型上下文那条线的下游动作，见 [让 Agent 读懂一个仓库](/posts/collections/graphify/)。

不适合的场景同样明确：已经有 sourcemap 就用 sourcemap，那是原始信息，比任何逆变换准；只想让排版好看用 Prettier；只想问「这个函数干嘛」而不要求可编译还原，直接把片段丢给模型更快；指望变量名、注释、类型自动回来，当前工具都做不到。

## 本机实跑核到什么

在 `/tmp/wc-run` 装 2.16.0 后跑了五组，输入输出都记在下面，不是文档摘抄。

| 输入 | 输出 |
|---|---|
| `console["log"](1+1);var a=!0;`（CLI stdin） | `console.log(2); var a = true;` |
| `if(a)b(),c(); for(;;) x(); JSON.parse("[1,2,3]"); !![]; 1==x;` | 括号块、`while (true)`、`[1, 2, 3]`、`true`、`x == 1` |
| `console[_0x8b(2)](_0x8b(0)+' '+_0x8b(1))` + 字符串数组与解码器 | `console.log("Hello World");` |
| `React.createElement('div', null, React.createElement('span', null, 'Hello ', name))` | `<div><span>Hello {name}</span></div>;`（传 `jsx: false` 则原样保留） |
| `function _0x379214(_0x5e1b2e){...}` + `mangle: id => id.startsWith('_0x')` | `function f(p) { ... }` |

拆包也真跑了：两模块的数字 id webpack 包，`-o out-numeric -f` 生成 `436.js`、`912.js`、`bundle.json`、`deobfuscated.js`，`bundle.json` 里 `"type": "webpack"`、模块 id 与 `./436.js` 路径一一对应。

两处诚实的边界。我手写的 bundle 没有 webpack 标准的入口标记，`entryId` 是空字符串，也没生成文档里列的 `index.js`；模块 id 写成 `"./src/index.js"` 时路径拼成了 `"././src/index.js"`。工具按输入原样处理，不替你猜入口。

另外 npm 11 安装时提示 `isolated-vm@6.2.0` 的 install script 未被 allowScripts 批准，但 `node-gyp-build` 找到了随包分发的预编译二进制，字符串数组那组仍跑通了——换台机器未必这么顺，`common-errors.md` 那四种排查路径不是摆设。

## 同类方案怎么选

对比按判据排，不按功能打分。关键分歧只有两处：还原的是排版还是变换，以及为拿结果要不要执行输入里的代码。

| 方案 | 还原层次 | 依据从哪来 | 执行不可信代码 | 认得打包器痕迹 | 命名能否回来 | 代码出不出本机 | 主要代价 |
|---|---|---|---|---|---|---|---|
| Prettier / js-beautify / DevTools Pretty print | 只改空白与缩进 | 无，纯排版 | 否 | 否 | 否 | 否 | 零信息增量 |
| Source Map | 精确到原始行列与命名 | 构建时留下的原始产物 | 否 | 不适用 | 能 | 否 | 得先有 `.map`，生产常不发布 |
| LLM 直读片段并解释 | 语义解释，不改代码 | 模型推理 | 否 | 弱 | 能给建议名 | 是（粘贴即出） | 结果不可编译、会幻觉、长文件受限 |
| synchrony / ben-sb/javascript-deobfuscator | 针对 obfuscator.io 的逆变换 | 模式匹配 | 视实现 | 否 | 否 | 否 | 覆盖集中在反混淆，不拆包不去转译 |
| 手写 Babel 插件 / 自己写 AST 脚本 | 任意，取决于你写多少 | 自己定义的匹配规则 | 可避免 | 自己写才有 | 否 | 否 | 每个新变换都要重写一遍 |
| 浏览器动态调试 + 手工求值解码函数 | 拿到运行时的真实值 | 实际执行 | 是 | 否 | 否 | 否 | 慢、要人盯、易踩反调试陷阱 |
| webcrack | 排版 + 写法 + 模块边界 | 确定性逆变换表 | 是（隔离沙箱，10s 超时） | webpack / browserify | 否，只能 mangle 成短名 | 否（浏览器版不出本机） | 原生沙箱依赖、版本锁死、历史 CVE |

按成立条件给清单：

- 只想看清排版 → 格式化器，别上逆变换，多装一个原生依赖不划算。
- 有 sourcemap → 用 sourcemap，逆变换再准也是猜，原始映射不是。
- 拿到整包、要恢复模块边界 → 拆包类（webcrack）；只有单文件混淆、目标就是 obfuscator.io → 专门的反混淆器更轻。
- 只问「这段逻辑干嘛」、不要求产物能编译 → 让模型解释片段，比逆完整包快一个量级。
- 要跨版本比 diff、要稳定路径 → 用 `mappings`，别依赖自动生成的模块名。
- 要变量名、注释、类型 → 都得人工或模型补，把这项写进工期，别写进「自动化覆盖」。
- 处理来路不明的样本 → 隔离环境，先确认版本已修 GHSA-ccqh-278p-xq6w，别在带生产凭证的机器上 `-o` 拆包。

目标方案自身的风险也得摊开，按五类列：

- 合规：反混淆他人代码要确认授权与许可边界，工具不替你判断这件事。
- 安全：拆包会按 bundle 里的模块路径往磁盘写文件，已有 high 级任意文件写公告 GHSA-ccqh-278p-xq6w。沙箱执行解码函数把攻击面搬进本机，Node 侧靠 isolated-vm、浏览器侧要自己传 sandbox，文档明确警告别用 `eval` 跑恶意代码。
- 覆盖：多 chunk 不支持、JSX 只对 React UMD、旧版 obfuscator.io 不在支持列表，自定义或手工混淆基本认不出。
- 结果：README 措辞是「尽可能接近原始源码」，release 里有过「因 NaN 破坏语义而撤销关系运算符反转」这类修正，说明逆变换会改错，还原产物要跑测试再信。
- 维护：v2.15.1（2025-02）到 v2.16.0（2026-04）隔了一年多，虽然 2026-11 仍有提交，但 14 位贡献者、单一主要维护者，别把它当长期基础设施锁死。

## 本次采集学到的判断

「还原」和「理解」是两件事。前者是认出工具做过的确定性变换、逐条写回逆变换，不需要模型，但需要一张不断补的变换表和一次受控执行；后者是补回压缩时丢掉的名字、注释和意图，只能靠人和模型，且永远带猜测成分。把两者混在一个产品描述里，就会既高估自动化能覆盖的部分，又低估执行不可信代码带来的环境代价。

判断这类工具，问两句就够：它改的是空白还是写法；它为了拿到结果，有没有跑输入里的代码。第一句定能力上限，第二句定信任边界。
