# 架构与开发

本文面向想要理解 BossClaw 内部结构或参与开发的读者。

---

## 一、技术栈

| 层 | 技术 |
| --- | --- |
| 桌面框架 | Electron `^42`（Chromium 148） |
| 渲染层 | React 18 + TypeScript + Vite 5 |
| UI 组件 | Ant Design 5 |
| 状态管理 | Zustand（persist 中间件接 localStorage） |
| 本地存储 | localStorage（零后端依赖，数据本地优先） |
| 打包 | electron-builder（目标由 `desktop-app/package.json` 的 `build.*.target` 决定：Windows NSIS + 便携版 / Linux AppImage + deb / macOS dmg + zip） |
| 支持平台 | BOSS 直聘 / 猎聘 / 智联招聘 / 前程无忧 51Job（`src/lib/bossclaw/platforms.ts` 平台注册层收口：元数据 / 投递语义 / 外部网申文案 / 阶段标签 / 每日上限 / **能力矩阵**；Camoufox 侧在 `camoufox/platforms/`，能力矩阵与 TS 侧**双源同口径**，判定统一走 `platformSupports()`） |
| 可选桥接 | OpenClaw Node 服务（127.0.0.1:18765）、Camoufox Python 桥（127.0.0.1:18767） |
| 外部 Agent 通道 | 本地控制桥 `electron/control-bridge.cjs`（127.0.0.1:17650，默认关闭）+ `mcp/bossclaw-mcp`（零依赖 stdio MCP，9 工具 / 3 组） |

## 二、进程模型

```
┌────────────────────────── 主进程（main.cjs，CommonJS） ──────────────────────────┐
│  单窗口生命周期 · IPC 总线（safeHandle 包装）· 会话持久化                          │
│  子进程管理：CloakBrowser / Camoufox / OpenClaw Node 桥                          │
│  本地控制桥 control-bridge.cjs（127.0.0.1:17650，默认关闭，供外部 Agent / MCP）     │
├──────────────────────────────────────────────────────────────────────────────┤
│  预加载 preload/app.cjs（contextBridge → window.electron，安全 IPC + LLM 代理）   │
│  预加载 preload/webview.cjs（注入招聘平台页面：采集 + 回传 + 真实键盘输入）          │
│  预加载 preload/platform-adapters.cjs（多平台 DOM 适配表，纯数据 + 纯函数）         │
├──────────────────────────────────────────────────────────────────────────────┤
│  渲染进程 src/（ESM）：React SPA + antd，window.electron 是唯一与主进程交互的接口   │
└──────────────────────────────────────────────────────────────────────────────┘
```

- **安全基线**：`contextIsolation: true`、`nodeIntegration: false`、`webviewTag: true`
- 所有 IPC handler 统一经 `safeHandle` 包装，未捕获异常写日志后保持原 throw 语义（渲染端 `invoke` reject 行为不变）

## 三、IPC 总线（白名单 channel）

| Channel | 用途 |
| --- | --- |
| `jc:app-info` / `jc:window-*` | 应用信息、窗口控制（标题栏按钮） |
| `jc:open-external` | 用系统浏览器打开外部链接 |
| `jc:read-doc` | 读取「使用前必读」文档（首页阅读入口；源 `resources/docs/`，开发与打包一致） |
| `jc:fetch-url` | 主进程代理跨域 fetch（城市编码表） |
| `jc:boss-login` | 检查各平台在「内置浏览器（工作台）」会话中的登录态（BOSS 读 wt2 cookie，返回 platforms 映射） |
| `jc:boss-logout` | 退出指定平台的内置浏览器会话登录态 |
| `jc:webview-input` | webview 真实键盘输入（CDP 等价） |
| `jc:camoufox-*` | Camoufox Python 桥（status / search / send / chat / chatWatch / login / logout / restart，按平台分发到 `camoufox/platforms/*`；`chatWatch` = 常驻 AI 跟聊会话监听，仅 BOSS） |
| `jc:cloak-*` | CloakBrowser 隐身浏览器（启动 / 标签 / 输入 / health 健康检查，进程断开自动重启） |
| `jc:bridge-control` | OpenClaw Node 桥启停 |
| `jc:autostart-*` | 开机自启动（Windows 登录项 get / set） |
| `jc:backup-*` | 本地备份（dir-get / dir-set / dir-pick / write / read / delete） |
| `jc:clipboard-write` | 剪贴板写入（查看网页源码复制） |
| `jc:save-pdf` | 定制简历 A4 打印成 PDF 并保存 |

