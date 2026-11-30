# Aruhan v2.1.38

**Release date / 发布日期：2026-11-30** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.38/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.38)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.38)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Setup-2.1.38-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-amd64-2.1.38-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Setup-2.1.38-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-CLI-Setup-2.1.38-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Desktop-Setup-2.1.38-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Factory-Setup-2.1.38-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-windows-amd64-2.1.38-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-windows-arm64-2.1.38-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-darwin-amd64-2.1.38-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-darwin-arm64-2.1.38-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-amd64-2.1.38-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-arm64-2.1.38-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.38 是一个可靠性版本：Windows 干净安装后桌面端立即能找到引擎，长文档
任务消耗的 token 明显减少，文档工具可以只读取/渲染模型真正需要的那一部分。

### 干净安装也能找到引擎

- 桌面端直接检查一体化安装包布局：即使进程在 Windows 刷新
  `PATH`/`ARUHAN_BINARY` 之前启动，也能找到 `<root>\aruhan.exe` 与
  `<root>\CLI\aruhan.exe`。全新安装 `Aruhan-Setup` 不再以 standalone 模式
  打开，也不再出现“CLI binary not found”提示。
- 所有 Windows 安装器在写完环境变量后广播
  `WM_SETTINGCHANGE("Environment")`。新终端和开始菜单程序立即看到新的
  `PATH`、`ARUHAN_BINARY`、`ARUHAN_BIN`，无需注销。广播是异步的，不会因为
  某个窗口无响应而卡住安装器。
- VS Code 扩展的外部 CLI 兜底现在检查真实安装目录：
  `%LOCALAPPDATA%\Aruhan`、`...\CLI`、`...\DesktopWails`、
  `...\desktop-wails`、`...\Factory\bin`；旧目录继续保留以兼容升级用户。
- 发布说明明确：Linux/macOS 桌面端只是前端，需要把 `aruhan` CLI 放在同目录
  或 `PATH` 中。

### 长文档任务更省 token

- 对宣称更大窗口的模型，有效提示窗口上限为 200K token；
  `ARUHAN_CONTEXT_BUDGET` 可覆盖，设为 `0` 关闭。128K/200K 窗口的模型不变。
- `TaskLedger` 的写操作（`add`/`claim`/`close`）只返回计数和本次变更项，
  只有显式 `list` 才返回未完成集合。40 项账本时单次写响应从约 8.1KB 降到
  232–287B，连续 40 次 add 从约 168KB 降到 9.2KB。旧实现每次重发整份账本，
  是长文档任务中重复上下文的最大来源。
- `DeliverableImpact` 扫描增加缓存，摘要和引用列表有上限，文档 `read` 不再
  被误判为编辑，避免收尾闸门反复扫描未变化的目录。
- 未分页的 `Glob` 结果上限为 200，并返回明确的截断提示，不再静默淹没对话。
- 注入的项目上下文改为追加到当前用户消息，不再改写历史中的 system 消息。
  旧做法每轮都会破坏提示前缀，导致缓存命中率只有约 4%；追加方式保持供应商
  的提示缓存。
- 计费与 LLM 审计记录缓存命中/写入 token；Anthropic 主循环请求增加会话缓存
  断点。没有缓存价格的供应商仍按普通输入价格计费。

### 文档工具：大纲、范围读取与渲染

- `DocumentEditor` 新增 `operation=outline`，支持 DOCX、XLSX、PPTX、PDF、
  Markdown：标题、工作表与尺寸、幻灯片与备注、页数和结构统计，无需把全文
  塞进上下文。
- 读取支持页、幻灯片、工作表、行、段落范围，模型只取需要的部分。
- `operation=render` 通过 LibreOffice 把指定页渲染成 PNG 并返回
  `image_data_url`；支持视觉的模型直接收到图片，其他模型回退到文本提取与
  结构检查。
- PDF 文本优先使用 poppler `pdftotext -layout`，修复中文空格和命令空格丢失；
  纯 Go 解析器保留为回退。Aruhan 生成的 PDF 现在嵌入 ToUnicode CMap，中文
  可以复制、提取和校验。

### 权限与交互运行

- `--permission-mode=acceptEdits`、`bypassPermissions`、`planReview` 保留
  camelCase 拼写，重新可用。
