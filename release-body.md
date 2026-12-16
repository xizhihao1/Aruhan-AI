# Aruhan v2.1.47

**Release date / 发布日期：2026-12-16** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.47/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.47)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Setup-2.1.47-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-amd64-2.1.47-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Setup-2.1.47-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-CLI-Setup-2.1.47-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Desktop-Setup-2.1.47-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Factory-Setup-2.1.47-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-windows-amd64-2.1.47-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-windows-arm64-2.1.47-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-darwin-amd64-2.1.47-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-darwin-arm64-2.1.47-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-amd64-2.1.47-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-arm64-2.1.47-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.47 在全部客户端加入国内版授权网关与付费墙体验，默认免费体验期改为
10 天，并纳入 2.1.46 之后的 Desktop 自动续跑分组、启动/关闭性能优化与
Peer 注册表等工作。

### 授权与付费墙

- **默认免费体验期 10 天**：发布构建注入从用户首次运行起算的 10 天试用期，
  使用加密的 `trial.json` + 锚点防重置；CLI、TUI、daemon/Desktop 与 VS Code
  均显示本地化到期提示。特殊测试构建仍可通过 `-TrialDays 0` 关闭限制。
- **国内版授权网关**：CLI、TUI、daemon、Desktop、VS Code 和 Factory API 网关
  接入 Ed25519 签名租约校验；授权服务不可达时保留本地试用回退。
  `aruhan entitlement status|refresh|plans|buy|order` 提供命令行授权流程；
  只读维护命令 `sbom`/`licenses` 继续豁免。
- **套餐与购买流程**：授权服务与各端付费墙提供周付、月付、季付、年付与永久
  买断套餐；仅对受支持的 `alipays`/图片链接展示支付宝二维码。
- **各端付费墙体验**：
  - CLI/TUI：交互式套餐选择、二维码/链接展示、剪贴板复制、轮询支付结果并自动
    解锁继续启动。
  - Desktop：付费弹窗可关闭并保留常驻重开入口，每 30 秒复查状态；SSE 转发
    daemon 的早期 `-32010` 错误并清理卡住的思考状态。
  - VS Code：状态栏“使用授权已到期”入口与命令、付费 Webview 面板（套餐/
    二维码/订单轮询），缓存即时打开（面板约 0.1 秒出现，不再等待授权服务）；
    欠费时在聊天框发送消息会直接弹出付费面板，不再只显示通用错误。
  - Factory 控制台：402 付费响应展示二维码与本地化套餐名。
- **授权服务运维**：增加按设备/按 IP 限流、周付/季付套餐配置，并更新无服务器
  部署与试用文档；其余配置与文档默认值统一为 10 天。

### Desktop、客户端与运行时

- 同一任务的自动继续轮次合并为单张回合卡片，带续跑分隔线和唯一的复制/重新
  生成操作栏；历史与跨端镜像折叠相邻续跑分段。
- 验收投影按真实领域信号门控：通用/续跑回合不再默认落到 `comms`，移除未实现
  的 comms `elements` 标准，并减少结果卡片噪音。
- 任务级“自动续跑”开关改名为 **“子代理续跑”**（英文 Subagent follow-up），
  避免与引擎回合内的续跑分隔线混淆；行为和默认关闭状态不变。
- Peer 会话开放远程任务注册表，并加固 inbox/自动回合处理。
- **启动与关闭性能**：Desktop 诊断日志不再在全局锁内逐行 fsync；审计日志改为
  尾读最后一条 hash；codemapper 统计与提示刷新移出启动同步路径；daemon RPC
  关闭改为等待 codemapper 关闭/WAL checkpoint 的统一清理链，消除桌面重启后
  反复出现的分钟级后台 `quick_check`。

### 模型目录更新