> **外部 Agent 通道不走 IPC**：它由主进程另起一个只监听回环的 HTTP 控制桥（`GET /health` 免令牌；`GET /state` 实时快照；`POST /action` 白名单动作），令牌写入 `<userData>/control-bridge.json`；动作白名单唯一权威在 `src/lib/controlRuntime.ts`。

## 四、渲染层状态分层

| Store | 内容 | 持久化 |
| --- | --- | --- |
| `useAppStore` | 运行时状态：主题、活动路由、桥状态、BOSS / 平台登录态、引擎状态 | 否（每次启动重置） |
| `useDataStore` | 业务数据：岗位 / 任务 / 日志 / 画像 | 是（localStorage，带版本号重置） |
| `useSettingsStore` | 用户配置：LLM 密钥、过滤规则、招呼语、引擎模式、招聘平台（启用 / 优先级 / 每日投递目标） | 是（设置页可导出 / 导入） |
| `useScheduleStore` | 定时任务条目（动作 / 时刻 / 星期 / 目标平台 / 单轮上限）+ 采集请求 | 是（`-schedule` 键，本地备份覆盖） |

## 五、目录结构

```
Boss-claw/
├── desktop-app/               当前主应用（Electron + React，v2.5.7）
│   ├── electron/
│   │   ├── main.cjs           主进程：单窗口 + webview + IPC + 子进程管理 + 备份目录/开机自启
│   │   ├── control-bridge.cjs 本地控制桥（外部 Agent / MCP 用，127.0.0.1:17650，默认关闭）
│   │   ├── preload/
│   │   │   ├── app.cjs        主窗口安全接口（contextBridge）
│   │   │   ├── webview.cjs    内置浏览器 guest 页采集 + 回传 + 真实输入 + 非 BOSS 详情 JD 补齐（选择器全部取自适配表）
│   │   │   └── platform-adapters.cjs  多平台 DOM 适配表（纯数据 + 纯函数，零 DOM 依赖，可 require 单测）
│   │   └── cloakbrowser/
│   │       ├── launcher.cjs   CloakBrowser 生命周期（启动/标签/CDP输入）
│   │       └── cloakPreload.cjs
│   ├── bridge/                OpenClaw Node 桥接后端（server.cjs + config.json）
│   ├── camoufox/
│   │   ├── camoufox_server.py 多平台调度基座（BOSS 采集/投递保留既有链路 + `/chat-watch` 常驻 AI 跟聊会话监听）
│   │   └── platforms/         models.py / capabilities.py（能力矩阵）/ base.py（三段骨架唯一实现）/ registry.py / progress.py（词级断点续采）/ filters.py（条件码值映射唯一权威）/ common.py + 各平台差异声明（搜索 URL 附加 / 投递 / 登录）
│   ├── skills/                AI 技能库（SKILL.md 7 项：resume-profile / job-analysis / greetings / tailor-cv / jd-reading / great-resume / job-match）
│   ├── src/
│   │   ├── main.tsx / App.tsx / theme.ts / index.css
│   │   ├── store/             useAppStore / useDataStore / useSettingsStore / useScheduleStore
│   │   ├── lib/               storage / electronApi / bridgeClient / controlRuntime / localBackup / scheduler / bossclaw/*（platforms 平台注册与能力矩阵 / platformUrls 各平台搜索 URL 构造 / matching / fitLevel / profile / greetings / schoolTier / jobMatch / jobExpiry 岗位过期判定 / jobAssistant / jdCleaner / docParser 旧版 .doc 解析 / skills / agentAnswer / statsAggregate / interviewMode 等）
│   │   ├── components/        TitleBar / Sidebar / StatusBar / BrowserView / MarkdownView / feedback
│   │   └── pages/             Home / Workbench / Resume / Directions / Tasks / ScheduleTasks / Stats / Assistant / OpenClaw / AutoChat / Settings
│   ├── resources/             应用图标 + docs（「使用前必读」随包文档，extraResources）
│   └── package.json           依赖与 scripts + electron-builder 打包目标
├── mcp/bossclaw-mcp/            外部 Agent 通道：零依赖 stdio MCP（9 工具 / 3 组，详见本文「七」）
├── docs/                        **本地内部文档，未随仓库分发**（`.gitignore` 忽略）
├── start-bossclaw.cmd         Windows 一键启动脚本（默认开启控制桥，`--dev` / `--visible` / `--no-agent`）
├── install-deps.cmd           依赖一键安装脚本
├── ATTRIBUTION.md / NOTICE    署名与 Apache-2.0 通知
└── LICENSE                    Apache License 2.0
```

