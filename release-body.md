# Aruhan v2.1.51

**Release date / 发布日期：2026-12-19** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.51/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.51)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Setup-2.1.51-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-amd64-2.1.51-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Setup-2.1.51-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-CLI-Setup-2.1.51-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Desktop-Setup-2.1.51-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Factory-Setup-2.1.51-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-windows-amd64-2.1.51-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-windows-arm64-2.1.51-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-darwin-amd64-2.1.51-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-darwin-arm64-2.1.51-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-amd64-2.1.51-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-arm64-2.1.51-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.51 是桌面端与 shell 工具可靠性修复版本。它修复了 PowerShell 工具在
安装目录而非工作区执行的问题，修正了绝对路径工作区重定向被风险门禁误判的
问题，并清除了 `/init` 等 RPC 命令输出中的终端颜色转义符。

### PowerShell 与 shell 工具

- **PowerShell 使用工作区根目录**：前台 `PowerShell` 工具调用现在通过
  `EffectiveCwd(tctx)` 设置进程工作目录，与 Bash 和后台 PowerShell 一致。
  `scripts\ci.ps1` 等相对路径会在当前工作区/worktree 中解析，而不是落到
  Desktop 安装目录。
- **失败信息可定位**：PowerShell 命令失败时，错误信息会附带长度受限的
  stderr/stdout 摘要，不再只显示 `exit status 1`。
- **脚本工具同样修复工作目录**：`ScriptREPL`（新、旧两条执行路径）和
  `ScriptRunner` 的脚本执行进程现在都以工作区为工作目录。`ScriptRunner` 的
  依赖安装位置保持不变，避免顺带改动项目文件。
- **注册表风险门禁 CWD**：注册表二次高风险门禁现在使用请求上下文中的有效
  策略 `CWD`/`WriteRoots`。`echo ok > E:\repo\ci-fast.log` 这类工作区内绝对
  路径重定向不再被误判为越界；工作区外和受保护路径仍会拦截，没有工作区信息
  时仍保持 fail-closed。

### 桌面端与命令输出

- **`/init` 输出不再出现 ANSI 方框**：`command.run` 的 RPC 响应会剥离捕获
  renderer 输出中的 ANSI 转义序列，Desktop 和 VS Code 会把 `/init` 及其他
  斜杠命令结果显示为纯文本；CLI/TUI 直连路径仍保留终端颜色。
- **历史消息显示兜底**：Desktop 渲染 system 消息时同样清理终端转义序列，
  已有 `/init` 消息不再显示方框；已落盘的原始文本不会被改写。
- **剪贴板测试隔离**：Windows 原生剪贴板往返测试改为显式开启
  （`ARUHAN_TEST_CLIPBOARD=1`），普通 `go test ./...` 不再改写用户剪贴板；
  开启时原内容为空也会恢复为空。

### 验证

- 新增 Go 回归测试：PowerShell 工具工作目录、注册表高风险 CWD
  （工作区内允许 / 无 CWD fail-closed / 工作区外拒绝）、`command.run`
  输出去 ANSI。
- `bash scripts/ci.sh --full` 在 Go 1.26.12 下通过（包含 410 项 Desktop
  前端测试）。
- 桌面端 CDP 屏幕级测试
  （`ARUHAN_DESKTOP_POWER_INIT_ONLY=1 node hanger-go/scripts/desktop-cdp-smoke.mjs`）
  在真实 Wails 窗口通过：PowerShell 工具在工作区执行相对路径读取和工作区内
  绝对路径重定向，`/init --local` 输出干净中文文本且无 ANSI 方框。
- CN 与 INTL 均以 `-TrialDays 10` 构建；校验和见
  `v2.1.51-SHA256SUMS.txt` 与 `v2.1.51-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Setup-2.1.51-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-amd64-2.1.51-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Setup-2.1.51-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-CLI-Setup-2.1.51-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Aruhan-Desktop-Setup-2.1.51-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/Factory-Setup-2.1.51-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-windows-amd64-2.1.51-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-windows-arm64-2.1.51-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-darwin-amd64-2.1.51-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-darwin-arm64-2.1.51-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-amd64-2.1.51-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-linux-arm64-2.1.51-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.51/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.51 is a Desktop and shell-tool reliability patch. It fixes PowerShell
tool commands running in the install directory instead of the workspace,
corrects a risk-gate false positive for absolute workspace redirects, and
removes raw terminal color escapes from `/init` and other RPC command output.

### PowerShell and shell tools

- **PowerShell uses the workspace root**: foreground `PowerShell` tool calls now
  set the process working directory from `EffectiveCwd(tctx)`, matching Bash
  and background PowerShell. Relative paths in commands such as
  `scripts\ci.ps1` resolve in the active workspace/worktree instead of the
  Desktop installation directory.
- **Actionable failure details**: when a PowerShell command fails, the error
  message now includes a bounded stderr/stdout excerpt instead of only
  `exit status 1`.
- **Same working-directory fix for script tools**: `ScriptREPL` (both active
  and legacy execution paths) and the `ScriptRunner` script process now run
  with the workspace working directory. `ScriptRunner` dependency-install
  behavior is intentionally unchanged to avoid modifying project files as a
  side effect.
- **Registry risk-gate CWD**: the registry's second high-risk gate now uses the
  effective policy `CWD`/`WriteRoots` from the request context. A workspace
  absolute-path redirection such as `echo ok > E:\repo\ci-fast.log` is no
  longer rejected as outside the workspace; outside-workspace and protected
  paths remain blocked, and requests with no CWD remain fail-closed.

### Desktop and command output

- **No more ANSI boxes in `/init` output**: `command.run` RPC responses strip
  ANSI escape sequences from captured renderer output, so Desktop and VS Code
  render `/init` and other slash-command results as plain text. CLI/TUI keep
  terminal colors on their direct renderer path.
- **Legacy message display**: Desktop also strips terminal escapes when
  rendering system messages, so existing `/init` messages no longer show
  boxes. Existing stored raw text is not rewritten.
- **Clipboard test isolation**: the Windows native clipboard round-trip test is
  now opt-in (`ARUHAN_TEST_CLIPBOARD=1`), so ordinary `go test ./...` runs no
  longer overwrite the user's clipboard; when enabled it also restores an
  originally-empty clipboard.

### Validation

- Added Go regression tests for PowerShell tool working directory, registry
  high-risk CWD handling (inside allowed / no-CWD fail-closed / outside
  denied), and ANSI-free `command.run` output.
- `bash scripts/ci.sh --full` passed on Go 1.26.12 (including 410 Desktop
  frontend tests).
- Desktop CDP screen-level test
  (`ARUHAN_DESKTOP_POWER_INIT_ONLY=1 node hanger-go/scripts/desktop-cdp-smoke.mjs`)
  passed in a real Wails window: a PowerShell tool call executed in the
  workspace with a relative file read and an absolute in-workspace redirect,
  and `/init --local` rendered clean Chinese text with no ANSI boxes.
- CN and INTL editions were built with `-TrialDays 10`; checksums in
  `v2.1.51-SHA256SUMS.txt` and `v2.1.51-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.

</details>
