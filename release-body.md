# Aruhan v2.1.40

**Release date / 发布日期：2026-12-01** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.40/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.40)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.40)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Setup-2.1.40-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-amd64-2.1.40-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Setup-2.1.40-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-CLI-Setup-2.1.40-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Desktop-Setup-2.1.40-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Factory-Setup-2.1.40-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-windows-amd64-2.1.40-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-windows-arm64-2.1.40-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-darwin-amd64-2.1.40-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-darwin-arm64-2.1.40-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-amd64-2.1.40-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-arm64-2.1.40-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.40 是一次 token 成本版本。它消除了各端每次模型调用都在支付的确定性
浪费，加入请求级分项记账，并在付费 A/B 暴露质量/成本问题后，继续把更激进的
上下文实验保持默认关闭。教程手册和 PDF 已刷新，废弃的开放平台资产已移除。

### 降低固定请求成本

- **系统提示只发一份。** OpenAI 兼容请求不再在 `Messages` 里重复携带 canonical
  system 提示；实测主请求从约 134 KB 降到约 101 KB（不含历史）。
- **一次性运行跳过缓存预热。** `aruhan query` 与管道单次运行在自动前缀缓存
  provider 上不再多付一次 warmup 请求；daemon/TUI 保留预热；Anthropic 在
  首请求成本/延迟测量完成前继续保留。
- **记忆提取批量化。** 回合后学习使用持久 pending 队列，多轮合并、退出时
  flush，硬杀后也能补跑。
- **Token 四项记账。** 新输入、缓存命中、缓存写、输出四个桶贯通 provider
  usage、查询结果、daemon 事件、`/status`、TUI、Desktop 与 VS Code；CI
  对 system/tools 固定字节设上限。

### 减少无效模型工作

- **连续全失败早停。** 连续 3 批工具调用全部失败即停止自动续行，不再烧到
  配额边界；保留 no-progress 原因和退出说明。
- **WrapUp 按证据分级。** 只做本地只读检索的回合不再为写结论多跑一轮；写文件、
  跑命令、委派、网页调研、定时任务和向用户提问仍需回合记录。
- **技能正文只注入一次。** 最近历史已包含的技能正文不再拼进每条新用户消息；
  压缩移除后会重新注入。

### 可靠的本机 peer 消息

- `ListAgents` 新增 `self` 块：name、PID、peer id、surface，以及 Desktop/IDE
  多任务进程的全部可寻址任务；note 明确当前会话被排除。模型不会再把自己的
  `tasklist` PID 当成未注册的第三个会话。
- REPL/TUI 新增 `/peer list`、`/peer whoami`、`/peer send [--task <id>]
  <name> <message>`。确定性发送不经过模型选目标；Desktop/IDE 多任务目标仍需
  `--task`，TUI/CLI/Factory 单任务目标不需要。
- peer 消息仍是上下文，不是用户授权：可以读取和回复，但只有本端用户能授权
  执行工具动作。

### 可选上下文控制（默认关闭）

- `ARUHAN_DYNAMIC_TOOLS=1`：请求只保留编码/契约核心，其余工具通过
  `ToolSearch` 发现。非空、小结果集的搜索命中会提升进下一轮请求，回合结束重置。
- `ARUHAN_COMPACT_PROMPT=1`：去掉体积较大的 Cross-domain 静态段。
- `ARUHAN_COMPACT_TOOL_DESC=1`：工具描述截断到 400 字符，参数 schema 不变。
- `ARUHAN_COST_PROFILE=low|cheap`：上下文上限降到 80K；显式
  `ARUHAN_CONTEXT_BUDGET` 优先。

这些开关默认关闭。付费 A/B 表明动态分层对单文件代码任务有帮助，但对 docx
生成是净亏损，并会增加多文件任务的工具调用；提示/描述裁剪在代码任务约省
15%，文档任务只省 2–6%。

### 文档与仓库

- CLI、Desktop、Factory、TUI、VS Code 教程已按 2.1.39 的 work registry、
  peer intent/信任、更新校验和 parked work 刷新；全部 PDF 重新生成。
- 删除废弃的 `open-platform/` 专家包与评测资产。
- PDF 构建输入和生成物归档到 `artifacts/` 以便复现；浏览器 profile 和
  Python 字节码不入库。

### 验证

- `scripts/ci.sh --full`：全量 Go 测试、build/vet、plan-check、i18n、
  govulncheck、npm audit、web 172 测试 + 构建、Playwright 33 项 E2E、
  VS Code 35/48/77 检查、Desktop Go 测试、Desktop 前端 68 文件/359 测试。
- CN edition `go build -tags edition_cn ./...` 通过。
- DeepSeek Flash 真实付费 A/B 覆盖单文件修复、多文件修复、docx 生成和网页
  调研；完成的运行全部成功，动态分层的 docx 回归在发布前被发现并修复。
- 真实双 PTY TUI 测试启动两个独立 home、共享注册表的会话，在 A 输入
  `/peer whoami` 与 `/peer send`，断言 B 打印 peer message 并开始回合；
  原有 TUI 唤醒/队列 PTY 测试也通过。
- 请求形状实测：默认主请求约 103 KB；提示裁剪约 96 KB；全开约 42 KB，
  不含 ToolSearch 往返成本。

### 已知问题与升级说明

- Windows 二进制与安装包仍未签名；SmartScreen 可能提示。
- 动态工具分层为实验能力，保持默认关闭；P2 开关目前只有环境变量，没有
  Settings UI。