## 六、常用命令（在 `desktop-app/` 下执行）

```bash
npm install                # 安装依赖

npm run dev                # 启动 Vite dev server（默认 5173）
npm run dev:electron       # 构建 renderer 并以 Electron 打开
npm start                  # 仅启动 Electron（需先 build 或 dev 服务在跑）

npm run typecheck          # 仅类型检查（不打包）
npm run build              # 类型检查 + Vite 构建到 dist/
npm run verify             # typecheck + build 组合

npm run package            # 构建并打包 Windows NSIS 安装包 + 绿色便携版
npm run package:portable   # 仅打包绿色便携版
npm run package:dir        # 仅生成解压目录（便于本地试运行）
npm run package:mac        # 打包 macOS dmg + zip（只能在 macOS 上执行）
npm run package:linux      # 打包 Linux AppImage + deb
npm run package:all        # 打包 Windows + Linux
```

### 环境变量

| 变量 | 作用 |
| --- | --- |
| `BOSSCLAW_DEBUG=1` | 写入 `userData/bossclaw-debug.log` 并启用白屏诊断日志 |
| `BOSSCLAW_CONTROL=1` | 开启本地控制桥（等价命令行 `--control-bridge`；`BOSSCLAW_CONTROL=0` 显式关闭优先） |
| `BOSSCLAW_CONTROL_PORT` | 覆盖控制桥默认端口 17650（被占用时自动 +1…+9） |
| `ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/` | 国内网络加速 Electron 二进制下载 |
| `CLOAKBROWSER_BINARY_PATH` | 离线 / 受限环境下指向本地 CloakBrowser 二进制 |

### 打包产出（`npm run package` → `release/`）

```
release/
├── BossClaw-2.5.7-x64.exe        # Windows NSIS 安装包（推荐发行，最新 v2.5.7）
├── BossClaw-2.5.7-portable.exe   # Windows 绿色便携版（无需安装、解压即用）
└── win-unpacked/                 # 解压目录（可手工分发）
```

`npm run package:linux` 按 `build.linux.target` 产出 AppImage + deb；macOS 的 dmg / zip 受 electron-builder 限制只能在 macOS 上执行 `npm run package:mac` 构建。**Linux / macOS 产物目前仍停留在 v2.5.3**（`BossClaw-2.5.3-x64.tar.gz` 内含该版本的 `build-mac.sh` 源码打包脚本，`main` 分支已不再产出该档案），需要新版本可在对应系统上从源码自行打包。

## 七、Agent 操作通道（外部 Agent → MCP → 应用）

外部 Agent（MCP 客户端）通过仓库 `mcp/bossclaw-mcp`（零依赖标准 stdio）操作**已安装 / 正在运行的 BossClaw**：读实时状态、驱动白名单动作、截图，并在应用未配置 API Key 时**代答应用内的 AI 调用**。应用侧对应 `electron/control-bridge.cjs` + `src/lib/controlRuntime.ts`。

