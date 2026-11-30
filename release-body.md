# Aruhan v2.1.39

**Release date / 发布日期：2026-11-30** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.39/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.39)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.39)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Setup-2.1.39-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-amd64-2.1.39-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Setup-2.1.39-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-CLI-Setup-2.1.39-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Desktop-Setup-2.1.39-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Factory-Setup-2.1.39-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-windows-amd64-2.1.39-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-windows-arm64-2.1.39-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-darwin-amd64-2.1.39-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-darwin-arm64-2.1.39-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-amd64-2.1.39-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-arm64-2.1.39-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.39 是任务边界与更新链路版本。新的用户消息或 peer 消息不会仅因为旧账本
仍有未完成项就自动接管旧任务；用户可以查看、选择和恢复 parked work。本版还
加入可校验的更新下载与 CLI、TUI、Desktop、VS Code、Factory 控制台启动提示，
并让 TaskLedger 支持机器校验项、Factory 站点使用独立账本。

### 任务边界与续跑

- **work registry。** 每个任务有稳定的 work id，以及独立的账本、todo 桶和
  longrun 断点，位于 `.aruhan/works/`。同一对话可以有多个 parked work，一个
  任务的未完成项不会阻塞或续跑另一个任务。
- **bounded turn。** 新的用户提示或 peer 消息默认是有界回合：历史可读作
  上下文，但旧任务的 open work 只是基线，不是本回合的义务。只有显式续跑
  （`继续`、`intent=continue`、已选择 work、结构化 peer task）才进入长任务
  路径。
- **未回答的用户回合归入历史。** 上一轮用户消息没有 assistant 回复时，下一个
  有界回合会明确把它标为已中断的历史，而不是静默继续执行。
- **parked work 选择器。** `work.list` / `work.select`、`aruhan works`、
  TUI/REPL 的 `/works`、Desktop 的 Parked Work 视图、VS Code quick pick 和
  命令面板读取同一份注册表。Desktop 卡片支持一键“继续”：选中 work、切换到
  对应任务并入队显式 `继续`。
- **模糊回滚在模型前拦截。** 没有 commit、轮次或文件目标的祈使式回滚，会在
  交互端弹出阻塞式 AskUser 卡片；用户给出目标后写入
  `<destructive-action-gate>` 并限定范围，取消则明确禁止回滚。“怎么回滚”
  “不要回滚”“写一个 rollback 脚本”之类提问、否定或提及不会触发。peer、
  goal、后台和非交互回合不弹卡，避免无人应答时挂起。
- **工具按任务作用域。** 工具上下文跟随当前请求的 work，而不是进程单例
  agent。TaskLedger 与 TodoWrite 写入所选 work 的作用域；压缩后的 task anchor
  只列出当前 work 的未完成项。

### peer 协作

- **结构化 intent 与 refs。** peer 信封可携带
  `intent=chat|new|continue|rollback|inspect` 与
  `message|turn|commit|file|work|task` refs。普通文本（如“你好”）仍是有界
  消息；只有 `kind=task intent=continue` 才能续跑指定任务。
- **接收端校验 refs。** `file`、`commit`、`work`、`task` 在开跑前校验；缺失、
  越界或未知引用返回 `invalid_refs`，不启动模型回合。`message`、`turn` 没有
  跨进程持久查找，继续作为模型判断的提示。
- **每 peer 信任策略。** `peers/policy.json` 按 peer 保存
  `auto_turn`、`continue`、`stop`，默认 allow/allow/deny；设置里的 Peer Trust
  编辑同一份策略，daemon/TUI/REPL/ACP 在开轮前执行。停/取消的无头覆盖仍是
  `ARUHAN_PEER_CONTROL=1`。
- **控制与回执。** `stop`/`cancel` 不启动模型；`hold` 留在信箱；
  `accept`/`refuse` 仅确认。发送方在线时，Desktop/IDE、REPL、TUI、ACP 会把
  审批状态回执发给发送方。

### TaskLedger 与 Factory

- **机器校验项。** TaskLedger 项可带显式 `verify_cmd`，只执行该命令；散文式
  verify 断言绝不作为 shell 命令执行。opt-in 的 goal 闸门在命令失败时阻塞，
  并在账本锁下写回状态与证据。
