# Aruhan v2.1.58

**Release date / 发布日期：2026-12-31** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.58/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.58)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Setup-2.1.58-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-amd64-2.1.58-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Setup-2.1.58-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-CLI-Setup-2.1.58-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Desktop-Setup-2.1.58-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Factory-Setup-2.1.58-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-windows-amd64-2.1.58-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-windows-arm64-2.1.58-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-darwin-amd64-2.1.58-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-darwin-arm64-2.1.58-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-amd64-2.1.58-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-arm64-2.1.58-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.58 取代已撤回的 v2.1.57：完整包含 v2.1.57 的内容（默认关闭的 token
消耗控制开关、国内版 `opc66` 中转供应商、引擎与 codemapper 修复、一键更新、
国内版强制在线授权配置），并加入其后的工作区/任务隔离、模型路由、Factory
控制台 v3、Factory adopt→交付链路加固，以及已完成运行的源码导出。

### 各端工作区与任务隔离

- **桌面端工作区权威**：daemon 离线时 `/api/workspace/list|set_active` 不再
  返回或写入本地权威（返回 503 + `pending=true` 并显示可见提示）；daemon
  就绪后按 cwd 应用挂起的切换。侧栏停止动作接入 `abortByTask`，发送守卫
  可见且不丢草稿；预览边界按请求的 `workspace_id` 判定（任务工作区内
  file.read 为 200，跨工作区为 403）。
- **跨项目任务隔离**：任务激活在同一步内对齐任务、所属工作区与消息列表；
  启动时按任务所属项目恢复；无任务草稿按工作区分域保存；会话列表恢复时先切到
  会话所属项目。引擎侧每个运行时 agent 使用自己的项目根（`buildAgentAt` /
  `SetProjectRoot`），checkpoint 管理器、rules、codemapper 过滤、契约证据以及
  默认账本/长任务目录均按根隔离。`session.list` 返回 `cwd` / `workspace_id` /
  `project_id`；VS Code `restoreLastSession` 要求 cwd 匹配；CLI/TUI 跨项目
  恢复时给出提示。
- **运行中任务并发**：A 任务运行时在其它任务（或其它项目）发送不会串进 A 的
  历史。桌面端按任务维护 stream、task id 与中止控制器；daemon 对桌面端请求把
  `@file` 引用上下文只追加到本请求的消息列表，不再写入共享会话归档。
- **VS Code**：按会话固定模型、从版本层配置读取模型、daemon 并发连接去重。

### 供应商与模型路由

- **显式优先的供应商选择**：移除旧的 `provider_preference_*` 兜底。请求按
  显式供应商、目录中的唯一归属或无歧义默认值解析；多供应商同名的模型判为
  `ambiguous` 而不再猜测，供应商/模型不匹配报错。daemon 全部入口（stream、
  background、query、decompose、compact、provider.switch、cron、bot、
  policy.update、schedule_model、initProvider）成对校验。
- **同名模型切换**：Desktop、VS Code、CLI/TUI 与 Factory 均按任务固定所选的
  `(provider, model)`；VS Code 串行化连续快速切换，避免并发写配置；Factory
  在派发前拒绝裸同名 `-model`。
- **环境变量与已保存配置**：`ARUHAN_PROVIDER` / `ARUHAN_MODEL` 启动期成对
  校验；环境变量选定供应商但未给 `ARUHAN_MODEL` 时使用其自身已保存的默认
  模型；单独出现的 `ARUHAN_PROVIDER` 不再覆盖 Factory 已保存配置。
- **迁移与可观测性**：旧版单字段模型选择在启动时一次性分类（唯一匹配→补齐、
  多候选→待定、未知→无效）并写审计日志（`logs/model-migration.jsonl`）；
  供应商、模型与脱敏后的 `base_url` 贯穿 daemon 事件、Desktop `/api/doctor`、
  CLI `/status` 与 `/doctor`、VS Code 诊断区与错误标签。
- **上下文窗口**按 `(provider, model)` 解析。

### Factory 控制台 v3 与交付

