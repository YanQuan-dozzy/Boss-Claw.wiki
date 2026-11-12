# 快速开始

本教程覆盖两种使用方式：

1. **直接使用**：下载安装包，开箱即用（推荐绝大多数用户）
2. **源码构建**：从 GitHub 拉取源码，自行安装依赖并启动（适合开发者 / 想尝鲜新功能的人）

---

## 目录

- [一、环境要求](#一环境要求)
- [二、方式一：下载安装（推荐）](#二方式一下载安装推荐)
- [三、方式二：从源码构建](#三方式二从源码构建)
  - [1. 克隆仓库](#1-克隆仓库)
  - [2. 安装依赖](#2-安装依赖)
  - [3. 启动应用](#3-启动应用)
- [四、首次配置清单](#四首次配置清单)
- [五、首次执行：单条验收（重要）](#五首次执行单条验收重要)
- [六、下一步](#六下一步)

---


## 一、环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11（x64）；Linux（x86_64 主流发行版）；macOS 10.15+（自构建） |
| 内存 / 磁盘 | 常规桌面应用水平（约 1~2 GB 可用内存） |
| Node.js | 仅源码构建需要：20+（推荐 22，`.nvmrc` 已固定） |
| Python | 仅「隐身引擎」可选功能需要：3.10+ |

> 正式安装包覆盖 Windows（NSIS 安装版 + 绿色便携版）与 Linux（AppImage / deb / tar.gz）；macOS 提供源码自构建档案（dmg 只能在 macOS 上构建），详见[架构与开发](./Architecture-and-Development)。

---

## 二、方式一：下载安装（推荐）

1. 打开 [Releases 页面](https://github.com/YanQuan-dozzy/Boss-Claw/releases/latest)，按平台下载：
   - **Windows（最新 v2.6.2）**：`BossClaw-2.6.2-x64.exe`（NSIS 安装包）或 `BossClaw-2.6.2-portable.exe`（绿色便携版）
   - **Linux（最新产物 v2.6.0）**：`BossClaw-2.6.0-x86_64.AppImage`（`chmod +x` 后直接运行）或 `.deb`
   - **macOS（最新产物 v2.6.0）**：`BossClaw-2.6.0-mac.tar.gz` 源码自构建档案
2. Windows 双击安装；Linux 用 `chmod +x` 后运行 AppImage 或 `sudo dpkg -i *.deb`。
3. 首次启动进入「设置」页，按提示填写**求职条件**与 **AI API Key** 即可使用。

> 安装包约几十 MB；仓库同时保留绿色便携版打包能力（见[架构与开发](./Architecture-and-Development)），解压即用、无需安装。
> **Linux / macOS 用户**：v2.6.2 只重建了 Windows 产物，两个系统仍沿用 v2.6.0 资产；需要 v2.6.2 源码时在对应平台执行 `npm run package:linux` / `package:mac`。

### 模拟面试语音资源包（可选）

「模拟面试」的本地朗读 / 语音作答 / 克隆音色依赖四套资源包（共约 900MB），不随安装包分发。可以直接在应用内「设置 → 语音」点安装；国内下载慢或失败时，用下面的 Release 直链下载后离线安装：

| 资源包 | 用途 | 体积 | 下载 |
| --- | --- | --- | --- |
| Kokoro 多语言（朗读，默认） | 题干 / 追问本地朗读，24kHz 多音色 | 359MB | [kokoro-multi-lang-v1_1.tar.gz](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/kokoro-multi-lang-v1_1.tar.gz) |
| MeloTTS 中英（朗读，可选） | 44.1kHz 单女声，可与 Kokoro 并存 | 167MB | [vits-melo-tts-zh_en.tar.bz2](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/vits-melo-tts-zh_en.tar.bz2) |
| SenseVoice 语音识别 | 语音作答的本地转写 | 240MB | [sensevoice-model.int8.onnx](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/sensevoice-model.int8.onnx) · [sensevoice-tokens.txt](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/sensevoice-tokens.txt) |
| ZipVoice 克隆音色 | 3–10 秒参考音频零样本克隆 | 158MB | [zipvoice-clone-int8.tar.gz](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/zipvoice-clone-int8.tar.gz) |
| 校验清单 | 版本 / 体积 / sha256 | 2KB | [speech-packs.json](https://github.com/YanQuan-dozzy/Boss-Claw/releases/download/v2.6.2/speech-packs.json) |

下载后放在同一目录（SenseVoice 的 `.onnx` 与 `tokens.txt` 都要），执行：

```powershell
powershell -ExecutionPolicy Bypass -File .\enable-speech-packs.ps1 -Packs all -SourceDir D:\downloads
```

也可以直接双击根目录 `enable-speech-packs.cmd` 在线安装（自动尝试加速镜像 + 断点续传 + sha256 校验）；装到 `%APPDATA%\BossClaw\speech\models`，与应用内「设置 → 语音」的状态一致。

---

## 三、方式二：从源码构建

> 仓库**不含**任何运行时依赖（`node_modules` / Electron 二进制 / Python 包均需自行下载），首次使用请先准备环境。

### 1. 克隆仓库

```bash
git clone https://github.com/YanQuan-dozzy/Boss-Claw.git
cd Boss-Claw
```

### 2. 安装依赖

**方式 A（推荐，Windows）：一键脚本**

双击仓库根目录的 `install-deps.cmd`，自动完成：

- Node 依赖 + Electron 二进制（国内网络自动重试 npmmirror 镜像）
- 可选：Python 隐身引擎（camoufox + playwright，用于工作台「隐身搜索 / 隐身投递」）

**方式 B（手动）：**

```bash
cd desktop-app
npm install          # 安装依赖（含 Electron 二进制）
```

> **国内网络提示**：
> - `npm install` 失败时加 `--registry=https://registry.npmmirror.com`
> - Electron 二进制下载失败时执行：
>   ```bash
>   set ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ && node node_modules/electron/install.js
>   ```

### 3. 启动应用

**方式一：一键静默启动（推荐日常使用）**

双击仓库根目录的 `start-bossclaw.cmd`：

- 默认走**快速路径**：直接运行 `dist/` 最后一次构建产物（不启 Vite，启动最快）；若检测到源码有改动会自动先重建再启动。
- `start-bossclaw.cmd --dev`：改用 Vite dev server（HMR，适合改代码时）。
- `start-bossclaw.cmd --visible`：保留控制台窗口并输出日志（调试用），可叠加使用，如 `--dev --visible`。
- `start-bossclaw.cmd --no-agent`：不开启本地 Agent 控制桥（默认开启 `--control-bridge`，供外部 Agent / MCP 读取状态与白名单动作）。

**方式二：npm 命令（开发者）**

```bash
cd desktop-app
npm run dev          # 启动 Vite dev server（默认 5173）
npm run dev:electron # 构建 renderer 并以 Electron 打开
```

> 开发模式下 Electron 加载 `http://localhost:5173`（自动扫描 5173-5179），失败则回退 `dist/index.html`；生产模式只加载 `dist/index.html`。

---

## 四、首次配置清单

按以下顺序完成一次完整的初始化：

1. **设置求职条件与 AI**（「设置」页）
   - 填写城市、求职类型、经验、学历、薪资条件
   - 填写自己的 AI API Key（预设 OpenAI / DeepSeek / 通义千问 / 智谱 GLM / 硅基流动 / 火山方舟，或自定义 OpenAI 兼容端点）
   - 点击「测试 AI 连接」并保存
   - 可选：设置「推荐分门槛 / 最低入队分」（默认 75 / 60）与「面试方式筛选」（线上 / 线下 / 不限）
2. **导入简历**（「简历中心」页）
   - 上传 PDF / DOCX / DOC / MD / TXT，本地解析出可编辑原文并核对（旧版 `.doc` 已支持本地解析）
   - 解析失败时提供可操作的降级建议；加密文件或纯图片扫描版建议另存为 `.docx` / `.pdf` 后重新导入
3. **生成并检查职业画像**
   - AI 生成画像后逐项核对个人定位、技能、项目、学历、城市、薪资
   - 删除任何不准确、无证据或夸大的内容，全部字段可编辑并保存
4. **选择投递方向**（「投递方向」页）
   - 勾选准备投递的岗位方向，可修改搜索词、调整优先级、新增自定义方向
   - 系统只为**明确勾选并保存**的方向建立任务
5. **（可选）启用其他招聘平台**（「设置 → 招聘平台」）
   - 只投 BOSS 直聘可跳过本步
   - 需要猎聘 / 智联招聘 / 前程无忧时：勾选启用（至少保留一个平台）→ 调整平台优先级 → 配置各平台每日投递目标
   - 登录：**采集**与**工作台一键投递**用工作台内置浏览器扫码登录即可（内置浏览器无需额外安装）；若要用「**自动沟通**」批量引擎（Camoufox 隐身引擎）投递，需在「自动沟通」页完成对应平台登录
6. **（可选）定制简历**（「定制简历」页）
   - 粘贴目标岗位 JD（或从「已批准 / 已投递岗位」下拉导入），AI 生成定制摘要 / 量化经历 / 突出技能 / 技能缺口 / 定制求职信 / 优化建议，仅引用简历真实事实
   - 岗位下拉**多选**可单岗位带入；选 ≥2 个进入**批量定制**，另支持**迭代生成**与导出 PDF
7. **选择执行模式**（「工作台」页）
   - **人工确认**：AI 完成分析和草稿后，逐条检查、修改、决定是否继续（适合首次使用）
   - **半自动投递**：中栏批准岗位 → 浏览器跳转 → AI 草稿预填沟通框 → **用户点发送**
   - **自动辅助**：按匹配优先级依次投递 `approved_queue` 队列，失败自动暂停交人工核对
   - **自动沟通**：按匹配优先级依次处理队列岗位，真实浏览器打开沟通窗口、输入并发送打招呼语（BOSS 另可开启「**AI 跟聊监听**」，HR 回消息后自动带上下文回复）

> **投递节奏默认已按真人作息约束**：活跃时段默认 8:00–23:00（带每日抖动），另有「批次休息」（每 N 个岗位分钟级长休），非活跃时段自动暂停；可在「自动沟通 → 防封号节奏」调整或关闭，不影响既有速率上限与安全不变量。

> **（可选）练一场面试**（v2.6.0 起随包发布，v2.6.2 已包含；功能尚未完整测试）：侧栏「模拟面试」→ 整段粘贴 JD（或从工作台岗位卡「面试」入口带入）→ 语音或文字作答（语音需先在「设置 → 语音」装语音包，下载慢时见[模拟面试语音资源包](#模拟面试语音资源包可选)）→ 答完一次性出报告（五维加权 + 逐题改进建议）。

---

## 五、首次执行：单条验收（重要）

首次使用半自动 / 自动辅助时，**只处理一个由自己确认的岗位**，并逐项确认：

- 当前打开的是用户选择的岗位
- 当前沟通对象与岗位信息一致
- 沟通文字基于真实简历且内容准确
- 页面中确实出现了完整的已发送文字气泡
- 附件只在用户已配置且发送结果可确认时处理
- 任务状态被正确记录
- 没有出现登录异常、安全验证或账号限制

> **任何一步无法确认，都应立即暂停并查看原因，不要连续重复执行。** 首次成功投递一条后，系统会强制暂停待验收。

---

## 六、下一步

- 逐模块了解用法 → [功能指南](./User-Guide)
- 了解架构与参与开发 → [架构与开发](./Architecture-and-Development)
- 遇到问题先查 → [常见问题](./FAQ)
