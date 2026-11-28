# Aruhan v2.1.36

**Release date / 发布日期：2026-11-28** · [CN checksums / 国内版校验和](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.36/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.36)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.36)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Setup-2.1.36-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-amd64-2.1.36-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Setup-2.1.36-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-CLI-Setup-2.1.36-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Desktop-Setup-2.1.36-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Factory-Setup-2.1.36-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-windows-amd64-2.1.36-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-windows-arm64-2.1.36-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生应用；headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-darwin-amd64-2.1.36-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-darwin-arm64-2.1.36-cn.tar.gz) |
| Linux | 桌面应用 | headless 二进制，启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-amd64-2.1.36-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-arm64-2.1.36-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.36 把请求超时做成显式、可配置、且能被正确上报的机制；移除了几处会
静默截断正常长任务的硬上限；同时修复了一个让 agent 根本无法调用 MCP 工具
的分发缺陷。

### 可配置的 per-request 超时

`aruhan.json` 新增共享 `timeouts` 段（毫秒）。加载时会规范化：0 表示内置
默认，每个字段都会夹到安全范围，并修复互相矛盾的值（预警早于空闲、空闲
小于硬上限、重试/排队预算小于硬上限）。修改后下一次请求即生效，无需重启
daemon。桌面端收到 `config.changed` 后会清空并重新拉取超时契约；VS Code
按需惰性读取。无论客户端缓存如何，daemon 对每个客户端都按同一份快照执行。

```json
{
  "timeouts": {
    "first_token_ms": 600000,
    "stream_idle_ms": 600000,
    "stream_hard_limit_ms": 1200000,
    "debate_stream_hard_limit_ms": 5400000,
    "queue_wait_ms": 120000,
    "llm_retry_budget_ms": 600000,
    "mcp_connect_ms": 30000,
    "mcp_call_ms": 30000,
    "provider_http_ms": 120000
  }
}
```

首 token、流空闲、slow 预警、普通/辩论硬上限、排队等待、LLM 重试预算、
MCP 默认预算和 provider HTTP 兜底都读取这份快照。桌面、VS Code 与 daemon
通过既有的 `config.timeouts` / `/api/runtime/contract` 拿到实际生效值。

### MCP 调用真正可用，且有真实预算

- `MCP` 工具 schema 现在声明 `tool`、`args`、`timeout`。此前 `action=call`
  会被参数过滤器静默丢掉，agent 根本无法调用服务器工具。
- 每个 MCP server 支持 `connectTimeoutSec` 和 `callTimeoutSec`（1–3600 秒）。
  实际预算取 server 配置与调用方 ctx 的较短者；engine 更长的工具预算不能再
  覆盖 server 的显式上限。
- HTTP、SSE、stdio 三种传输遵循同一规则。旧的 HTTP 绝对 30 秒上限和 stdio
  固定等待已移除；30 秒只作为未配置时的默认值。
- 调用级超时现在是明确的 `mcp call timed out` 错误。manager 不会在超时后
  重连并再次调用工具，避免重复副作用。桌面 `mcp.connect` RPC 预算从 10 秒
  提升到与 daemon 一致的 30 秒。

### Provider 请求

- `provider.timeout_ms` 真正夹到文档承诺的 1000–300000ms，不再只处理负值。
- 共享 Transport 的 `ResponseHeaderTimeout` 从 60s 提升到 180s。它才是真正
  的上限：DeepSeek 等 catalog 配置的 180s 此前永远到不了。
- 非流式调用在调用方没有 deadline 时受 LLM 重试预算约束，避免内层 HTTP
  重试叠加成数十分钟。
- 用户对内置供应商的 `streamIdleTimeoutSec` 覆盖现在会保留，不再被 catalog
  合并静默丢弃。

### 超时按超时上报

内部计时器取消流时，daemon 会记录原因（`first_token`、`stream_idle`、
`queue_timeout`），并下发带 `timeout_kind` 的结构化 timeout 收尾，而不是
误报成用户取消。后台任务会以 `status: "timeout"` 加同一原因落盘，轮询客户端
可以区分"用户停止"和"等待超时"。

### 工具与子代理预算

- `SpeechToText`（3 分钟）、`WebFetch`（2 分钟）、`WebSearch`（90 秒）、
  `GitFetch`（90 秒）、`OCR`（2 分钟）、`LSP`（2 分钟）补齐显式 hint；
  只读工具默认的 60 秒此前会误杀正常任务。
- `tool_timeouts` 夹到 1 秒–20 分钟，与模型显式 timeout、命令预算的天花板
  一致。
- `run_in_background` 子代理改用 `context.WithoutCancel` 脱离工具 ctx。
  此前 engine 在工具返回后立刻取消，后台代理基本一启动就被取消。

### 验证

- 单元测试：超时规范化与快照热更新；provider 夹取与 catalog 合并；HTTP MCP
  超时、调用方 deadline 优先、超时不重试；MCP schema 保留 `tool`/`args`；
  后台子代理在父 ctx 取消后仍能完成。
