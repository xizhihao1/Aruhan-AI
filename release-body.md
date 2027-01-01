# Aruhan v2.1.59

**Release date / 发布日期：2027-01-01** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.59/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.59)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Setup-2.1.59-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-amd64-2.1.59-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Setup-2.1.59-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-CLI-Setup-2.1.59-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Desktop-Setup-2.1.59-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Factory-Setup-2.1.59-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-windows-amd64-2.1.59-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-windows-arm64-2.1.59-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-darwin-amd64-2.1.59-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-darwin-arm64-2.1.59-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-amd64-2.1.59-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-arm64-2.1.59-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.59 是终端体验与模型可见性版本：落地 TUI 显示设计 v1（信息分层、
贯穿整窗的横线取代闭合方框、经典 conhost 字形降级、审批/输入/帮助重做），
让各端都能看到并选择所有已配置供应商的模型，并在 TUI 与 CLI 中让相邻工具
调用之间空一行。

### TUI 显示设计 v1（CLI / TUI / 主题）

- **单一瞬时槽**：底部常驻区只显示一行活动状态（工具运行 / 思考 / 压缩，含
  spinner 与耗时），不再叠多个 spinner；推理头是静态一行，结束后变成
  `思考 x.xs · ~N tok · N 行`。
- **状态栏与 banner**：状态栏常驻一行核心信息（权限 · 范围 · 模型 · ctx；
  第二行仅在 Notice、选区、鼠标归还或滚离底部时出现，Ctrl+S 展开/收起会话
  指标）。banner 压缩为两行（版本 · provider/model · 权限 · 范围 · cwd 加
  提示），窄终端只打一行。CLI 的 `PrintStatusBar` 同样只打核心字段，其余
  明细移到 `/status` 与 `/doctor`。
- **贯穿整窗的横线取代闭合框**：输入框、帮助浮层、审批区统一改为上下两条
  贯穿整个窗口宽度的横线（右端贴齐窗口右缘，随 resize 重新计算，不画左右
  竖边或圆角；ASCII/`--accessible` 终端退化为 `-`）。版面预算与物理高度按
  整窗列数计算，并为东亚歧义宽度字符预留额外列。
- **审批区**：上下两条整宽横线 + 内容缩进 2 列，右侧风险徽章
  （`高危 · 命令执行`），`m:ss` 倒计时、对象行、diff 预览、单行选项；
  Ctrl+C 拒绝并中断；超时后卡片收起，在瞬时槽显示 3 秒提示。
- **补全菜单**：贴在输入框上方并自身限高，随选中项滚动（上下方向键可以到达
  折叠项），显示上方/下方剩余条目数。
- **结果徽章**：单行 `本轮结果 · 已完成 · 3.2s · N 工具 · 验证通过`，状态词
  按结果着色；验收明细并入徽章或另起阻断行；有结构化结论时不再输出旧的
  摘要尾注。
- **主题**：Markdown、状态栏 pill、工具卡、上下文条、消息前缀只从
  `theme.Current()` 取色（新增标题/行内码/引用/diff/pill token），不再有裸色值。
- **经典 Windows conhost**：新宋体缺 `❯ ▸ ▾ ⎋ ⚡ ✗ ⠋ ⎿ ↳ ░ ⋮ ⏳ ℹ`；
  `internal/tui.LegacyConsoleGlyphs()` 识别经典控制台窗口类并替换为实机验证
  可渲染的等价字形（`› ▶ ▼ Esc × . └ ≡`、ASCII spinner），Windows Terminal /
  ConPTY / Linux / macOS 保留完整字形。`--ascii-icons` 可独立于颜色强制
  ASCII 图标。
- **CLI 对齐**：审批提示本地化并带剩余时间；banner 共用两行/小终端逻辑；
  工具卡与状态栏文案一致。
- **文档**：`docs/design/tui-v1/`（README、`mockups.html` 与七张参考截图）
  记录设计与 conhost 实机发现。

### 各端已配置供应商与模型可见性

- **统一可用性判定**（`cmd/aruhan` 的 `providerCredentialState` /
  `providerIsConfigured`）：API Key 来自 `aruhan.json`、供应商专属环境变量、
  通用 `ARUHAN_PROVIDER` / `ARUHAN_ACTIVE_PROVIDER` + `ARUHAN_API_KEY` 组合，
  或供应商已启用且免 Key，都算已配置；同名模型按 `provider/model` 成对列出
  和选择。