- **国内版（仅国内供应商）**：按各厂商官网模型文档核对更新——GLM-5.3 → GLM-5.4，
  商汤 SenseNova 6.8 Flash → 6.9 Flash（官方公告 6.8 Flash 将于 2026-12-28 下线），
  豆包 Seed 2.1 Turbo（260628）→ Seed 2.2 Turbo（261215），MiniMax M3 → M4，
  Step 5 Preview → 正式版 Step 5（最大输出 64K）。移除已归入旧版的 Qwen3.8 Max
  与旧快照 Doubao 2.1 Pro 260628；DeepSeek、Qwen4 Max/Qwen3.8 Flash、Kimi
  K3.1/K3、GLM-5.3 Flash/FlashX、SenseNova 6.8 Flash Lite 均在官网当前列表中，保留。
- **国际版（仅国际供应商）**：OpenAI GPT-6.2 Astra 更新为 GPT-6.3 Astra，移除
  已弃用的 Gemini 4 Argon 及 OpenRouter 中过时的 `gpt-6.2-astra-pro`/Argon 条目；
  Anthropic、xAI、Groq、Ollama 现有条目均仍在官网当前列表，保持不变。
- 未新增供应商或额外模型位，国内版与国际版目录保持严格隔离。目录版本升至 19，
  并在退役表登记被替换条目，存量用户目录自动升级；Desktop 兜底预设、国际版默认
  模型、引擎兜底表与计费价格表同步对齐。

### 验证

- 通过 Go 测试：授权/租约校验、Factory API 授权、codemapper、审计尾读、
  engine、daemon 流结果快照及相关 `cmd/aruhan` 包；Desktop 真实 daemon 集成
  测试通过。
- VS Code 扩展 `npm run build`、`npm run lint` 通过。使用重新构建的 CN 版
  daemon 在真实 VS Code 测试实例验证：点击状态栏约 99ms 弹出面板（内容
  ~106ms，修复前 ~2.97s）；欠费聊天输入约 151ms 弹出付费面板；刷新按钮可
  重绘面板；周付购买创建未支付测试订单并展示支付宝二维码（约 0.66s）。未调用
  付费模型、未完成真实支付。
- 模型目录按各厂商官网模型页/官方模型列表核对；provider、engine、billing、
  edition、query、session、factory 及 `cmd/aruhan` 定向测试通过。