- **工具分组（9 个 / 3 组）**：
  - `runtime`（运行控制 3）：`bossclaw_app_start`（默认已装打包版，自动带 `--control-bridge`）/ `bossclaw_app_stop` / `bossclaw_app_status`
  - `control`（应用控制 2，需控制桥）：`bossclaw_app_state`（内存实时状态，支持 `path` 裁剪）/ `bossclaw_app_action`（白名单动作 + `screenshot`）
  - `agent`（agent 代答 4，需控制桥）：`bossclaw_agent_tasks`（**领取即心跳**）/ `bossclaw_agent_submit` / `bossclaw_agent_cancel` / `bossclaw_agent_send`（**仅「全自动」模式下可用**的发送类能力，见下）
- **控制桥默认关闭**：仅经 `BOSSCLAW_CONTROL=1` 或 `--control-bridge` 显式开启（显式关闭优先，`--no-control-bridge` / `--no-agent`；仓库根 `start-bossclaw.cmd` 启动默认开启）；仅监听 `127.0.0.1`，除 `/health` 外全部要求 `x-bossclaw-token`（随机生成，写 `userData/control-bridge.json`）；动作白名单唯一权威实现于 `src/lib/controlRuntime.ts`。
- **发送类能力默认不开放**：`deliveryDraft` 只开沟通窗 + 预填草稿（**不发送**）；`deliverySendNow` 仅在用户于应用内开启全自动（`config.executionMode === 'auto'`）后生效，且必须复用应用自带安全投递引擎（招呼语非空 / 外部网申跳过 / 文字气泡确认 / 风控码立即停止交人工）。人工确认（`review`）模式下 Agent 只能草拟、不得自动发送。
- **安全侧配置不可经控制桥改写（`controlRuntime.ts::CONFIG_DENY`）**：`model` / `pausedUntil` / `platforms` / `executionMode`，以及安全侧配置 `activeHours`（活跃时段）/ `batchRest`（批次休息）/ `requireSingleJobValidation` / `singleJobValidationCompletedAt`（首条验收）/ `maxDailySent` / `dailyTarget` 一律拒绝写入 —— 防 agent「关掉作息节奏 / 预置首条验收」绕过账号级护栏（对应审查 H-1 / C-1）；`uiClick` / `uiType` / `uiSubmit` 强制显式 `scope` 且拦截 app 作用域高危控件（H-2），浏览器导航仅限招聘平台白名单（M-35）。**本地桥（OpenClaw）**访问令牌同为**运行时随机生成**（`~/.bossclaw/bridge-token`，仅本机可读、`config.json` 不含硬编码令牌），并叠加 Origin / Host 白名单与常量时间比较（C-2 / L-4）。
- **agent 代答（应用未配置 API Key 时）**：应用把「完整提示词 + 用途 + 是否要 JSON」放进本地待答队列并等待，外部 Agent 用自有模型作答后回填，应用按与真实模型调用**相同口径**解析并继续自身校验链；离线 / 超时（30~240s）/ 主动取消则回落应用内本地规则。
  - **在线判定靠心跳**：只认最近 **90s** 内有过 `bossclaw_agent_tasks` 调用（应用无法主动调用 stdio MCP）；首次任务只在心跳有效时入队。
  - **只搬运「提示词 ↔ 生成文本」**：回填内容仍要过事实与口吻、校名披露、招呼语长度截断等校验，不合规照样被本地规则替换 —— 这是预期行为。
  - 用户配置了 API Key 即直连自己的模型，不走代答；代答统计见 `bossclaw_app_state` 的 `agentAnswer` 字段。
- **严禁**经控制桥绕过验证码或速率限制、修改 `SAFETY_LIMITS`、抬高每日上限，或代替用户触发发送 / 投递。
- **状态口径**：读走运行中应用的内存快照（只读）；写一律经控制桥直达应用，**绝不直接改写备份快照文件**。
- **验证**：`cd mcp/bossclaw-mcp && node test/selftest.mjs`（协议 + 工具自检，无需应用运行）；`node test/bridge-e2e.mjs`（起隔离实例全链路 + 清理）。