- 在发布分支上执行 `go build ./...`、`go vet`、受影响包测试与既有基线套件。
- 本次验证未使用付费模型调用。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Setup-2.1.36-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-amd64-2.1.36-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Setup-2.1.36-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-CLI-Setup-2.1.36-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Aruhan-Desktop-Setup-2.1.36-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/Factory-Setup-2.1.36-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-windows-amd64-2.1.36-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-windows-arm64-2.1.36-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native app; headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-darwin-amd64-2.1.36-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-darwin-arm64-2.1.36-cn.tar.gz) |
| Linux | Desktop app | Headless binary; opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-amd64-2.1.36-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-linux-arm64-2.1.36-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.36/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.36 makes request timeouts explicit, configurable, and correctly
reported. It also removes several hard caps that silently cut legitimate
long-running work, and fixes an MCP dispatch bug that made tool calls
unreachable from the agent.

### Configurable per-request timeouts

`aruhan.json` now accepts a shared `timeouts` section (milliseconds). Values
are normalized on load: zero means the built-in default, every field is clamped
to a safe range, and inverted combinations are repaired (`slow warning` before
`idle`, `idle` below the hard limit, retry/queue budgets below the hard limit).
Changes apply on the next request without restarting the daemon. Desktop
invalidates its cached timeout contract when `config.changed` arrives; VS Code
reads the contract lazily. The daemon enforces the same snapshot for every
client regardless.

```json
{
  "timeouts": {
    "first_token_ms": 600000,
    "stream_idle_ms": 600000,
    "stream_hard_limit_ms": 1200000,
    "debate_stream_hard_limit_ms": 5400000,
    "queue_wait_ms": 120000,
    "llm_retry_budget_ms": 600000,
    "mcp_connect_ms": 30000,
    "mcp_call_ms": 30000,
    "provider_http_ms": 120000
  }
}
```

The stream watchdog (first token, idle, slow warning, hard limit, queue wait),
the LLM retry budget, the default MCP budgets and the provider HTTP fallback
all read this snapshot. Desktop, VS Code and the daemon receive the effective
values through the existing `config.timeouts` / `/api/runtime/contract`
endpoints.

### MCP calls are actually callable and have real budgets

- The `MCP` tool schema now declares `tool`, `args` and `timeout`; previously
  `action=call` was silently stripped by the parameter filter, so the agent
  could not call a server tool at all.
- Each MCP server accepts `connectTimeoutSec` and `callTimeoutSec` (1–3600
  seconds). The effective budget is the shorter of the server value and the
  caller context; a longer engine tool budget no longer overrides an explicit
  server cap.
- HTTP, SSE and stdio transports all follow the same rule. The old hard-coded
  30-second absolute HTTP timeout and stdio wait are gone; 30 seconds remains
  only as the default when nothing else is configured.
- A call-level deadline is now a typed `mcp call timed out` error. The manager
  no longer reconnects and re-invokes the tool after a timeout, which could
  duplicate side effects. The desktop `mcp.connect` RPC budget was raised to
  match the daemon's 30-second connect budget instead of 10 seconds.

### Provider requests

- `provider.timeout_ms` is clamped to the documented 1000–300000 ms instead of
  only normalizing negatives.
- The shared transport's `ResponseHeaderTimeout` was raised from 60s to 180s.
  This was the real cap: catalog values such as DeepSeek's 180s could never be
  reached before.
- A non-streaming completion is bounded by the LLM retry budget when the caller
  supplies no deadline, so inner HTTP retries cannot stack into tens of
  minutes.
- User `streamIdleTimeoutSec` overrides now survive the catalog merge for
  built-in providers.

### Timeouts are reported as timeouts

When an internal timer cancels a stream, the daemon now records the reason
(`first_token`, `stream_idle`, `queue_timeout`) and emits a structured timeout
outcome with `timeout_kind`, instead of reporting it as a user cancellation.
Background tasks store `status: "timeout"` with the same reason, so polling
clients can distinguish "the user stopped it" from "nothing arrived in time".

### Tool and subagent budgets

- `SpeechToText` (3m), `WebFetch` (2m), `WebSearch` (90s), `GitFetch` (90s),
  `OCR` (2m) and `LSP` (2m) now have explicit hints; the read-only default of
  60s was cutting legitimate work.
- `tool_timeouts` values are clamped to 1s–20m, matching the model-supplied
  timeout ceiling and the command budget ceiling.
- A `run_in_background` subagent now detaches from the tool context with
  `context.WithoutCancel`. Previously the engine's per-tool cancel fired as
  soon as the tool returned, so "background" agents were usually cancelled
  immediately.

### Verification

- Unit tests: timeout normalization and snapshot reload; provider clamp and
  catalog merge; HTTP MCP server timeout, caller-deadline precedence and
  no-retry-on-timeout; MCP schema retains `tool`/`args`; background subagent
  survives parent cancellation.
- `go build ./...`, `go vet`, the affected package tests and the existing
  baseline suite were run on the release branch.
- No paid model calls were used for this verification.

</details>
