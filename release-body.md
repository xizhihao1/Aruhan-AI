# Aruhan v2.1.56

**Release date / 发布日期：2026-12-26** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.56/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.56)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Setup-2.1.56-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-amd64-2.1.56-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Setup-2.1.56-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-CLI-Setup-2.1.56-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Desktop-Setup-2.1.56-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Factory-Setup-2.1.56-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-windows-amd64-2.1.56-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-windows-arm64-2.1.56-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-darwin-amd64-2.1.56-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-darwin-arm64-2.1.56-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-amd64-2.1.56-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-arm64-2.1.56-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.56 修复了共享引擎中的一个缺陷：较长的只读排查任务可能在得出结论前被错误
中止，并只留下一张空的“本轮结果”卡片。

### 修复：只读排查任务被误判为“无进展”而中止

- **成功的只读工具不再算作失败**：无进展熔断只统计“整批工具结果全部失败
  （`Success=false`）”的轮次，任一成功结果即归零。此前 `FileRead`、`Glob`、
  `Grep`、网页查询以及 `ls`/`sed`/`grep` 等常规诊断命令即使成功也被按工具名
  判为“无进展”，连续多轮排查后会提前中止正在进行的任务。
- **归一 OpenAI 兼容/DeepSeek 停止原因**：供应商返回
  `finish_reason="tool_calls"`，而引擎停止分支判断的是 `"tool_use"`；强制
  停止时可能保留原始值，下游 query 收尾分类随后把未完成的回合标成
  `completed`。
- **强制停止写入内部原因**：连续全失败提前停止、死循环停止、无进展停止与
  最大工具调用停止现在都无条件写入内部停止原因（`no_progress`、
  `loop_detected`、`max_consecutive_tools`）。
- **收尾状态分类加固**：外泄的原始 `tool_use`/`tool_calls` 被分类为
  `stopped` 而非 `completed`，被中断的回合不会再显示成空的已完成结果卡。
- **回归测试**：新增引擎单元/集成测试，以及使用本地 mock OpenAI 兼容供应商的
  query 层离线端到端测试。

### 兼容性

- 无需配置或数据迁移。
- CLI、TUI、Desktop、daemon、VS Code 与 Factory 共用同一引擎，升级后各端均
  获得修复；仍在使用 v2.1.55 的桌面端需升级至 v2.1.56 才能生效。

### 验证

- Go 定向测试：`go test ./internal/engine ./internal/query -count=1`（两个包
  全量测试）通过，`go vet ./internal/engine ./internal/query` 通过；发布元数据
  测试、品牌门禁与 `verify-version.mjs` 通过。
- 离线 query 端到端（mock 供应商）：4 轮成功 `FileRead` 且
  `finish_reason="tool_calls"`，自动续行后得到最终回答，结果状态为
  `completed`，退出提示为空。
- 真实付费验证（DeepSeek Flash，隔离配置目录）：26 步顺序只读 `FileRead` 链
  故意触达 25 轮调用配额；引擎在第 25 轮自动续行并完成，最终回答正确（共
  `27` 次工具调用 / `29` 次 LLM 调用，`34,971` tokens，其中缓存命中
  `34,176`，耗时约 32 秒），结果为 `outcome.status=completed`、
  `stop_reason=stop`，日志中没有 `no_progress` 停止。
- 国内版与国际版构建（`-Clean -TrialDays 10`）：每个发行版 19 类产物 / 59 个
  发布文件；每版 34 个二进制通过 token 门禁、发行版文本泄漏扫描通过、
  57/57 条 SHA-256 校验通过；`aruhan --version` 分别报告
  `2.1.56 (CN edition)` 与 `2.1.56 (International edition)`。本版清单见
  `v2.1.56-SHA256SUMS.txt` / `v2.1.56-SHA256SUMS-intl.txt`。

### 已知问题