- **TUI**：`/model` 列出所有已配置供应商的模型（供应商名与标签对齐，当前
  模型有标记）；`/provider` 与 `/model use` 接受环境变量凭据；切换后把
  供应商与模型热重载进引擎，同步环境变量 Key 但不落盘
  （`ProviderKeyFromEnv`），命令完成后刷新 banner/状态栏。
- **CLI**：`/model list`、`/model use`、`/provider list`、`/provider use`、
  `/provider current`、`aruhan model status`、`aruhan model list` 共用同一
  判定与去重后的供应商计数。
- **Factory**：`/api/models` 与 setup 视图把通用环境变量配置计入 configured；
  控制台模型选择器只列已配置供应商的模型（全部未配置时才退回完整目录）。
- **VS Code 与 Desktop**：VS Code 离线模型目录回退与 Desktop 独立
  `model.list` / `provider.list` 同样计入专属与通用环境变量 Key。
- **补全菜单滚动**：TUI 补全/选择菜单里折叠的条目可以用方向键到达，并显示
  窗口上下方剩余数量。

### 工具调用间距

- **TUI**：不同工具块之间空一行（连续同类读/搜折叠为一组仍是一块；正文与
  用户消息会重置间距）。`/resume` 回放渲染同样的间距，`/clear` 也会重置
  工具卡索引，清屏后的第一次工具调用不会补空行。
- **CLI / REPL**：渲染器在相邻的 `PrintToolCallStart`/`PrintToolCallDone`
  之间插入同样的空行；任何其它输出都会清除待空行状态，提示、流式正文、
  并行批次的连续 start 都不会多出空行。

### 兼容性

- 无需手动改配置或迁移数据，现有 `aruhan.json`、`models.json`、`media.json`
  继续可用。
- TUI 设计沿用相同的配置键、命令与快捷键；`--ascii-icons` 是新增的可选开关。
- 在 TUI/CLI 选择的环境变量凭据只用于当前进程，不会写入 `aruhan.json`。

### 验证

- 在仓库根目录执行完整本地门禁（`bash scripts/ci.sh --full`，退出码 0）：
  gofmt、`go build ./...`、`go vet ./...`、`go test -count=1 ./...`、
  plan-check、i18n 门禁、govulncheck、npm audit、服务安装器检查、Web 控制台
  测试与构建、VS Code 构建与检查、桌面 Go 测试与桌面 Vitest。
- 定向测试：`cmd/aruhan`（`TestConfiguredModelChoicesIncludesAllConfiguredProviders`、
  `TestTUIProviderAndModelMenusListAllConfigured`、`TestCompletionMenuScrollsToSelected`、
  `TestToolBlocksSeparatedByBlankLine`、`TestRenderSessionMessagesToolCardsSeparated`）、
  `internal/tui`（`TestToolCallsSeparatedByBlankLine`、
  `TestConcurrentToolStartsDoNotInsertBlankLines`）、Web `model-console` 用例、
  VS Code `providers-fallback` / `model-switch-serialization`、桌面供应
  商/模型用例以及 `GOOS=linux go build ./...` 交叉编译。
- 隔离数据目录真实模型实测（配置了 `deepseek` + `opc66` 两家）：`/model`
  菜单列出两家供应商的模型；切换到 `deepseek/deepseek-flash` 后 banner 与
  状态栏同步更新；真实请求返回预期回复。
- 版别构建（`-Clean -TrialDays 10`）：CN 与 INTL 各暂存 71 个文件（`EDITION.json`
  列出 47 个产物）；令牌门禁与文本泄漏扫描通过；`aruhan --version` 显示
  `2.1.59 (CN edition)` 与 `2.1.59 (International edition)`；各版
  SHA-256 清单校验通过。清单见 `v2.1.59-SHA256SUMS.txt` /
  `v2.1.59-SHA256SUMS-intl.txt`。

### 已知问题

- Windows 二进制与安装包仍未签名（SmartScreen 选择“更多信息”→“仍要运行”）。
- Windows 经典 conhost 仍使用旧字形降级；完整符号集需要现代终端
  （Windows Terminal、ConPTY、Linux、macOS）。