## 八、可选依赖安装

**隐身引擎（Camoufox / Playwright）**——需 Python 3.10+：

```bash
cd desktop-app/camoufox
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m camoufox fetch   # 必装：下载 Camoufox 原生内核(~150MB)；本地 Chrome/Edge 不可复用，不装则引擎不可用
```

**CloakBrowser**——首次启用「隐身浏览器」时自动下载 ~200MB 隐身 Chromium 到 `~/.cloakbrowser/` 并校验 Ed25519 签名；离线环境可用 `CLOAKBROWSER_BINARY_PATH` 指向本地二进制。

## 九、开发注意事项

- 涉及业务逻辑改动时，请优先回查仓库 [`README.md`](https://github.com/YanQuan-dozzy/Boss-Claw) 与 [功能指南](./User-Guide) 的既定口径，并对照参考实现 `job-claw-main`（`task-state` / `job-priority` / `conversation-identity` / 采集逻辑），**禁止凭空重写**。
- 修改 `electron/preload/webview.cjs` 等主进程 / preload 文件后，**必须重启 Electron** 才能生效（HMR 不覆盖 preload）。
- 业务逻辑对齐参考项目 `job-claw-main` 的采集与投递口径（`task-state` / `job-priority` / `conversation-identity`）。
- 多平台口径：平台元数据、投递语义（chat / App 招呼自动发送 / 简历投递）、外部网申文案、每日上限与优先级统一在 `src/lib/bossclaw/platforms.ts` 收口；新增平台只需扩展该注册层 + `camoufox/platforms/` 平台差异声明，渲染层组件（PlatformChip 等）自动跟随。
- **能力矩阵双源同口径**：`camoufox/platforms/capabilities.py::PLATFORM_CAPABILITIES` ↔ `platforms.ts` 的 `PlatformMeta.capabilities`，**改动必须两处同步**；业务判定一律走 `platformSupports()`，**禁止硬编码 `platform === 'boss'`**；能力表只声明代码事实、不得虚报。
- **采集层分层**：`camoufox/platforms/` 的搜索 / 投递 / 登录三段骨架唯一实现在 `base.py`；各平台文件只写「差异声明」（URL 构造、接口解析、DOM 选择器、按钮定位与确认）。断点续采**只做词级**（`(platform, city, keyword)`，TTL 24h，存 `~/.bossclaw/collection-progress.json`）——**页级断点禁止加回**（整批返回架构下会静默丢岗位），命中风控 `clear_combo` 后重头采，宁重复不遗漏。
- **采集故障范围唯一权威 = `platforms.ts::collectFaultScope()`**：平台级（31 未登录 / 4xx·5xx）→ 后续平台继续；队列级（32·35·36 / 37·38 / **未知码 fail-safe**）→ 整批中止交人工。所有采集循环遇 `'abort'` 必须 break。
- **内置浏览器多平台**：平台 DOM 差异唯一权威 = `electron/preload/platform-adapters.cjs`（零 DOM 依赖，**必须保持可 `require` 单测**），`webview.cjs` 禁再内联平台选择器；BOSS 是唯一「列表内联详情」形态，非 BOSS 只做**列表级**采集，其详情 JD 由 `webview.cjs::enrichJobDetail()` 按能力表 `PLATFORM_DETAIL_API_FILL` 调**平台同源**通道补齐（智联 = 详情 JSON 接口、猎聘 = 同源 SSR 详情页 HTML；前程无忧暂无），**与是否安装 Camoufox 无关**；护栏：单次上限 300 条 / 连败 4 次熔断 / 失败保留卡片文本不丢岗位。且 `visual-collect` / `collect-control` **必须全平台注册**（漏注册 → 界面静默卡到 15 分钟兜底超时）。
- **选择器口径铁律**：`[class*=...]` 属性子串匹配**区分大小写**；站点使用 CSS Modules 时类名常是驼峰语义名（如 `jobCardPcContainer` / `jobTitleBox`），写成连字符形式会 0 命中。**卡片选择器与「卡片容器归一」选择器必须同时改** —— 归一失配时 `closest()` 会越过卡片吸到外层容器，把整页 N 张卡**塌成 1 条候选**（不报错、类型检查照过）。这类故障用**离线 DOM 样本** + 纯函数单测复现，不要靠真实浏览器反复试（风控页会直接跳 about:blank）。jobId 提取统一走 `platform-adapters.cjs::jobIdFromUrl()`。
- **工作台投递通道分派**：`Workbench.runNext` 只做「选岗位 + 预检 + 分派」，三条通道各自持有投递锁 —— ① 非 BOSS DOM（猎聘 / 智联 / 前程无忧，经 `platformApply()`）；② Camoufox（仅 BOSS，需在设置页开启「优先走隐身通道」）；③ BOSS DOM（默认）。非 BOSS 平台每日配额由「自动沟通」引擎按平台核算，工作台通道只做 BOSS 配额预检。**猎聘投递口径（v2.5.7）**：点「聊一聊」→ 校验草稿 / 会话未变 → **真实输入本岗位招呼语** → 发送 → 经只读模块 `electron/preload/liepin-im.cjs` 读取 IM 状态、确认**新增本人文字消息**才计成功（仅会话打开不计成功），webview（preload）与 Camoufox（Python）两通道同源。
- **内置浏览器真实性（`stealth.cjs` + `TARGET_PROFILE`）**：`<webview>` 的 preload / `session.setPreloads` 都跑在隔离世界、改不了主世界 `navigator`，故反检测补丁以**源码字符串**导出、由主进程 `executeJavaScript` 注入主世界（`did-start-loading` + `dom-ready` 双时机 + 幂等守卫），可用 `BOSCLAW_STEALTH`（`off` / `only=a,b` / `skip=a,b`）单项开关；**一份 `TARGET_PROFILE` 同时驱动 `setUserAgent` / `webRequest.onBeforeSendHeaders` / 主世界补丁三处**（禁止各写一份，否则产生「JS 说一套、请求头说另一套」的新矛盾）；内置 11 类指纹自检探针 + 不变量断言，**改补丁后必跑**。内核升级 Electron 31 → 42（Chromium 126 → 148）后 UA / UA-CH 由内核真实产生，补丁从「伪造版本」退化为「只补真实缺口」；两处 API 适配：`console-message` 首参改对象（统一 `parseConsoleMessage()`）、`session.setPreloads` 弃用改 `registerPreloadScript`。
- **输入通道收口与作息节奏**：BOSS 聊天链路改**真实事件优先 + 人类化鼠标轨迹**（把 `isTrusted:false` 的 `el.click()` / `dispatchEvent` 迁往真事件通道）；作息节奏唯一权威在 `src/lib/bossclaw/activityWindow.ts`（**活跃时段**默认 8:00–23:00 带 ±25 分钟每日抖动、**批次休息**默认每 15 个岗位休息 8–15 分钟），工作台与自动沟通两个引擎**同口径**，仅约束作业时间、**不改变**既有速率上限与安全不变量。
- **工作台岗位「定制简历」**：`tailorJob.ts`（单岗位） / `tailorBatch.ts`（批量 / 迭代） + `TailorResultView` / `pages/JobAssistant.tsx`；主进程 `resume-pdf-batch.cjs` **独占写盘防竞态**（`wx` 打开 + 同名自动编号），草稿异常保留待人工核对；配套 `test:tailor-job` / `test:tailor-batch` / `test:tailor-iteration` 三支回归。
- **AI 跟聊监听**（BOSS 专属）：Camoufox `/chat-watch` 用**单一常驻浏览器**停在 BOSS 会话页（`start` / `scan` / `open` / `send` / `stop`）；渲染层监听循环 2 分钟一轮、每轮 ≤6 会话、两次回复最小间隔 20s，与批量投递**共用 pacer 与冷却不变量**（批量投递运行时本轮监听让路）；HR 明确拒绝即收口该会话；回复只记 `replySentAt`，**不改 `sentAt`、不计入每日投递上限**。
- **本地确定性规则模块**：`interviewMode.ts`（面试方式筛选，未披露 = 合格不误杀）、`jobExpiry.ts`（岗位过期判定：**仅当 JD 显式写出**截止日期时判定，无信号一律放行；新增硬约束必须**追加在规则数组末尾**，因为上层只取前 2 条生成拦截文案）、`schoolTier.ts`（校名披露，仅 985/211 写校名；只约束求职信）、`targetLocations.ts` + `targetLocationSync.ts`（设置页目标城市 ↔ 画像 `hardConstraints.locations` 同源）、`safety.ts`（`MAX_SAFE_DAILY=150`，**agent 不得修改**）。
- **AI 调用与代答**：新增 AI 调用必须走 `llm.ts` 的 `callModel` / `cachedCallModel`；未配置 API Key 时的分支由 `agentAnswer.ts` 统一管辖（队列 / 心跳 / 超时 / 取消 / 统计），**只搬提示词与生成文本**，不得借该通道开放发送或投递能力。
- 每日投递上限按平台独立计数（`platforms[k].dailyTarget`，0=不限，受平台侧上限与 `SAFETY_LIMITS.MAX_SAFE_DAILY` 收窄）；定时任务条目支持 `platforms?` / `limitPerRun?`（见 `useScheduleStore` / `scheduler.ts`），旧 `config.batchDelivery` 启动时一次性迁移为三条限量定时任务。
- AI 技能层：技能开关 / 指令变化 → messages 变化 → AI 缓存 key 自动失效；自定义技能存 `userData/skills`（内置 `appPath/skills` 只读），IPC 白名单校验防路径穿越。
- **AI JSON 输出统一管线**（`src/lib/bossclaw/llm.ts`，对齐 DeepSeek JSON Output 官方口径：`response_format` + prompt 含 `json` 字样与输出样例 + 合理 `max_tokens` 防截断 + 空 `content` 兜底）：
  - **请求侧**：JSON 模式统一 `response_format={'type':'json_object'}`（网关不支持该参数时自动降级重发）；DeepSeek 端点显式 `thinking:{type:'disabled'}`；`max_tokens` 经 `effectiveMaxTokens()` 兜底（JSON 模式 ≥2000、封顶 8192）；prompt 缺 `json` 字样时自动补最小合规提示，并统一把「JSON 输出契约」追加到 system **末尾**（幂等，已合规不改动 messages）。
  - **提示词侧**：每个 JSON 调用点必须给出**填充版输出样例**（`prompts.ts` 画像/精简画像/岗位分析、`jobAssistant.ts` 定制草稿与 Reviewer、`directionDetailAI`、`directionKeywordsAI`），样例只示意字段格式，内容仍须来自真实事实。
  - **恢复侧**：`extractJson` 先做确定性修复（BOM/零宽字符 / ```json 围栏 / 尾逗号 / 缺右括号 / 字符串内裸控制字符 / 前后缀说明文字 / 尾部残留）；仍失败才用一次**带原始 schema** 的二次 AI 补齐（结果标 `_repaired`）；`finish_reason=length` 时抬升 `max_tokens` 重试一次（截断内容不做宽松截尾修复，避免拿到字段缺失的半截对象），空 `content` 追加纠偏提示重试一次。
  - **失败口径**：重试与补齐次数均有界（各 1 次）；最终失败抛 `AIError`（`AI_EMPTY` / `AI_TRUNCATED` / `AI_INVALID_JSON`），由上层走本地规则兜底，绝不静默返回半截结果。
- **新增 AI 调用必须走 `llm.ts` 的 `callModel` / `cachedCallModel`**（禁止自建 fetch 或自写 JSON 解析），并自带输出样例。
- 开发模式下 Electron 加载 `http://localhost:5173`；生产模式加载 `dist/index.html`。
- 打包前建议先 `npm run verify`（类型检查 + 构建），再 `npm run package`。