- Windows 二进制与安装包仍未签名（SmartScreen 选择“更多信息”→“仍要运行”）。
- v2.1.55 的既有环境相关残余保持不变（真实付费媒体/STT/视觉/PLC 设备验证、
  macOS 基线、二进制 OLE/ActiveX 不解析、PDF 外链保持离线不验证）。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Setup-2.1.56-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-amd64-2.1.56-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Setup-2.1.56-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-CLI-Setup-2.1.56-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Aruhan-Desktop-Setup-2.1.56-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/Factory-Setup-2.1.56-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-windows-amd64-2.1.56-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-windows-arm64-2.1.56-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-darwin-amd64-2.1.56-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-darwin-arm64-2.1.56-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-amd64-2.1.56-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-linux-arm64-2.1.56-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.56/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.56 fixes a shared engine bug that could stop long read-only investigation
tasks before they produced a conclusion and leave an empty "turn outcome" card.

### Fixed: read-only investigation tasks stopped as "no progress"

- **Successful read-only tools no longer count as failures**: the no-progress
  circuit breaker now counts only batches where every tool result failed
  (`Success=false`); any successful result resets the counter. Previously
  `FileRead`, `Glob`, `Grep`, web lookups and routine shell diagnostics such as
  `ls`/`sed`/`grep` were classified as non-progress even when they succeeded,
  so repeated diagnostic batches could abort a running task.
- **OpenAI-compatible/DeepSeek stop reasons normalized**: providers report
  `finish_reason="tool_calls"` while the engine's stop paths checked
  `"tool_use"`. Forced stops could keep the raw value, and downstream query
  outcome classification then marked the unfinished turn as `completed`.
- **Forced stops record internal reasons**: the early all-failure gate,
  loop-detected stop, no-progress stop and max-tool-call stop now always write
  their internal stop reason (`no_progress`, `loop_detected`,
  `max_consecutive_tools`).
- **Outcome classification hardening**: leaked raw `tool_use`/`tool_calls`
  stop reasons are classified as `stopped` instead of `completed`, so an
  interrupted turn cannot render as an empty completed result card.
- **Regression tests**: added engine unit/integration tests and an offline
  query-level end-to-end test using a mock OpenAI-compatible provider.

### Compatibility

- No configuration or data migration is required.
- CLI, TUI, Desktop, daemon, VS Code and Factory all share the engine, so all
  surfaces receive the fix after upgrading. Users on v2.1.55 should upgrade to
  v2.1.56 to pick up the fix in Desktop.

### Verification

- Targeted Go tests: `go test ./internal/engine ./internal/query -count=1`
  passed (full package suites) and `go vet ./internal/engine ./internal/query`
  passed; release metadata test, brand gate and `verify-version.mjs` passed.
- Offline query E2E (mock provider): four successful `FileRead` rounds carrying
  `finish_reason="tool_calls"` auto-continue to the final answer and produce a
  `completed` outcome with an empty exit note.
- Real paid validation (DeepSeek Flash, isolated profile): a 26-step
  sequential read-only `FileRead` chain forced the 25-call quota; the engine
  auto-continued at 25, finished with the correct final answer (`27` tool
  calls / `29` LLM invocations total, `34,971` tokens including `34,176` cache
  hits, ~32s), reported `outcome.status=completed` and `stop_reason=stop`, and
  logged no `no_progress` stop.
- CN and INTL edition builds (`-Clean -TrialDays 10`): 19 artifact types / 59
  staged files per edition; 34 binaries per edition passed the token gate,
  edition text leak scans passed, and 57/57 SHA-256 entries verified for each
  edition; `aruhan --version` reports `2.1.56 (CN edition)` and
  `2.1.56 (International edition)`. See `v2.1.56-SHA256SUMS.txt` /
  `v2.1.56-SHA256SUMS-intl.txt`.

### Known issues

- Windows binaries and installers remain unsigned (SmartScreen: More info →
  Run anyway).
- Existing environment-dependent residuals from v2.1.55 remain (real
  paid-media/STT/vision/PLC device verification, macOS baselines, binary
  OLE/ActiveX not parsed, PDF external links remain offline-only).

</details>
