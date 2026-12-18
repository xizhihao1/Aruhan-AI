# Aruhan v2.1.49

**Release date / 发布日期：2026-12-18** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.49/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.49)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Setup-2.1.49-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-amd64-2.1.49-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Setup-2.1.49-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-CLI-Setup-2.1.49-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Desktop-Setup-2.1.49-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Factory-Setup-2.1.49-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-windows-amd64-2.1.49-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-windows-arm64-2.1.49-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-darwin-amd64-2.1.49-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-darwin-arm64-2.1.49-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-amd64-2.1.49-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-arm64-2.1.49-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.49 是一次可靠性与长任务质量修复版本。它修复了多轮基准测试中发现的
引擎续跑循环和记忆污染问题，加固了 TUI/桌面端终端与粘贴块处理，完善了
定时任务的执行配置，并保持默认提供完整工具集。

### 引擎与长任务质量

- **影响门禁在工具不可用时自动降级**：当 `codemapper` 或
  `DeliverableImpact` 工具未暴露时，停止门禁和待办快照会跳过对应检查，
  不再产生无法满足的自动续跑提示。
- **迟到证据收口待办**：后补发现的影响/交付物条目在提醒一次或提醒预算
  用尽后关闭，避免旧条目持续触发跨轮续跑。
- **Codemapper 索引根保持同步**：复用工作区或请求工作目录变化时重建索引
  根，确保 `codemapper` 查询的是实际项目，而不是过期的用户主目录。
- **批量影响查询**：`codemapper operation=impact` 支持 `symbols[]`，一次
  机器证据记录即可覆盖多个改动符号；影响优先的提示词建议使用批量形式，
  并通过 `symbol_id` 消歧。
- **记忆提取去噪**：提取前先剥离每轮的 `<pre-turn-context>` 块，避免把
  注入的上下文保存为项目事实；只保留可长期复用的反思经验，并在加载近期
  经验时过滤临时工具失败日志。
- **默认保持完整工具集**：扩展后的核心工具列表和 `ToolSearch` 引导继续
  保留，分层精简工具模式改为通过 `ARUHAN_DYNAMIC_TOOLS=1` 显式开启。
  跨领域任务指引和 Windows 上优先使用 Bash 执行跨平台开发命令
  （`git`、`go`、`gofmt`、`go test`、`node`、`npm`、`python`、`grep`）
  默认生效；Windows 原生 cmdlet、服务和路径仍推荐使用 PowerShell。

### 验收与界面

- **减少无操作性的判定噪声**：桌面端、VS Code 和 TUI 仅在验收被强制执行
  且通过，或存在可处理的失败项时显示验收卡片；缺失证据和人工复核占位项
  不再展示；TUI 补齐验收标准标签本地化。
- **忽略过期契约**：目标现已被归类为只读的旧工作区契约不再显示验收失败。

### TUI 与桌面端可靠性

- **TUI 尺寸变化稳定性**：终端调整大小时暂停全屏绘制，缓冲区尺寸事件回退
  到最近已知可视窗口大小；经典 conhost 在写帧前探测控制台尺寸，避免反复
  出现控制台崩溃。
- **粘贴块生命周期**：TUI 在提交、排队和引导时展开并清空折叠粘贴块，大段
  `/paste` 输入与 Ctrl+V 一样折叠；桌面端草稿恢复后保持粘贴块 ID 唯一，
  清理占位符已删除的孤立块，并在发送、排队和斜杠命令路径中随输入一并清空。

### 定时任务

- **单任务执行配置**：定时任务持久化并校验供应商与模型、权限模式、工作区、
  沙箱、effort、`max_tokens` 和 temperature；运行时 ID 按任务隔离，删除
  模型时会检查活跃的定时任务与调度。
- **缓存预热与桌面界面**：定时任务工具按任务配置解析模型，并预热每轮提示
  缓存；桌面端新增定时任务对话框与顶部状态标签，同步更新 RPC schema 与
  多语言文案。

### 验证

- `bash scripts/ci.sh --full` 在 Go 1.26.12 下通过（`gofmt`、`go build/vet`、
  全部 Go 测试、plan-check、i18n、govulncheck、npm audit、Web 控制台、
  VS Code 扩展、桌面端 Go 与前端）。