- 注册 `DocumentEditor`、`DocumentConverter`、`TaskLedger`、`TodoWrite`、
  `Config`、`AskUser`，`acceptEdits` 不再把它们当作未知工具而静默拒绝文档
  任务。
- `query` 和管道模式没有审批界面，审批请求现在 2 秒后失败，不再每次等 60 秒；
  `acceptEdits`/`auto` 下 `FileWrite` 仍需审批，Git 破坏性操作仍会询问。

### 协作与桌面端

- peer 条目可以登记多个会话，任务可以定向到指定 peer 会话；没有匹配目标时
  保持 hold，不再投递给错误会话；收件箱支持按任务过滤。
- TaskLedger 按任务/运行隔离（含 ACP worker），并行任务不再共用一份完成度
  账本。
- goal 任务的账本目录改由 job id 解析（`.aruhan/runs/jobs/<id>`），长任务记录
  持久化 `GoalID`；CLI、daemon、scheduler、worker、TUI、digest、show 共用同一
  解析器。不带 `--job-id` 的手工 goal（含 TUI `/goal`）现在生成稳定的
  `manual_<hex>` ID 和独立 job scope，不再共用 `runs/current`。旧账本只用于
  升级前 `GoalID` 为空的记录，不做复制/迁移；新 goal 不会接管别的 goal 的
  未完成项。
- 子代理通过请求上下文继承父回合的 `LedgerDir`，子代理的 TaskLedger 写入父
  任务作用域，不再回退到 `runs/current`。goal 工具、收尾闸门和自动续跑读取
  同一个请求级目录。
- peer 会话清扫只移除同一工作区的会话；工作区为空的 CLI/TUI 注册在 Desktop
  同步后仍保留。
- 桌面端行内消息编辑器随内容自动增高，提供明确的保存/取消按钮和快捷键提示。

### 测试与文档

- 新增回归测试覆盖安装器引擎查找、缓存计费、上下文注入稳定性、文档范围
  读取/渲染/ToUnicode、权限模式、非交互审批、goal 任务与手工 goal 账本作用域、
  子代理账本继承以及 peer/账本作用域。
- 各端双语教程 PDF 与可编辑 Markdown 源已更新。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Setup-2.1.38-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-amd64-2.1.38-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Setup-2.1.38-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-CLI-Setup-2.1.38-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Aruhan-Desktop-Setup-2.1.38-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/Factory-Setup-2.1.38-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-windows-amd64-2.1.38-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-windows-arm64-2.1.38-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-darwin-amd64-2.1.38-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-darwin-arm64-2.1.38-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-amd64-2.1.38-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-linux-arm64-2.1.38-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.38/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.38 is a reliability release: a clean Windows install now finds its
engine immediately, long document tasks spend far fewer tokens, and the
document tools can read and render only the part of a file the model needs.

### Clean installs find the engine

- The desktop now checks the combined-installer layout directly:
  `<root>\aruhan.exe` and `<root>\CLI\aruhan.exe` are found even when the
  process started before Windows refreshed `PATH`/`ARUHAN_BINARY`. A fresh
  `Aruhan-Setup` install no longer opens in standalone mode with the
  "CLI binary not found" banner.
- Every Windows installer now broadcasts `WM_SETTINGCHANGE("Environment")`
  after writing environment values. New terminals and Start-menu apps see
  the new `PATH`, `ARUHAN_BINARY` and `ARUHAN_BIN` immediately instead of
  waiting for a sign-out. The broadcast is asynchronous, so an unresponsive
  window cannot stall the installer.
- The VS Code extension's external-CLI fallback now checks the real install
  locations: `%LOCALAPPDATA%\Aruhan`, `...\CLI`, `...\DesktopWails`,
  `...\desktop-wails` and `...\Factory\bin`. Older locations remain as
  compatibility fallbacks.
- The release instructions now state that the Linux/macOS desktop binary is a
  front end and needs the `aruhan` CLI in the same directory or on `PATH`.

### Long document tasks cost less

- The effective prompt window is capped at 200K tokens for models that
  advertise larger windows. `ARUHAN_CONTEXT_BUDGET` overrides the cap, and
  `0` disables it. Models with 128K/200K windows are unchanged.
