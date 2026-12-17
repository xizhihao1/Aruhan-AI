# Aruhan v2.1.48

**Release date / 发布日期：2026-12-17** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.48/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.48)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Setup-2.1.48-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-amd64-2.1.48-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Setup-2.1.48-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-CLI-Setup-2.1.48-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Desktop-Setup-2.1.48-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Factory-Setup-2.1.48-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-windows-amd64-2.1.48-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-windows-arm64-2.1.48-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-darwin-amd64-2.1.48-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-darwin-arm64-2.1.48-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-amd64-2.1.48-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-arm64-2.1.48-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.48 是在 v2.1.47 基础上的试用期迁移修复版本。它解决了从 v2.1.46 及更早
版本升级到“默认免费体验 10 天”构建后，存量用户直接被付费墙拦住的问题。

### 试用期升级修复

- **首次运行锁定试用天数**：加密标记（`trial.json` 与 `trial.json.anchor`）
  现在同时记录首次运行日期和创建标记时生效的试用天数。后续升级到打包默认
  天数不同的构建，不再追溯缩短或延长已有试用期。
- **保留旧版 30 天合同时长**：v2.1.46 及更早版本写入的标记只有首次运行日期，
  按原先 30 天默认值继续计算。例如首次运行于 2026-11-27 的机器，仍可用到
  2026-12-26，2026-12-27 00:00 本地时间到期，而不再被按 10 天误判为
  2026-12-07 已过期。
- **全新安装仍为 10 天**：新数据目录按打包的 10 天默认值从首次运行起算。
- **VS Code 国际版扩展**：独立的 `globalState` 试用记录采用相同规则——首次
  激活时记录试用天数，旧的未记录天数记录按 30 天处理。
- **已付费授权不受影响**：有效签名租约仍优先于本地试用标记；购买后不需要
  删除或改写试用文件。

### 包含 v2.1.47 的更新

- 国内版/国际版模型目录按厂商官网最新列表刷新（仅更新现有供应商与模型位，
  两版严格隔离，目录版本 19；详见 [v2.1.47](v2.1.47.md)）。
- 新安装默认免费体验 10 天，国内版授权网关与 CLI/TUI/Desktop/VS Code 全端
  付费墙体验；VS Code 付费面板即时打开与欠费聊天触发；Desktop 自动续跑分组
  与启动/关闭性能优化。

### 验证

- `go test ./internal/trial ./internal/entitlement` 通过，包含旧版 30 天标记
  在 10 天构建下保持原有到期日、首次运行锁定天数等新增测试。
- VS Code 扩展 `npm run build`、`npm run lint` 通过。
- 使用测试构建验证：空数据目录返回 `allowed: true`；复制本机真实旧标记
  （首次运行 2026-11-27）在修复后同样返回 `allowed: true`（v2.1.47 原二进制
  返回 `blocked: true`）。
- CN 与 INTL 均以 `-TrialDays 10` 重新构建；校验和见
  `v2.1.48-SHA256SUMS.txt` 与 `v2.1.48-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。
- 本次发布未执行真实支付结算，也未调用付费模型。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Setup-2.1.48-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-amd64-2.1.48-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Setup-2.1.48-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-CLI-Setup-2.1.48-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Aruhan-Desktop-Setup-2.1.48-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/Factory-Setup-2.1.48-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-windows-amd64-2.1.48-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-windows-arm64-2.1.48-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-darwin-amd64-2.1.48-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-darwin-arm64-2.1.48-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-amd64-2.1.48-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-linux-arm64-2.1.48-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.48/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.48 is a trial-migration patch release on top of v2.1.47. It fixes
existing installations from v2.1.46 and earlier being sent straight to the
paywall after upgrading to the build whose default free trial is 10 days.

### Trial upgrade fix

- **Trial length is locked at first run**: the encrypted marker
  (`trial.json` + `trial.json.anchor`) now records both the first-run date and
  the trial length in force when that marker was created. A later build with a
  different default no longer retroactively shortens or extends an existing
  trial.
- **Legacy 30-day markers are preserved**: markers written by v2.1.46 and
  earlier only stored the first-run date and are interpreted using the
  previous 30-day default. For example, a first run on 2026-11-27 remains
  valid through 2026-12-26 and expires at 2026-12-27 00:00 local time instead
  of being treated as expired on 2026-12-07.
- **Fresh installs still get 10 days**: a new data directory records the
  packaged 10-day default and starts the trial on first run.
- **INTL VS Code extension** applies the same rule to its independent
  `globalState` trial record: it stores the trial length on first activation
  and treats older records without a stored length as 30 days.
- **Paid licenses are unaffected**: a valid signed lease still takes priority
  over the local trial marker; purchasing does not require deleting or
  rewriting trial files.

### Included from v2.1.47

- CN/INTL model catalogs refreshed from official vendor model lists (existing
  providers and model slots only, editions strictly separated, catalog
  version 19; see [v2.1.47](v2.1.47.md)).
- 10-day default free trial for new installations, CN entitlement gate and
  paywall UX across CLI, TUI, Desktop and VS Code, instant VS Code paywall
  open and blocked-chat trigger, Desktop auto-continue grouping and
  startup/shutdown performance improvements.

### Validation

- `go test ./internal/trial ./internal/entitlement` passed, including new
  tests for legacy 30-day markers on a 10-day build and for the trial length
  being locked at first run.
- VS Code extension `npm run build` and `npm run lint` passed.
- Verified with a test build: an empty data directory returns
  `allowed: true`; copying the actual local legacy markers (first run
  2026-11-27) also returns `allowed: true` after the fix (the v2.1.47 binary
  returned `blocked: true`).
- CN and INTL editions were rebuilt with `-TrialDays 10`; checksums in
  `v2.1.48-SHA256SUMS.txt` and `v2.1.48-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.
- The live payment settlement step was not exercised in this release; no paid
  model calls were performed.

</details>