- **控制台 v3 信息架构**：首页指挥中心（派发 composer、“需要你”、正在运行）、
  固定“需要你”条 + 时间线 + 右侧检查器的运行工作台（就地完成门禁决策）、
  统一待我决策队列、项目页、分组的产出与设置 tab；导航收敛为 5 个主入口 +
  “高级与运维”折叠区。工作台在页内决策后重连 SSE，首屏单一请求、每页单一轮询。
- **控制台服务控制**：Desktop 设置页可启动/停止/重启本地 Factory 服务并打开
  或退出控制台；服务控制接口加固。
- **adopt → 交付加固**：用真实存量项目跑通 `factory adopt` 到交付暴露的 14 个
  缺陷已修复（工具审批默认值、子目录 Go 模块测试命令、contract suites、shell
  写入目标分析、重试产物保留、影响范围过滤、AI 评审 JSON 重试、handoff JSON
  转义修复、权限 deny 收窄等）。
- **导出**：已完成的运行可从控制台与 `factory export` 把源码改动导回被采纳
  仓库。
- **存储**：运行活动与 `run.History` 分离存储，并纳入租户备份/恢复。

### 引擎、工具与 codemapper

- **MCP 与 ToolSearch**：工具发现按会话范围过滤；MCP 调用使用配置的超时并
  完善 schema/错误处理。
- **工作注册表**：损坏的工作索引自愈（隔离、`.bak` 恢复与重建）；daemon
  允许通过授权门禁的优雅 `shutdown`。
- **codemapper**：抽取 JavaScript 全局命名空间对象（`window.X = {...}`）为
  namespace 符号，跨文件 `X.member(...)` 调用解析到成员并展开调用者/影响；
  排除内置点号调用与 ES 模块文件。
- **CLI/TUI i18n**：跨项目恢复提示在 Go bundle 双语文案中补齐。

### 兼容性

- 无需手动配置或数据迁移；旧模型选择首次启动时自动迁移并写审计。
- token 控制开关保持默认关闭；国内版 `opc66` 中转供应商与 v2.1.57 相同。
- `session.list` 新增 `cwd`、`workspace_id`、`project_id`；`code.analyze` 与
  `memory.compact` 接受成对的 `model` / `active_provider` 字段
  （`shared/rpc-schema.json` 已更新）。

### 验证

- 发布树干净 worktree 完整本地门禁（`bash scripts/ci.sh --full`，退出码 0）：
  gofmt、`go build ./...`、`go vet ./...`、`go test -count=1 ./...`（1505s）、
  plan-check、i18n 守卫、govulncheck、npm audit、服务安装器检查、Web 控制台
  测试与构建、VS Code 构建与检查、桌面前端构建、桌面 Go 测试与桌面 Vitest
  （101 文件 / 579 用例）。
- 发布提交上的多端 E2E：Web 控制台 Playwright 43/43（含 a11y 26/26）；
  Factory 同名模型 7/7；VS Code 真实 Webview 8/8；Desktop OS 级鼠标键盘
  17/17（同名模型）、16/16（跨项目）、41/41（运行中任务并发）；Desktop
  真实模型 OS 屏幕操控 26/26（国内版 `opc66` `deepseek-v4.1-flash-1214`）；
  CLI/TUI PTY 同名模型切换通过。
- 发行版构建（`-Clean -TrialDays 10`）：国内版与国际版各定版 71 个文件
  （`EDITION.json` 列出 47 个产物）；每版 34 个二进制通过 token 门禁与文本
  泄漏扫描；`aruhan --version` 报告 `2.1.58 (CN edition)` 与
  `2.1.58 (International edition)`；每版 57/57 条 SHA-256 校验通过。本版
  清单见 `v2.1.58-SHA256SUMS.txt` / `v2.1.58-SHA256SUMS-intl.txt`。

### 已知问题

- Windows 二进制与安装包仍未签名（SmartScreen 选择“更多信息”→“仍要运行”）。
- 之前版本的既有环境相关残余保持不变（真实付费媒体/STT/视觉/PLC 设备验证、
  macOS 基线、二进制 OLE/ActiveX 不解析、PDF 外链保持离线不验证）。