- 未跑完整 5 任务/30 轮长会话 A/B；部分 A/B 已足以维持 P2 默认不变。
- Anthropic 缓存预热保留，等待首请求延迟/成本测量。
- 跨 minor 版本升级前请备份 Factory 数据库。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Setup-2.1.40-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-amd64-2.1.40-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Setup-2.1.40-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-CLI-Setup-2.1.40-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Aruhan-Desktop-Setup-2.1.40-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/Factory-Setup-2.1.40-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-windows-amd64-2.1.40-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-windows-arm64-2.1.40-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-darwin-amd64-2.1.40-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-darwin-arm64-2.1.40-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-amd64-2.1.40-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-linux-arm64-2.1.40-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.40/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.40 is a token-cost release. It removes deterministic request waste that
every surface paid on every model call, adds request-level token accounting,
and keeps the more aggressive context experiments off by default after paid
A/B exposed quality and cost regressions. Tutorial manuals and PDFs are
refreshed, and the retired open-platform assets are removed.

### Lower fixed request cost

- **The canonical system prompt is sent once.** OpenAI-compatible requests no
  longer carry a second copy of the system prompt inside `Messages`; the
  measured main request drops from about 134 KB to about 101 KB before history.
- **One-shot runs skip the cache warmup.** `aruhan query` and piped one-shot
  runs no longer pay a separate warmup request on providers with automatic
  prefix caching. Daemon/TUI sessions keep the warmup; Anthropic keeps it until
  its first-request trade-off is measured.
- **Memory extraction is batched.** Post-turn learning uses a persistent
  pending queue, batches multiple turns, flushes on shutdown, and survives a
  hard kill without losing the batch window.
- **Token accounting is split into four buckets.** New input, cache hit, cache
  write and output are carried through provider usage, query results, daemon
  events, `/status`, the TUI, Desktop and VS Code. CI guards the fixed
  system/tools byte overhead.

### Less wasted model work

- **Repeated all-failure batches stop early.** Three consecutive tool batches
  with no successful result stop the auto-continue loop instead of burning to
  the quota boundary; the no-progress reason and exit note are preserved.
- **WrapUp is graded by evidence.** A turn that only performed local read-only
  lookups no longer gets an extra model round-trip solely to record a
  narrative. File writes, commands, delegation, web research, cron and user
  questions still require the turn record.
- **Active skill text is injected once.** A skill body already present in
  recent history is not appended again to every new user message; it is
  re-injected after compaction removes it.

### Reliable local peer messaging

- `ListAgents` now returns a `self` block with name, PID, peer id, surface and
  every addressable task for multi-task Desktop/IDE processes, plus a note that
  the current session is excluded. This prevents a model from mistaking its own
  `tasklist` PID for an unregistered third session.
- REPL/TUI gain `/peer list`, `/peer whoami` and `/peer send [--task <id>]
  <name> <message>`. This deterministic path bypasses model target selection;
  Desktop/IDE multi-task targets still require `--task`, while TUI/CLI/Factory
  single-task targets do not.
- Peer messages remain context, not user authority: a received message can be
  read and answered, but only the local user can authorize a tool action.

### Opt-in context controls (default off)

- `ARUHAN_DYNAMIC_TOOLS=1` keeps only the coding/contract core in the request
  and defers the rest behind `ToolSearch`. Tools found by a non-empty, small
  search are promoted into the next request, then reset at the next turn.
- `ARUHAN_COMPACT_PROMPT=1` omits the large Cross-domain static section.
- `ARUHAN_COMPACT_TOOL_DESC=1` clips tool descriptions to 400 characters;
  parameter schemas are unchanged.
- `ARUHAN_COST_PROFILE=low|cheap` lowers the context cap to 80K; an explicit
  `ARUHAN_CONTEXT_BUDGET` still wins.

These remain off by default. Paid A/B found that dynamic tiering helps
single-file code tasks but is a net loss for docx generation and increases tool
calls on multi-file work; the prompt/description controls saved about 15% on
code but only 2–6% on document tasks.

### Documentation and repository

- CLI, Desktop, Factory, TUI and VS Code tutorials are refreshed for the 2.1.39
  work registry, peer intents/trust, verified updates and parked work; all
  PDFs are regenerated.
- The retired `open-platform/` expert packages and evaluation assets are
  removed.
- PDF build inputs and generated outputs are archived under `artifacts/` for
  reproducibility; browser profiles and Python bytecode are ignored.

### Verification

- `scripts/ci.sh --full`: all Go tests, build/vet, plan-check, i18n,
  govulncheck, npm audit, web 172 tests + build, Playwright 33 E2E, VS Code
  35/48/77 checks, Desktop Go tests and Desktop frontend 68 files/359 tests.
- CN edition `go build -tags edition_cn ./...` passes.
- Real paid A/B on DeepSeek Flash covered single-file fix, multi-file fix, docx
  generation and web research; all completed runs succeeded, and the dynamic
  tier's docx regression was found and fixed before this release.
- A real two-PTY TUI test starts two sessions with separate homes and a shared
  registry, types `/peer whoami` and `/peer send` into A, and asserts B prints
  the peer message and starts a turn. Existing TUI wake/queue PTY tests pass.
- Request-shape measurements: default main request about 103 KB; compact
  prompt about 96 KB; all opt-ins about 42 KB, excluding ToolSearch round-trip
  cost.

### Known issues and upgrade notes

- Windows binaries and installers remain unsigned; SmartScreen may warn on
  first run.
- Dynamic tool tiering is experimental and stays default-off. There is no
  Settings UI for the P2 switches yet; they are environment variables.
- The full five-task/30-turn long-session A/B was not run; the partial A/B was
  sufficient to keep the P2 defaults unchanged.
- Anthropic cache warmup is intentionally retained pending first-request
  latency/cost measurement.
- Back up the Factory database before upgrading across minor versions.

</details>