- **不重复校验。** 已通过的 `verify_cmd` 项不会在每个 goal 回合重跑，除非
  命令变化；失败、过期、未校验项仍会执行。
- **Factory 站点独立账本。** 站点使用 `run-<id>/stations/<station>`，同一 run
  的串行站点不再互相看到未完成项。goal 使用 `runs/jobs/<id>`，交互工作使用
  自己的 work 作用域，启动 goal 不再归档共享的交互账本。

### 可校验更新与提示

- `aruhan update [--check] [--product …]` 按发行版选择发布资产，下载后用发布
  清单或供应商 digest 校验 SHA-256；清单缺失或不匹配时失败关闭。它先于试用期
  闸门运行，过期构建仍可升级。
- Desktop 设置可以下载安装包，但不会执行它。
- TUI/REPL 最多每 24 小时检查一次对应发行版的发布源并打印启动提示；VS Code
  激活时显示 Download / Later；Factory 控制台显示横幅。
  `ARUHAN_NO_UPDATE_CHECK=1` 可关闭。
- Gitee 发布 API 不返回 `html_url` 时，现在会按仓库和 tag 构造可用的发行版
  发布页链接，不再给出空下载目标。

### 验证

- Go 构建、query/peer/ledger/Factory 单测、Desktop 前端测试和 VS Code 扩展
  构建通过。
- 两个 work 的真实 Desktop 压缩（`COMPACTION_E2E_PASS`）、真实 Factory ACP
  站点（`FACTORY_STATION_SMOKE_PASS`）、goal/work 账本作用域 harness、真实
  Desktop 更新下载（`UPDATE_DOWNLOAD_E2E_PASS`）均使用本地 mock 通过，无付费
  模型调用。
- VS Code 真实窗口、TUI、REPL、Factory 控制台的更新提示已用低版本 fixture
  检查；Gitee 下载目标已实测。

### 已知问题与升级说明

- Windows 二进制仍未签名，首次运行可能出现 SmartScreen 提示。
- 多 work 对话中的模糊指代（“那个/它”）仍由模型先询问，而不是强制弹出
  选择器；工作选择器是显式路径。该项是 P2 观察项，不阻塞本版本。
- peer 的 `message`/`turn` refs 只是提示；需要接收端校验时请使用 `file`、
  `commit`、`work` 或 `task` refs。
- 跨次版本升级 Factory 前请备份数据库。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Setup-2.1.39-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-amd64-2.1.39-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Setup-2.1.39-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-CLI-Setup-2.1.39-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Aruhan-Desktop-Setup-2.1.39-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/Factory-Setup-2.1.39-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-windows-amd64-2.1.39-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-windows-arm64-2.1.39-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-darwin-amd64-2.1.39-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-darwin-arm64-2.1.39-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-amd64-2.1.39-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-linux-arm64-2.1.39-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.39/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.39 is a task-boundary and update-path release. A new message or peer
message no longer inherits an old unfinished task merely because its ledger is
still open; users can see, select, and resume parked work explicitly. The
release also adds verified update downloads and startup notices across the CLI,
TUI, Desktop, VS Code and Factory console, plus machine-verifiable TaskLedger
items and per-station Factory ledger scopes.

### Task boundaries and continuation

- **Work registry.** Each task now has a stable work id and its own ledger,
  todo bucket and long-run checkpoint under `.aruhan/works/`. A conversation
  can hold several parked works without one task's open items blocking or
  resuming another.
- **Bounded turns.** A new user prompt or peer message is a bounded turn by
  default: history is readable as context, but the old task's open work is a
  baseline, not an obligation. Only an explicit continuation — `继续`,
  `intent=continue`, a selected work, or a structured peer task — enters the
  long-run path.
- **Interrupted user turns are history.** If the previous user message never
  received an assistant reply, the next bounded turn names it as interrupted
  history instead of silently continuing it.
- **Parked-work selectors.** `work.list` / `work.select`, `aruhan works`, the
  TUI/REPL `/works` command, the Desktop Parked Work view, the VS Code quick
  pick and the command palette all read the same registry. The Desktop card
  has one-click Resume, which selects the work, switches to its task and
  enqueues an explicit `继续`.