- 之前版本的既有环境相关残余保持不变（真实付费媒体/STT/视觉/PLC 设备验证、
  macOS 基线、二进制 OLE/ActiveX 不解析、PDF 外链保持离线不验证）。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Setup-2.1.59-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-amd64-2.1.59-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Setup-2.1.59-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-CLI-Setup-2.1.59-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Aruhan-Desktop-Setup-2.1.59-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/Factory-Setup-2.1.59-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-windows-amd64-2.1.59-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-windows-arm64-2.1.59-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-darwin-amd64-2.1.59-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-darwin-arm64-2.1.59-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-amd64-2.1.59-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-linux-arm64-2.1.59-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.59/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.59 is a terminal-experience and model-visibility release. It lands the
TUI display design v1 (information hierarchy, full-width rules instead of
closed frames, classic-conhost glyph fallback, approval/input/help redesign),
makes every configured provider's models visible and selectable on every
surface, and separates consecutive tool calls with a blank line in TUI and
CLI.

### TUI display design v1 (CLI / TUI / themes)

- **Single transient slot**: the bottom band shows exactly one activity line
  (tool running / thinking / compacting with spinner and elapsed) instead of
  several overlapping spinners; the reasoning header is a static line that
  turns from “thinking…” into `思考 x.xs · ~N tok · N 行` when done.
- **Status bar and banner**: the permanent status bar keeps one core line
  (permission · scope · model · ctx; the second line appears only for
  notices, selection, mouse return or scroll-away, and Ctrl+S toggles session
  metrics). The banner is two lines (version · provider/model · permission ·
  scope · cwd + hint), or one line on narrow terminals. CLI `PrintStatusBar`
  prints the same core fields only; the rest moved to `/status` and `/doctor`.
- **Full-width rules instead of closed frames**: the input box, help overlay
  and approval area each use two horizontal rules spanning the entire window
  width (right end flush with the right window edge, re-measured on resize,
  no side borders or rounded corners; ASCII/`--accessible` degrades rules to
  `-`). Layout budgets and physical-height calculations use the full window
  column count, reserving extra columns for East Asian ambiguous characters.
- **Approval area**: two full-width rules with two-column content indentation,
  a right-aligned risk badge (`高危 · 命令执行`), countdown `m:ss`, object
  line, diff preview and a single option row; Ctrl+C rejects and interrupts;
  on timeout the card collapses to a 3-second notice in the transient slot.
- **Prompt menu**: completion menus sit directly above the input box with a
  bounded height, scroll with the selected item (up/down arrow keys reach
  folded entries) and show how many entries remain above/below.
- **Outcome badge**: one status line
  `本轮结果 · 已完成 · 3.2s · N 工具 · 验证通过` coloured by state; acceptance
  detail is merged or shown on its own blocked line; the legacy summary
  tail-line is dropped when a structured outcome exists.
- **Themes**: Markdown, status pill, tool card, context bar and message
  prefixes read only from `theme.Current()` tokens (new heading/inline-code/
  quote/diff/pill tokens); no raw colour values remain.
- **Classic Windows conhost**: NSimSun lacks `❯ ▸ ▾ ⎋ ⚡ ✗ ⠋ ⎿ ↳ ░ ⋮ ⏳ ℹ`;
  `internal/tui.LegacyConsoleGlyphs()` detects the legacy console window class
  and substitutes verified-renderable equivalents (`› ▶ ▼ Esc × . └ ≡`, ASCII
  spinner) while Windows Terminal / ConPTY / Linux / macOS keep the full
  glyphs. `--ascii-icons` forces the ASCII icon set independently of colour.
- **CLI parity**: approval prompts are localized and carry remaining time;
  the banner shares the two-line/small-terminal logic; tool cards and the
  status bar use the same wording.
- **Documentation**: `docs/design/tui-v1/` (README, `mockups.html` and seven
  reference screenshots) specifies the design and records the conhost
  findings.

### Configured providers and models across all surfaces

- **One availability rule** (`providerCredentialState` / `providerIsConfigured`
  in `cmd/aruhan`): a provider counts as configured when its API key comes
  from `aruhan.json`, its dedicated environment variable, the generic
  `ARUHAN_PROVIDER` / `ARUHAN_ACTIVE_PROVIDER` + `ARUHAN_API_KEY` pair, or
  when it is enabled and keyless. Same-name models are listed and selected as
  `provider/model` pairs.
