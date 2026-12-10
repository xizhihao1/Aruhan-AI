# Aruhan v2.1.43

**Release date / 发布日期：2026-12-10** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.43/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.43)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.43)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Setup-2.1.43-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-amd64-2.1.43-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Setup-2.1.43-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-CLI-Setup-2.1.43-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Desktop-Setup-2.1.43-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Factory-Setup-2.1.43-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-windows-amd64-2.1.43-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-windows-arm64-2.1.43-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-darwin-amd64-2.1.43-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-darwin-arm64-2.1.43-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-amd64-2.1.43-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-arm64-2.1.43-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.43 让 Aruhan 把已经开始的任务做完。新消息属于旧任务时，模型会把这一轮
绑定到该任务并继续其未完成项；消息与旧任务无关时则开新任务，旧任务保持
parked。交互式回合在仍有机器可核的未完成项时会自动续跑，用户不必再反复输入
“继续”。

### 模型驱动的任务绑定

- 每个交互回合都会收到本工作区未完成任务的紧凑 `<task-index>`（目标、状态、
  前几项 open item），由模型判断当前消息是否延续其中某个任务。
- 三个控制工具：`BindWork(work_id)` 在任何修改前接管任务，`InspectWork(work_id)`
  只读回答不接管，`UnbindWork()` 撤销本回合此前的绑定。
- 绑定会把账本、待办作用域和 StopGate 切换到目标任务；为本回合创建的
  provisional work 变为 `superseded`，永不再恢复。已经产生副作用后拒绝绑定/
  解绑，避免把已发生的修改静默改记到别的任务。
- 无关消息、问候、问题与回滚不会继承旧任务的未完成项。Open work 只是证据，
  不是执行授权。

### 透明自动续跑

- bounded 回合不再把上一任务的未完成项当作义务；已绑定或新任务自己的未完成项
  才会让回合继续。
- 首轮之后的轮次会标记为 continuation，不再重新安装“新任务”基线与指令，
  避免把刚做完的工作降级为“历史”。
- 预算保持明确：基础 12 轮、最多 2 次进展扩展、30 分钟墙钟；连续两轮没有
  机器可核进展即停止。用户中断是终态。

### 跨端连续性

- `task_id`/`session_id` 都为空的 work（注册表引入前、CLI 创建、导入/预置记录）
  视为 workspace 全局任务：Desktop、VS Code、ACP、CLI 都能看到并绑定。首次显式
  “继续”或 `BindWork` 会把当前 task/session 写回该记录，之后其它会话不能再接管。
- peer 纯文本、子代理、goal、Factory 保持隔离：不注入任务索引、不提供绑定控制器、
  不继承用户任务。

### 交互细节

- 绑定/解绑提示走 i18n（`work.bind.notice`、`work.unbind.notice`），英文界面不再
  出现硬编码中文。
- 显式“继续”优先于问候前缀：“你好，继续”会续跑。
- “你好，帮我看下”这类短问候+指令不再被误判为闲聊而丢掉工具。

### 验证

- `scripts/ci.sh --fast`：gofmt、build、vet、全量 Go 测试、plan-check、i18n 全部通过。
- PTY 回归：无需第二次用户输入自动续跑、短跟进绑定 parked 任务、新任务不绑定。
- 真实模型 TUI 测试：不含“继续”的跟进成功绑定旧任务。
- 真实模型 Desktop 屏幕操作测试（真实鼠标/键盘）：只发送一次
  “please optimize the logout flow again”，UI 出现 `BindWork` 工具卡，绑定旧任务，
  带证据关闭预置账本项、修改源文件，target 变为 `done`、provisional 变为
  `superseded`，全程没有澄清提问。
- brand gate 与 CN/INTL i18n 门禁通过。

### 已知问题与升级说明

- Windows 二进制与安装包仍未签名；SmartScreen 可能提示。
- 带问号的请求（“为什么还失败？”）会按只读 inspect 处理。模型可在同一轮绑定并
  修复，但该轮不进入自动续跑循环；剩余项保持 parked，等待下一条消息。