- **Ambiguous rollback is blocked before the model runs.** An imperative
  rollback without a commit, turn or file target opens a blocking AskUser card
  on interactive surfaces. A supplied target is scoped into a
  `<destructive-action-gate>`; cancel explicitly forbids any rollback.
  Questions, negations and mere mentions (“how do I roll back”, “write a
  rollback script”) do not trigger the card. Peer, goal, background and
  non-interactive turns are excluded so an unattended request cannot wait for
  a human who is not there.
- **Task-scoped tools.** Tool context now follows the request's work, not the
  process singleton agent. TaskLedger and TodoWrite write to the selected
  work's scope, and the post-compaction task anchor lists only that work's
  open items.

### Peer collaboration

- **Structured intent and refs.** Peer envelopes can carry
  `intent=chat|new|continue|rollback|inspect` and refs for
  `message|turn|commit|file|work|task`. Plain text such as “你好” stays a
  bounded message; only `kind=task intent=continue` can resume the targeted
  task.
- **Receiver-side ref checks.** `file`, `commit`, `work` and `task` refs are
  verified before a turn starts. Missing, escaping or unknown refs return
  `invalid_refs` and never start a model turn. `message` and `turn` remain
  model-evaluated hints because there is no durable cross-process lookup.
- **Per-peer trust.** `peers/policy.json` stores `auto_turn`, `continue` and
  `stop` per peer; the defaults are allow/allow/deny. Settings → Peer Trust
  edits the same policy, and daemon/TUI/REPL/ACP enforce it before starting a
  turn. `ARUHAN_PEER_CONTROL=1` remains the headless override for stop/cancel.
- **Control and receipts.** `stop`/`cancel` never start a model turn; `hold`
  stays in the inbox; `accept`/`refuse` acknowledge it. Approval states are
  forwarded back to the sender as status receipts on Desktop/IDE, REPL, TUI and
  ACP when the sender is still online.

### TaskLedger and Factory

- **Machine-verifiable items.** TaskLedger items accept an explicit
  `verify_cmd`; only that command is executed. Prose assertions are never run
  as shell commands. The opt-in goal gate blocks on a failed command and writes
  status/evidence back under the ledger lock.
- **No repeated verification.** A passed `verify_cmd` item is not re-run on
  every goal turn unless its command changes; failed, stale and unverified
  items still run.
- **Per-station Factory ledgers.** Factory stations use
  `run-<id>/stations/<station>` scopes, so serial stations in one run no longer
  see each other's open items. Goal jobs keep `runs/jobs/<id>`, interactive
  work keeps its work scope, and the shared interactive ledger is never
  archived by starting a goal.

### Verified updates and notices

- `aruhan update [--check] [--product …]` selects the edition-scoped release
  asset, downloads it, verifies SHA-256 from the release manifest or provider
  digest, and fails closed on a missing or mismatched checksum. It runs before
  the trial gate so an expired build can still upgrade.
- Desktop Settings can download the installer without executing it.
- TUI and REPL check the edition's release feed at most once per 24 hours and
  print a startup hint; VS Code shows an activation notice with Download and
  Later; the Factory console shows a banner. `ARUHAN_NO_UPDATE_CHECK=1` opts
  out.
- Gitee release API responses without `html_url` now produce a working
  edition-scoped release link instead of an empty download target.

### Verification

- Go build, query/peer/ledger/Factory unit tests, Desktop frontend tests and
  the VS Code extension build pass.
- Real Desktop compaction across two works (`COMPACTION_E2E_PASS`), a real
  Factory ACP station (`FACTORY_STATION_SMOKE_PASS`), the goal/work ledger
  scope harness, and the real Desktop update download
  (`UPDATE_DOWNLOAD_E2E_PASS`) passed with local mocks and no paid model calls.
- The real VS Code window, TUI, REPL and Factory console update notices were
  checked against a low-version fixture; the Gitee download target was verified.

### Known issues and upgrade notes

- Windows binaries remain unsigned; SmartScreen may warn on first run.
- Multi-work conversations with an ambiguous back-reference (“那个/它”) still
  ask the model to clarify rather than forcing a selector. The work selector is
  the explicit path; this is a deliberate P2 observation item, not a release
  blocker.
- Peer `message`/`turn` refs are hints only; use `file`, `commit`, `work` or
  `task` refs when a peer needs a receiver-verified target.
- Back up the Factory database before upgrading across minor versions.

</details>