- `TaskLedger` write actions (`add`/`claim`/`close`) now return only counts
  plus the changed item; only an explicit `list` returns the open set. With a
  40-item ledger a write response drops from about 8.1KB to 232–287B, and 40
  consecutive adds drop from about 168KB to 9.2KB. Previously every call
  re-sent the full ledger, which made it the largest source of repeated
  context in a long document run.
- `DeliverableImpact` scans are memoized, excerpts and reference lists are
  bounded, and a document `read` is no longer mistaken for an edit. This stops
  the stop gate from rescanning the same unchanged tree.
- Unpaginated `Glob` results are capped at 200 with an explicit truncation
  hint instead of silently flooding the transcript.
- Injected project context is appended to the current user message instead of
  rewriting a mid-history system message. The rewrite invalidated the prompt
  prefix on every turn; the append-only form preserves provider prompt caching.
- Billing and the LLM audit now record cache-hit and cache-write tokens, and
  Anthropic main-loop requests mark a conversation cache breakpoint. Providers
  without a cache price still bill at the normal input rate.

### Document tools: outline, ranges and rendering

- `DocumentEditor` gains `operation=outline` for DOCX, XLSX, PPTX, PDF and
  Markdown: headings, sheets and dimensions, slides and notes, page counts and
  structural counts, without dumping the whole file into context.
- Reads support page, slide, sheet, row and paragraph ranges, so the model can
  fetch only the section it needs.
- `operation=render` renders a page to PNG through LibreOffice and returns an
  `image_data_url`. Vision-capable models receive the image; other models
  fall back to text extraction and structural checks.
- PDF text extraction prefers poppler `pdftotext -layout`, which fixes spaced
  CJK text and lost spaces in commands; the pure-Go parser remains as a
  fallback. PDFs generated by Aruhan now embed a ToUnicode CMap, so Chinese
  text can be copied, extracted and verified.

### Permissions and interactive runs

- `--permission-mode=acceptEdits`, `bypassPermissions` and `planReview` keep
  their camelCase spelling and are accepted again.
- `DocumentEditor`, `DocumentConverter`, `TaskLedger`, `TodoWrite`, `Config`
  and `AskUser` are registered, so `acceptEdits` no longer treats them as
  unknown tools and silently denies document work.
- `query` and pipe mode have no approval UI. Approval requests there now fail
  after 2 seconds instead of waiting 60 seconds each; `FileWrite` still
  requires approval in `acceptEdits`/`auto`, and destructive Git tools still
  ask.

### Collaboration and desktop

- Peer entries can advertise multiple sessions, and tasks can be addressed to
  a specific peer session. A peer with no target holds instead of delivering
  to the wrong session; inbox filtering is task-aware.
- TaskLedger scope is per task/run, including ACP workers, so parallel work
  no longer shares one completion ledger.
- Goal jobs now resolve their ledger from the job id
  (`.aruhan/runs/jobs/<id>`), and long-run records persist `GoalID`. The CLI,
  daemon, scheduler, worker, TUI, digest and show commands all use the same
  resolver. Manual goals started without `--job-id` (including TUI `/goal`)
  now receive a stable `manual_<hex>` id and their own job scope instead of
  sharing `runs/current`. The legacy ledger is used only for pre-upgrade
  records whose `GoalID` is empty, with no copy or migration; a new goal never
  adopts another goal's open items.
- Subagents inherit the parent turn's `LedgerDir` through the request context,
  so a child's TaskLedger writes to the parent's task scope instead of
  `runs/current`. Goal tools, the stop gate and continuation read the same
  request-scoped directory.
- Peer session sweeps only remove sessions from the same workspace; CLI/TUI
  registrations with an empty workspace survive Desktop syncs.
- The desktop inline message editor grows with its content and has explicit
  Save/Cancel controls and a keyboard hint.

### Tests and docs

- New regression tests cover the installer engine lookup, cache accounting,
  context-injection stability, document ranges/render/ToUnicode, permission
  modes, non-interactive approvals, goal-job and manual-goal ledger scope,
  subagent ledger inheritance, and peer/ledger scoping.
- The bilingual tutorial PDFs and their editable Markdown sources were
  refreshed for every surface.

</details>
