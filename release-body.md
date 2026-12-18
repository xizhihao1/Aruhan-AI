# Aruhan v2.1.50

**Release date / 发布日期：2026-12-18** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.50/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.50)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Setup-2.1.50-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-amd64-2.1.50-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Setup-2.1.50-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-CLI-Setup-2.1.50-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Desktop-Setup-2.1.50-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Factory-Setup-2.1.50-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-windows-amd64-2.1.50-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-windows-arm64-2.1.50-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-darwin-amd64-2.1.50-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-darwin-arm64-2.1.50-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-amd64-2.1.50-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-arm64-2.1.50-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.50 是在 v2.1.49 基础上的桌面端修复版本。它解决了折叠粘贴块在切换任务
或加载旧版草稿时，因输入框中已不存在占位符却仍被恢复为孤儿块的问题。

### 桌面端粘贴块修复

- **加载与保存时清理孤儿块**：从磁盘加载的输入区快照以及写回单任务存储的
  快照，现在都会校验并保留占位符 `[⟦paste:<id>⟧]` 仍存在于输入中的粘贴块；
  旧版本留下的空输入加残留块快照会在启动时被丢弃。
- **任务切换时重新同步粘贴块**：切换到输入同样为空的目标任务时，会把保存的
  粘贴块与目标输入一起清理并恢复；清理副作用也会监听粘贴块列表变化，不再
  只监听输入内容变化。
- **后台发送清空粘贴块**：后台发送改用统一的输入清理函数，折叠粘贴块、
  打开状态与输入框内容会一并清空。

### 包含 v2.1.49 的更新

- 引擎可靠性：影响门禁在工具不可用时自动降级，迟到证据收口待办，
  codemapper 索引根保持同步；记忆提取剥离注入上下文与临时噪声；
  `codemapper operation=impact` 支持 `symbols[]` 批量查询。
- 界面与 TUI 可靠性：减少无操作性的验收判定、忽略过期契约；TUI 尺寸变化
  与粘贴块处理加固。
- 定时任务：单任务执行配置、运行时 ID 隔离、提示缓存预热，以及桌面端定时
  任务对话框与顶部状态标签。
- 默认继续提供完整工具集；分层精简模式仍通过 `ARUHAN_DYNAMIC_TOOLS=1` 显式
  开启；跨领域任务指引和 Windows 上优先使用 Bash 执行跨平台开发命令继续
  默认生效。

### 验证

- `bash scripts/ci.sh --full` 在 Go 1.26.12 下通过（`gofmt`、`go build/vet`、
  全部 Go 测试、plan-check、i18n、govulncheck、npm audit、Web 控制台、
  VS Code 扩展、桌面端 Go 与前端）。
- `npx vitest run test/task-composer-state.test.ts` 通过，包含新增的旧版
  孤儿块、保存/恢复回归测试。
- CN 与 INTL 均以 `-TrialDays 10` 重新构建；校验和见
  `v2.1.50-SHA256SUMS.txt` 与 `v2.1.50-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Setup-2.1.50-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-amd64-2.1.50-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Setup-2.1.50-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-CLI-Setup-2.1.50-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Aruhan-Desktop-Setup-2.1.50-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/Factory-Setup-2.1.50-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-windows-amd64-2.1.50-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-windows-arm64-2.1.50-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-darwin-amd64-2.1.50-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-darwin-arm64-2.1.50-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-amd64-2.1.50-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-linux-arm64-2.1.50-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.50/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.50 is a Desktop patch release on top of v2.1.49. It fixes folded paste
blocks that no longer matched the composer input being restored as orphans
when switching tasks or loading legacy saved drafts.

### Desktop paste-block fix

- **Orphan blocks are pruned on load and save**: composer snapshots loaded from
  disk and snapshots written back to the per-task store now keep only paste
  blocks whose `[⟦paste:<id>⟧]` placeholder is still present in the input.
  Legacy empty-input snapshots with leftover blocks are discarded on startup.
- **Task switches always resynchronize blocks**: when switching to a task whose
  input is also empty, the saved paste blocks are pruned and restored together
  with the target input; the composer cleanup effect also runs when the paste
  block list changes, not only when the input changes.
- **Background send clears blocks**: background sending now uses the shared
  input-clearing helper so folded blocks, open paste state, and input are
  cleared together.

### Included from v2.1.49

- Engine reliability: impact gates degrade cleanly when their tool is
  unavailable, late evidence closes pending items, and the codemapper index
  root stays in sync; memory extraction strips injected context and transient
  noise; `codemapper operation=impact` supports `symbols[]` batches.
- UI and TUI reliability: fewer unactionable acceptance verdicts, stale
  contracts ignored, TUI resize stability and paste-block handling hardened.
- Scheduled tasks: per-task execution profiles, isolated runtime ids, prompt
  cache warmup, and Desktop cron schedule dialog/header pills.
- The full tool catalog remains available by default; tiered exposure stays
  opt-in via `ARUHAN_DYNAMIC_TOOLS=1`. Cross-domain guidance and the Windows
  Bash preference for cross-platform developer commands remain enabled.

### Validation

- `bash scripts/ci.sh --full` passed on Go 1.26.12 (`gofmt`, `go build/vet`,
  all Go tests, plan-check, i18n, govulncheck, npm audit, web console, VS Code
  extension, Desktop Go and frontend).
- `npx vitest run test/task-composer-state.test.ts` passed, including the new
  legacy orphan-block and save/restore regression tests.
- CN and INTL editions were rebuilt with `-TrialDays 10`; checksums in
  `v2.1.50-SHA256SUMS.txt` and `v2.1.50-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.

</details>
