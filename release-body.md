# Aruhan v2.1.37

**Release date / 发布日期：2026-11-29** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.37/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.37/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.37)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.37)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Setup-2.1.37-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-amd64-2.1.37-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Setup-2.1.37-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-CLI-Setup-2.1.37-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Desktop-Setup-2.1.37-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Factory-Setup-2.1.37-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-windows-amd64-2.1.37-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-windows-arm64-2.1.37-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生应用；headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-darwin-amd64-2.1.37-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-darwin-arm64-2.1.37-cn.tar.gz) |
| Linux | 桌面应用 | headless 二进制，启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-amd64-2.1.37-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-arm64-2.1.37-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.37 把模型相关命令在每个交互端统一成一个枢纽，并修复模型状态读取的分层
配置问题——状态展示与引擎实际运行使用同一份配置。同时修复了已配置 Key 的用户
仍会看到桌面首启向导的问题。

### CLI、TUI、REPL 统一模型枢纽

- 终端直接运行 `aruhan model` 现在打开交互枢纽，不再只打印状态后退出；管道
  输入仍输出可解析的状态文本。
- TUI 的 `/model` 与 CLI/REPL 打开同一个枢纽：跨所有已配置供应商选模型、切换
  或新增供应商、设置 API Key、添加自定义模型、管理媒体 Key，均在一个菜单内完成。
- `/provider` 与 `aruhan setup` 保留为兼容别名。
- 已保存的 API Key 会直接复用：切换供应商或模型不会再次要求输入 Key，只有尚未
  配置 Key 的供应商才询问一次。

### 模型状态与引擎实际配置一致

`aruhan model status/list/use/key` 现在按运行时同一套分层加载：共享
`aruhan.json` + 当前客户端的 `terminal.json` / `desktop.json` / `vscode.json`。
此前在枢纽里切换模型后，状态仍可能显示“未配置”，因为 `active_provider` 与
`provider.model` 存在各端独立层。删除供应商仍只写共享层。

### 自动续跑提示更可解释

一个回合提前停止时，提示会用用户能理解的语言说明原因（未完成待办、代码未验证、
影响检查、账本等），同一回合内相同构成只提示一次，不再重复刷屏。模型自身生成的
提醒保持不变。

### 桌面首启由后端决定

桌面首启向导改为由后端权威接口 `/api/onboarding/state`（可用供应商、已存凭据、
工作区）和服务端完成标记决定，不再依赖浏览器 localStorage 标记加异步加载的
工作区列表。已配置 Key 的用户首次启动不会再看到向导。

### 测试与本地化

- 新增测试：Key 落盘必须为密文；切换模型后状态立即生效并持久化到客户端配置。
- 枢纽标题、`/model` 说明和 TUI 帮助补齐中英文；桌面与 VS Code 的生成绑定已刷新。

### 验证范围

- 已在 Windows 上完成运行时验证：CLI/REPL/TUI 模型枢纽、桌面首启与模型切换、
  VS Code 扩展启动与守护进程连接、Factory 控制台模型/供应商页面。
- Linux 与 macOS 产物为交叉编译并通过校验和验证，**本轮未实际运行**。
- 自动化测试（单元/集成）在 Windows CI 主机上执行。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Setup-2.1.37-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-amd64-2.1.37-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Setup-2.1.37-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-CLI-Setup-2.1.37-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Aruhan-Desktop-Setup-2.1.37-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/Factory-Setup-2.1.37-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-windows-amd64-2.1.37-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-windows-arm64-2.1.37-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native app; headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-darwin-amd64-2.1.37-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-darwin-arm64-2.1.37-cn.tar.gz) |
| Linux | Desktop app | Headless binary; opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-amd64-2.1.37-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-linux-arm64-2.1.37-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.37/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.37 turns the model commands into a single hub on every interactive
surface, and fixes model status so it reads the same layered configuration the
engine actually uses. It also fixes the desktop first-run wizard appearing for
users who already configured a key.

### One model hub in the CLI, TUI and REPL

- A bare `aruhan model` on a terminal now opens the interactive hub instead of
  printing status and exiting; piped input keeps the parseable status output.
- `/model` in the TUI now opens the same hub as the CLI and REPL: choose a
  model across all configured providers, switch or add a provider, set an API
  key, add a custom model, or manage media keys without a second command.
- `/provider` and `aruhan setup` remain as compatible aliases.
- An API key that is already saved is reused: switching providers or models
  never asks for it again. Only a provider without a key prompts once.

### Model status matches what the engine runs

`aruhan model status/list/use/key` now load the effective configuration
(shared `aruhan.json` plus the current client's `terminal.json` /
`desktop.json` / `vscode.json`), matching the runtime loader. Previously a
model switched inside the hub could still show as "not configured" because
`active_provider` and `provider.model` live in the per-client layer. Provider
removal still writes only the shared layer.

### Clearer auto-continue notices

When a turn stops before finishing, the notice now names the reason in
user-facing terms (open todos, unverified code, impact checks, ledger), and
the same composition is reported only once per turn instead of repeating.
Model-generated nudges are unchanged.

### Desktop first run is decided by the backend

The desktop onboarding wizard is now gated by an authoritative
`/api/onboarding/state` check (usable provider, stored credential, workspaces)
and a server-side done marker, instead of a browser-localStorage flag plus an
asynchronously loaded workspace list. Users with a configured key no longer see
the wizard on first launch.

### Tests and localization

- New tests assert a saved key is encrypted at rest and that a model switch is
  reflected by status and persisted to the client config.
- The hub title, `/model` description and TUI help are localized in English
  and Chinese; generated desktop/VS Code bindings were refreshed.

### Verification scope

- Runtime-verified on Windows: CLI/REPL/TUI model hub, desktop onboarding and
  model switching, VS Code extension launch and daemon connection, Factory
  console model/provider pages.
- Linux and macOS artifacts were cross-compiled and checksum-verified; they
  were **not executed** in this release cycle.
- Automated tests (unit/integration) ran on the Windows CI host.

</details>