- 本版未对生产端点实测在线购买流程，也未实测旧安装器到组合安装器的迁移路径。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Setup-2.1.58-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-amd64-2.1.58-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Setup-2.1.58-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-CLI-Setup-2.1.58-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Aruhan-Desktop-Setup-2.1.58-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/Factory-Setup-2.1.58-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-windows-amd64-2.1.58-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-windows-arm64-2.1.58-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-darwin-amd64-2.1.58-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-darwin-arm64-2.1.58-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-amd64-2.1.58-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-linux-arm64-2.1.58-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.58/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.58 supersedes the withdrawn v2.1.57 and ships the full v2.1.57 content
(opt-in token-consumption controls, the CN `opc66` relay provider, engine and
codemapper fixes, one-click updates, mandatory CN entitlement configuration)
plus the workspace/task isolation, provider-routing, Factory console v3 and
Factory adopt→delivery hardening made after it, and source export from finished
runs back to the adopted repository.

### Workspace and task isolation across all surfaces

- **Desktop workspace authority**: `/api/workspace/list|set_active` no longer
  returns or writes the local authority while the daemon is offline (503 with
  `pending=true` and a visible notice); the pending switch is applied by cwd
  when the daemon becomes ready. The sidebar stop action is wired to
  `abortByTask`, the send guard is visible and never drops the draft, and the
  preview boundary follows the requested `workspace_id` (file.read inside the
  task workspace is 200, cross-workspace is 403).
- **Cross-project task isolation**: task activation aligns the task, its
  workspace and its message list in one reducer step; startup restores the
  project that owns the active task; drafts for untitled tasks are kept per
  workspace; the session picker switches to the session's project first. In
  the engine, each runtime agent uses its own project root (`buildAgentAt` /
  `SetProjectRoot`), with per-root checkpoint managers, rules, codemapper
  filter, contract evidence and default ledger/longrun directories.
  `session.list` returns `cwd` / `workspace_id` / `project_id`; VS Code's
  `restoreLastSession` requires a matching cwd; CLI/TUI show a cross-project
  resume notice.
- **Concurrent running tasks**: a running task and other tasks (or other
  projects) can send at the same time without mixing history. Desktop keeps a
  per-task stream, task id and abort controller; the daemon appends `@file`
  reference context to the request's own message list for Desktop requests
  instead of writing it into the shared session archive.
- **VS Code**: per-session model pinning, reading the model from the
  version-layer config, and daemon connect dedupe on concurrent startup.

### Provider and model routing

- **Explicit-first provider selection**: the legacy `provider_preference_*`
  fallback is removed. A request resolves its provider from an explicit
  provider, unique ownership in the catalog, or an unambiguous default; a
  same-name model owned by several providers is `ambiguous` instead of being
  guessed, and a provider/model mismatch is an error. All daemon entry points
  (stream, background, query, decompose, compact, provider.switch, cron, bot,
  policy.update, schedule_model, initProvider) validate the pair.
- **Same-name model switching**: Desktop, VS Code, CLI/TUI and Factory all pin
  the selected `(provider, model)` per task; VS Code serializes rapid model
  switches to avoid concurrent config writes; Factory rejects a bare
  same-name `-model` before dispatch.
- **Env and saved configuration**: `ARUHAN_PROVIDER` / `ARUHAN_MODEL` are
  validated as a pair at startup, and an env-selected provider without
  `ARUHAN_MODEL` uses its own saved default model; an unpaired
  `ARUHAN_PROVIDER` no longer overrides the saved Factory config.
- **Migration and observability**: legacy single-field model selections are
  classified once at startup (unique match → filled, multiple → pending,
  unknown → invalid) with an audit log (`logs/model-migration.jsonl`);
  provider, model and masked `base_url` are carried end to end in daemon
  events, Desktop `/api/doctor`, CLI `/status` and `/doctor`, VS Code
  diagnostics and error labels.
- **Context window** is resolved per `(provider, model)`.

### Factory console v3 and delivery