- CN 与 INTL 均以 `-TrialDays 10` 构建；校验和见
  `v2.1.47-SHA256SUMS.txt` 与 `v2.1.47-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权以服务端租约校验为准。
- 本次验证未执行真实支付结算，仅验证下单、二维码展示与轮询。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Setup-2.1.47-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-amd64-2.1.47-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Setup-2.1.47-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-CLI-Setup-2.1.47-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Aruhan-Desktop-Setup-2.1.47-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/Factory-Setup-2.1.47-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-windows-amd64-2.1.47-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-windows-arm64-2.1.47-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-darwin-amd64-2.1.47-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-darwin-arm64-2.1.47-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-amd64-2.1.47-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-linux-arm64-2.1.47-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.47/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.47 adds the CN entitlement gate and paywall experience across every
surface, sets the default free trial to 10 days, and bundles the Desktop
auto-continue grouping, startup/shutdown performance, and peer registry work
from the 2.1.46 line.

### Licensing and paywall

- **10-day default free trial**: release builds inject a 10-day trial counted
  from the user's first run, with encrypted `trial.json` + anchor protection
  and localized expiry messages across CLI, TUI, daemon/Desktop and VS Code.
  `-TrialDays 0` still disables the limit for special builds.
- **CN entitlement gate**: signed Ed25519 lease checks are active across CLI,
  TUI, daemon, Desktop, VS Code and the Factory API gate; offline/local-trial
  fallback remains available when the license service cannot be reached.
  `aruhan entitlement status|refresh|plans|buy|order` provides the CLI
  workflow; read-only `sbom`/`licenses` maintenance commands stay exempt.
- **Plans and purchase flow**: weekly, monthly, quarterly, yearly and lifetime
  plans are exposed by the license server and client paywalls; Alipay QR
  images are shown only for supported `alipays`/image links.
- **Paywall UX on every surface**:
  - CLI/TUI: interactive plan picker with QR/link display, clipboard copy,
    polling and automatic unlock continuation.
  - Desktop: dismissible paywall modal with a persistent reopen button,
    30-second status recheck, and early daemon `-32010` errors forwarded
    through SSE while clearing stalled thinking state.
  - VS Code: `使用授权已到期` status-bar entry and command, a webview paywall
    panel with plans/QR/order polling, cached instant open (panel visible in
    about 0.1s instead of waiting on the license server), and blocked chat
    sends now open the paywall instead of only showing a generic error.
  - Factory console: QR image display and localized plan names in the 402
    paywall response.
- **License server operations**: per-device/per-IP rate limits, weekly and
  quarterly plan configuration, and updated serverless deployment and trial
  documentation. Remaining config and docs defaults were aligned to 10 days.

### Desktop, clients and runtime

- Auto-continued rounds of one task are grouped into a single turn card with
  a continuation divider and one copy/regenerate action bar; history and
  cross-client mirror collapse adjacent continuation segments.
- Acceptance projection is gated to real domain signals; generic/continuation
  turns no longer default to `comms`, the unimplemented comms `elements`
  criterion is removed, and outcome-card noise is reduced.
- The task-level background-agent chip is renamed to **Subagent follow-up**
  (`子代理续跑`) so it is not confused with the engine's in-turn continuation
  divider; behavior and default-off state are unchanged.
- Peer sessions expose a remote task registry and harden inbox/auto-turn
  handling.
- **Startup and shutdown performance**: Desktop diagnostic logging no longer
  fsyncs every line under a global lock; the audit logger tail-reads only the
  last hash; codemapper statistics/hint refresh runs off the startup path;
  daemon RPC shutdown waits for codemapper close/WAL checkpoint and uses the
  shared cleanup chain, removing the repeated multi-minute background
  `quick_check` after desktop restarts.

### Model catalog refresh

- **CN edition (domestic providers only)**: refreshed against each vendor's
  official model documentation — GLM-5.3 → GLM-5.4, SenseNova 6.8 Flash →
  6.9 Flash (the official migration notice retires 6.8 Flash on 2026-12-28),
  Doubao Seed 2.1 Turbo (260628) → Seed 2.2 Turbo (261215), MiniMax M3 → M4,
  and Step 5 Preview → Step 5 (64K max output). Removed the legacy Qwen3.8 Max
  and old Doubao 2.1 Pro 260628 entries; DeepSeek, Qwen4 Max/Qwen3.8 Flash,
  Kimi K3.1/K3, GLM-5.3 Flash/FlashX and SenseNova 6.8 Flash Lite remain as
  officially current entries.
- **INTL edition (international providers only)**: refreshed OpenAI GPT-6.2
  Astra → GPT-6.3 Astra and removed the deprecated Gemini 4 Argon plus stale
  OpenRouter `gpt-6.2-astra-pro`/Argon entries. Anthropic, xAI, Groq and
  Ollama entries were already current on official lists and were kept.
- No new providers or extra model slots were added; the CN and INTL catalogs
  remain strictly separated. Catalog version bumped to 19 with retired-model
  tombstones so existing user catalogs upgrade automatically; desktop fallback
  presets, default INTL model, engine fallback tables and pricing entries were
  aligned accordingly.

### Validation

- Go unit tests passed for entitlement/lease verification, Factory API
  entitlement, codemapper, audit tail reading, engine, daemon stream result
  snapshots and related `cmd/aruhan` packages; desktop real-daemon integration
  test passed.
- VS Code extension `npm run build` and `npm run lint` passed. A real VS Code
  fixture with the rebuilt CN daemon verified: status-bar click opened the
  paywall panel in ~99ms (~106ms to rendered content, previously ~2.97s);
  blocked chat input opened the paywall in ~151ms; refresh re-rendered the
  panel; weekly purchase created an unpaid test order and displayed the Alipay
  QR (~0.66s). No paid model call or real payment was performed.
- Model catalog changes were checked against official vendor model pages/API
  model lists; Go tests for provider, engine, billing, edition, query, session,
  factory and targeted `cmd/aruhan` packages passed.
- CN and INTL editions were built with `-TrialDays 10`; checksums in
  `v2.1.47-SHA256SUMS.txt` and `v2.1.47-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.
- The live payment settlement step was not exercised in this validation; only
  order creation, QR display and polling were verified.

</details>