- background/cron 任务仍是单轮，尚未接入自动续跑。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Setup-2.1.43-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-amd64-2.1.43-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Setup-2.1.43-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-CLI-Setup-2.1.43-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Aruhan-Desktop-Setup-2.1.43-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/Factory-Setup-2.1.43-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-windows-amd64-2.1.43-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-windows-arm64-2.1.43-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-darwin-amd64-2.1.43-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-darwin-arm64-2.1.43-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-amd64-2.1.43-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-linux-arm64-2.1.43-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.43/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.43 makes Aruhan finish what it started. When a new message belongs to an
existing task, the model binds the turn to that task and continues its open
items; when the message is unrelated, it starts a new task and leaves the old
one parked. Interactive turns now continue autonomously while machine-checkable
work remains, so users no longer have to type “continue” again and again.

### Model-driven task binding

- Each interactive turn receives a compact `<task-index>` of this workspace's
  open tasks (goal, status, first open items). The model decides whether the
  message continues one of them.
- Three control tools: `BindWork(work_id)` takes over a task before any edit,
  `InspectWork(work_id)` answers questions without taking it over, and
  `UnbindWork()` undoes a binding made earlier in the same turn.
- Binding switches the ledger, todo scope and stop gate to the target task;
  the provisional work created for the turn becomes `superseded` and is never
  resumed. After a side-effecting tool has run, binding/unbinding is refused
  so effects are not silently re-attributed.
- Unrelated messages, greetings, questions and rollbacks never inherit an old
  task's open work. Open work is evidence, not authority.

### Transparent auto-continue

- A bounded turn no longer treats the previous task's items as obligations;
  a bound or new task's own open items keep the turn alive.
- Rounds after the first are marked as continuations, so they do not re-install
  the “new task” baseline and directive that would demote the work just done.
- Budgets stay explicit: 12 base continuation rounds, up to 2 progress
  extensions, a 30-minute wall clock, and a stop after two rounds with no
  machine-checkable progress. User interruption is final.

### Cross-surface continuity

- Works with no `task_id`/`session_id` (records created before the work
  registry, by the CLI, or imported/seeded) are workspace-global: Desktop,
  VS Code, ACP and the CLI can all see and bind them. The first explicit
  continuation or `BindWork` claims them for the current task/session, so a
  different conversation cannot take them over afterwards.
- Peer plain text, subagents, goal jobs and Factory stations are isolated:
  no task index, no binding controller, no inherited user task.

### Interaction polish

- Binding and unbinding notices are localized (`work.bind.notice`,
  `work.unbind.notice`) instead of hard-coded Chinese in an English UI.
- An explicit continuation wins over a greeting prefix: “你好，继续” resumes.
- A short greeting-prefixed instruction (“你好，帮我看下”) is no longer
  misclassified as small talk and stripped of its tools.

### Verification

- `scripts/ci.sh --fast`: gofmt, build, vet, all Go tests, plan-check and
  i18n guard all pass.
- PTY regressions: automatic continuation without a second user prompt,
  binding a parked task from a short follow-up, and a new task not binding.
- Real-provider TUI test: a follow-up with no “continue” phrase bound the
  parked task.
- Real-provider Desktop screen test with real mouse and keyboard: one prompt
  (“please optimize the logout flow again”) produced a visible `BindWork`
  tool card, bound the parked task, closed its seeded ledger item with
  evidence, edited the source file, marked the target `done` and the
  provisional work `superseded`, with no clarifying question.
- Brand gate and the CN/INTL i18n guards pass.

### Known issues and upgrade notes

- Windows binaries and installers are still unsigned; SmartScreen may warn.
- A request phrased as a question (“why does it still fail?”) is treated as a
  read-only inspection turn. The model may bind and fix it in the same turn,
  but that turn does not enter the auto-continue loop; remaining items stay
  parked for the next message.
- Background/cron tasks still run a single round and do not auto-continue yet.

### Tutorials / 教程

Bilingual PDF tutorials for every surface / 各端中英双语 PDF 教程：

| Surface | English | 中文 |
|---|---|---|
| CLI / REPL | [aruhan-cli-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-cli-en.pdf) | [aruhan-cli-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-cli-zh.pdf) |
| TUI | [aruhan-tui-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-en.pdf) | [aruhan-tui-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-tui-zh.pdf) |
| Desktop | [aruhan-desktop-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-en.pdf) | [aruhan-desktop-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-desktop-zh.pdf) |
| VS Code | [aruhan-vscode-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-vscode-en.pdf) | [aruhan-vscode-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-vscode-zh.pdf) |
| Factory | [aruhan-factory-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-factory-en.pdf) | [aruhan-factory-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.43/aruhan-factory-zh.pdf) |

</details>