- **Console v3 information architecture**: the console is now a working
  workbench — home command center (dispatch composer, needs-you queue, running
  runs), a single run workbench with a fixed needs-you bar, timeline and
  inspector where gate decisions are made in place, a unified gates queue,
  project pages, grouped artifacts and settings tabs; navigation is reduced to
  five main entries plus an advanced/ops fold. The workbench reconnects its
  SSE stream after in-page decisions, boots with a single request and polls
  once per page.
- **Console service controls**: start/stop/restart the local Factory service
  and open/exit the console from the Desktop settings page, with hardened
  service control endpoints.
- **Adopt → delivery hardening**: 14 defects found running a real existing
  project through `factory adopt` to delivery are fixed (tool-approval
  defaults, nested Go module test commands, contract suites, shell
  write-target analysis, retry artifact retention, impact scope filtering,
  AI reviewer JSON retries, handoff JSON escape repair, permission deny
  narrowing and more).
- **Export**: completed runs can export their source changes back to the
  adopted repository from the console and from `factory export`.
- **Storage**: run activities are stored separately from `run.History` and
  included in tenant backup/restore.

### Engine, tools and codemapper

- **MCP and ToolSearch**: tool discovery is filtered by session scope and MCP
  calls use the configured timeout with schema/error handling.
- **Work registry**: a corrupt work index self-heals (quarantine, `.bak`
  restore and rebuild) and the daemon permits a graceful `shutdown` through
  the entitlement gate.
- **Codemapper**: JavaScript global namespace objects (`window.X = {...}`) are
  extracted as namespace symbols, and cross-file `X.member(...)` calls
  resolve to the namespace member with callers/impact expansion; built-in
  dotted calls and module files are excluded.
- **CLI/TUI i18n**: the cross-project resume notice is translated on both
  sides of the Go bundle.

### Compatibility

- No manual configuration or data migration is required; legacy model
  selections are migrated on first start and audited.
- Token-control switches remain off by default; the CN `opc66` relay provider
  is unchanged from v2.1.57.
- `session.list` adds `cwd`, `workspace_id` and `project_id`; `code.analyze`
  and `memory.compact` accept the paired `model` / `active_provider` fields
  (`shared/rpc-schema.json` updated).

### Verification

- Full local gate on a clean worktree of the release tree
  (`bash scripts/ci.sh --full`, exit 0): gofmt, `go build ./...`,
  `go vet ./...`, `go test -count=1 ./...` (1505s), plan-check, i18n guard,
  govulncheck, npm audit, service installer checks, web console tests + build,
  VS Code build and checks, desktop frontend build, desktop Go tests and
  desktop Vitest (101 files / 579 tests).
- Multi-surface E2E on the release commit: Web console Playwright 43/43
  (including a11y 26/26); Factory same-name model 7/7; VS Code real Webview
  8/8; Desktop OS-level mouse/keyboard 17/17 (same-name model), 16/16
  (cross-project), 41/41 (running-task concurrency); Desktop real-model
  OS screen-control E2E 26/26 with CN `opc66` `deepseek-v4.1-flash-1214`;
  CLI/TUI PTY same-name model switch passed.
- Edition builds (`-Clean -TrialDays 10`): CN and INTL each staged 71 files
  (47 artifacts listed in `EDITION.json`); 34 binaries per edition passed the
  token gate and the text leak scan; `aruhan --version` reports
  `2.1.58 (CN edition)` and `2.1.58 (International edition)`; 57/57 SHA-256
  entries verified per edition. Checksums: `v2.1.58-SHA256SUMS.txt` /
  `v2.1.58-SHA256SUMS-intl.txt`.

### Known issues

- Windows binaries and installers remain unsigned (SmartScreen: More info →
  Run anyway).
- Environment-dependent residuals from earlier releases remain (real paid
  media/STT/vision/PLC device verification, macOS baselines, binary
  OLE/ActiveX not parsed, PDF external links remain offline-only).
- Live-entitlement purchase flow and the legacy-installer → combined-installer
  migration were not exercised against production endpoints in this release.

</details>