- **TUI**: `/model` lists the models of every configured provider (provider
  name and label aligned, current model marked); `/provider` and `/model use`
  accept environment-variable credentials; switching hot-reloads the
  provider and model into the engine, syncs environment keys without writing
  them to disk (`ProviderKeyFromEnv`) and refreshes the banner/status bar when
  the command completes.
- **CLI**: `/model list`, `/model use`, `/provider list`, `/provider use`,
  `/provider current`, `aruhan model status` and `aruhan model list` share the
  same rule and de-duplicated provider count.
- **Factory**: `/api/models` and the setup views count the generic
  environment-variable provider as configured; the web console model
  selector lists only models of configured providers (falling back to the
  full catalog only when none is configured).
- **VS Code and Desktop**: the offline models-catalog fallback (VS Code) and
  standalone `model.list` / `provider.list` (Desktop) also honour dedicated
  and generic environment-variable keys.
- **Prompt menu scrolling**: folded entries in the TUI completion/selection
  menu can be reached with the arrow keys; the menu shows remaining counts
  above and below the window.

### Tool-call spacing

- **TUI**: one blank line separates different tool blocks (consecutive
  grouped read/search calls stay one block; text and user messages reset the
  gap). `/resume` replay renders the same spacing, and `/clear` resets
  tool-card indices so the next tool call starts clean.
- **CLI / REPL**: the renderer inserts the same blank line between
  consecutive `PrintToolCallStart`/`PrintToolCallDone` pairs; any other
  output clears the pending gap, so prompts, streamed text and concurrent
  batch starts never get stray blank lines.

### Compatibility

- No manual configuration or data migration is required. Existing
  `aruhan.json`, `models.json` and `media.json` files keep working.
- The TUI design uses the same configuration keys, commands and shortcut
  keys; `--ascii-icons` is a new opt-in switch.
- Environment-variable credentials selected in the TUI/CLI are used for the
  current process and never persisted into `aruhan.json`.

### Verification

- Full local gate from the repository root
  (`bash scripts/ci.sh --full`, exit 0): gofmt, `go build ./...`,
  `go vet ./...`, `go test -count=1 ./...`, plan-check, i18n guard,
  govulncheck, npm audit, service installer checks, web console tests + build,
  VS Code build and checks, desktop Go tests and desktop Vitest.
- Targeted tests: `cmd/aruhan` (`TestConfiguredModelChoicesIncludesAllConfiguredProviders`,
  `TestTUIProviderAndModelMenusListAllConfigured`, `TestCompletionMenuScrollsToSelected`,
  `TestToolBlocksSeparatedByBlankLine`, `TestRenderSessionMessagesToolCardsSeparated`),
  `internal/tui` (`TestToolCallsSeparatedByBlankLine`,
  `TestConcurrentToolStartsDoNotInsertBlankLines`), web `model-console` tests,
  VS Code `providers-fallback` / `model-switch-serialization`, desktop
  model-provider tests and cross-build `GOOS=linux go build ./...`.
- Real-model check in an isolated data home with two configured providers
  (`deepseek` + `opc66`): the `/model` menu listed both providers' models;
  switching to `deepseek/deepseek-flash` updated the banner and status bar;
  a real request returned the expected reply.
- Edition builds (`-Clean -TrialDays 10`): CN and INTL each staged 71 files
  (47 artifacts listed in `EDITION.json`); token gate and text leak scan
  passed; `aruhan --version` reports `2.1.59 (CN edition)` and
  `2.1.59 (International edition)`; SHA-256 entries verified per edition.
  Checksums: `v2.1.59-SHA256SUMS.txt` / `v2.1.59-SHA256SUMS-intl.txt`.

### Known issues

- Windows binaries and installers remain unsigned (SmartScreen: More info →
  Run anyway).
- Classic Windows conhost still uses its legacy glyph fallback; the full
  symbol set requires a modern terminal (Windows Terminal, ConPTY, Linux,
  macOS).
- Environment-dependent residuals from earlier releases remain (real paid
  media/STT/vision/PLC device verification, macOS baselines, binary
  OLE/ActiveX not parsed, PDF external links remain offline-only).

</details>