- 桌面端 CDP 冒烟测试扩展覆盖了通用、过期、阻塞和通过的验收回合。
- CN 与 INTL 均以 `-TrialDays 10` 重新构建；校验和见
  `v2.1.49-SHA256SUMS.txt` 与 `v2.1.49-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Setup-2.1.49-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-amd64-2.1.49-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Setup-2.1.49-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-CLI-Setup-2.1.49-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Aruhan-Desktop-Setup-2.1.49-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/Factory-Setup-2.1.49-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-windows-amd64-2.1.49-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-windows-arm64-2.1.49-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-darwin-amd64-2.1.49-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-darwin-arm64-2.1.49-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-amd64-2.1.49-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-linux-arm64-2.1.49-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.49/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.49 is a reliability and long-task quality release. It fixes engine
continuation loops and memory noise found during multi-turn benchmark work,
hardens TUI/Desktop terminal and paste handling, improves scheduled-task
control, and keeps the complete tool catalog available by default.

### Engine and long-task quality

- **Impact gates degrade cleanly when their tool is unavailable**: the
  codemapper and deliverable stop gates, and pending-open-work snapshots, are
  skipped when the enforcing tool is not exposed instead of producing
  unsatisfiable auto-continue reminders.
- **Late evidence closes pending items**: impact/deliverable items discovered
  late are closed after a reminder or once the reminder budget is spent, so
  stale items stop triggering cross-turn continuation prompts.
- **Codemapper index root stays in sync**: reusing a workspace or changing the
  request working directory rebuilds the index root, so `codemapper` looks in
  the actual project instead of a stale home directory.
- **Batch impact queries**: `codemapper operation=impact` accepts `symbols[]`
  to cover several edited symbols in one machine-evidence record. Impact-first
  prompt guidance recommends the batch form and `symbol_id` disambiguation.
- **Memory hygiene**: per-turn `<pre-turn-context>` blocks are stripped before
  regex and model extraction, so injected guidance is not persisted as project
  facts. Only durable reflection lessons are stored and transient tool-failure
  logs are filtered out when loading recent lessons.
- **Full tool catalog remains the default**: the expanded core list and
  `ToolSearch` guidance remain available, while the tiered exposure mode is
  opt-in via `ARUHAN_DYNAMIC_TOOLS=1`. Cross-domain task guidance and the
  Windows Bash preference for cross-platform developer commands
  (`git`, `go`, `gofmt`, `go test`, `node`, `npm`, `python`, `grep`) are
  enabled by default; PowerShell is still recommended for Windows-native
  cmdlets, services, and paths.

### Acceptance and UI

- **Less unactionable verdict noise**: Desktop, VS Code, and TUI show the
  acceptance card only when checks are enforced and passed, or when there are
  actionable failed checks. Missing-evidence and manual human-review
  placeholders are hidden; acceptance criteria labels are localized in the TUI.
- **Stale contracts ignored**: legacy workspace contracts whose goal is now
  classified read-only no longer surface acceptance failures.

### TUI and Desktop reliability

- **TUI resize stability**: full-screen painting pauses during terminal resize,
  buffer-size events fall back to the last known visible window size, and
  classic conhost size is probed before writing frames to avoid recurring
  console crashes.
- **Paste blocks**: TUI expands and clears folded paste blocks on submit,
  queue, and steer, and folds large `/paste` input like Ctrl+V. Desktop keeps
  paste block ids unique after draft restore, prunes orphan blocks whose
  placeholder was removed, and clears blocks together with input on send,
  queue, and slash-command paths.

### Scheduled tasks

- **Per-task execution profile**: scheduled jobs persist and validate provider
  and model, permission mode, workspace, sandbox, effort, `max_tokens`, and
  temperature. Runtime ids are isolated per task, and model removal is guarded
  against active scheduled jobs and schedules.
- **Cache warmup and Desktop UI**: the schedule tool resolves its model from
  the task profile and warms the per-turn prompt cache. Desktop adds the cron
  schedule dialog and header pills, with RPC schema and i18n updates.

### Validation

- `bash scripts/ci.sh --full` passed on Go 1.26.12 (`gofmt`, `go build/vet`,
  all Go tests, plan-check, i18n, govulncheck, npm audit, web console, VS Code
  extension, Desktop Go and frontend).
- Desktop CDP smoke coverage was expanded for generic, stale, blocked, and
  passed acceptance turns.
- CN and INTL editions were rebuilt with `-TrialDays 10`; checksums in
  `v2.1.49-SHA256SUMS.txt` and `v2.1.49-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.

</details>
