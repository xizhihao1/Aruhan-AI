# Aruhan v2.1.46

**Release date / 发布日期：2026-12-16** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.46/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.46)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Setup-2.1.46-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-amd64-2.1.46-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Setup-2.1.46-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-CLI-Setup-2.1.46-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Desktop-Setup-2.1.46-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Factory-Setup-2.1.46-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-windows-amd64-2.1.46-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-windows-arm64-2.1.46-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-darwin-amd64-2.1.46-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-darwin-arm64-2.1.46-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-amd64-2.1.46-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-arm64-2.1.46-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.46 完成 T0.8 证据权威影子证书验证，并清理 Desktop 与 VS Code 中误导性的
验收投影噪音。

### 证据与权威

- approved/final 九领域影子证书闸门在 `strict` 与 `separate` 下均通过：
  231 次比较、179 条最终比较、0 material 分歧、0 损坏行、3 配置 / 9 领域。
  默认证据权威仍为 `auto`，切换默认仍是单独的已评审变更。
- 修复说明性中文“占位”误报、人工卡点拆分片段清理、advisory remaining 分类、
  中间/最终影子阶段判定，以及 E5 人工审批/待处理状态处理。
- 目标产物指纹改为工作区位置无关：复制/移动工作区不再让相同文件的有效指纹
  失效；内容变化仍会让审批失效。
- 领域证据工具（`DataCheck`、`ResearchCheck`、`OpsCheck`、`MediaCheck`、
  `CreativeCheck`）在所有工具 profile 中保留，保证 `code`/`docs` 下跨域任务
  仍能生成所需报告。

### 验收投影体验

- 无领域信号的通用/续跑消息不再默认落到 `comms` 域或显示无关验收标准；
  旧会话遗留的伪 comms 契约会被忽略。
- 在真实 provider 实现前移除 comms 的 `elements` 空标准；真实沟通任务保留
  语气/语境人工闸门。
- Desktop 与 VS Code 的验收标准文案跟随界面语言（按 domain + criterion id
  映射；未知/自定义标准保留原文）。
- 证据设置开关保持不变；除修正 triage/验收投影外没有切换默认行为。

### 自动更新、法务提示与桌面任务隔离

- CLI/TUI（`aruhan update --auto` / `ARUHAN_AUTO_UPDATE=1`）、Desktop（设置开关）、Factory 控制台和 VS Code 扩展（下载并安装提示）支持显式开启的自动更新；下载始终做 SHA-256 校验，Windows 自动应用优先使用便携产物，校验失败不会安装。
- Desktop 关于页、TUI 帮助/版本、VS Code 帮助、CLI `/version` 和 Factory 控制台展示联系方式与免责声明；完整条款见发布页 `DISCLAIMER.md`。
- 修复 Desktop 在流运行期间切换任务时不同任务内容串扰：消息、结果与验收按发起任务写入，通知和停止作用于目标任务。

### 验证

- `ba74d98c` 干净工作树 `scripts/ci.sh --full` 全部 13 个步骤通过。在最终功能
  提交 `71ebdc5e` 上，gofmt、build、vet、全量 Go 测试、plan-check、i18n 门禁、
  govulncheck、npm audit、服务安装脚本检查、Web 构建/测试与 VS Code 检查均
  通过；在补齐被忽略的嵌入目录 `frontend/dist`（现为 full CI 步骤）并更新
  任务隔离派发对应的源码顺序断言（`9a0da973`）后，桌面前端构建、桌面 Go 测试
  与桌面前端全量测试（72 文件 / 376 测试）通过。
- 真实 Windows Desktop/WebView2 CDP smoke 验证中文界面验收投影可见、通用
  聊天无验收噪音（未调用付费模型）；VS Code 构建与验收 UI 测试均通过。

### 已知问题

- 默认证据权威仍为 `auto`，等待单独的已评审切换决定。
- T3.3 阈值仍为 advisory；Go 精确接口匹配需要 Go 模块根/工具链，Rust 跨文件
  impl 链接要求简单名唯一。
- Windows 安装包仍未签名。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Setup-2.1.46-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-amd64-2.1.46-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Setup-2.1.46-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-CLI-Setup-2.1.46-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Aruhan-Desktop-Setup-2.1.46-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/Factory-Setup-2.1.46-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-windows-amd64-2.1.46-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-windows-arm64-2.1.46-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-darwin-amd64-2.1.46-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-darwin-arm64-2.1.46-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-amd64-2.1.46-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-linux-arm64-2.1.46-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.46/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.46 completes the T0.8 evidence-authority shadow certificate and removes
misleading acceptance-projection noise from the Desktop and VS Code clients.

### Evidence and authority

- Approved/final nine-domain shadow certificate gate now passes under both
  `strict` and `separate` policies: 231 comparisons, 179 final comparisons,
  0 material divergence, 0 corrupt lines, 3 configurations / 9 domains.
  Default evidence authority remains `auto`; switching it remains a separate
  reviewed change.
- Fixed descriptive CJK placeholder false positives, split human-gate
  remaining-fragment handling, advisory remaining-note classification,
  intermediate/final shadow phase handling, and E5 human approval/pending-state
  handling.
- Goal artifact fingerprints are workspace-location independent, so copying or
  moving a workspace no longer invalidates a valid fingerprint over unchanged
  files; changed content still invalidates approvals.
- Domain evidence tools (`DataCheck`, `ResearchCheck`, `OpsCheck`,
  `MediaCheck`, `CreativeCheck`) are retained in every tool profile so
  cross-domain tasks under `code`/`docs` can still produce required reports.

### Acceptance projection UX

- Generic/continuation turns without a domain signal no longer default to the
  `comms` domain or show unrelated acceptance criteria; legacy generic comms
  contracts are ignored.
- Removed the unimplemented comms `elements` criterion until a real provider
  exists; genuine comms tasks keep the human tone/context gate.
- Acceptance criterion statements now follow the UI language in both Desktop
  and VS Code (mapped by domain and criterion id; unknown/custom criteria keep
  the original statement).
- Toggle switches and existing evidence settings are unchanged; no default
  behavior is switched on except the corrected triage/acceptance projection.

### Auto-update, legal notice and Desktop isolation

- Opt-in automatic update for CLI/TUI (`aruhan update --auto` / `ARUHAN_AUTO_UPDATE=1`), Desktop (Settings toggle), Factory console and VS Code extension (Download and Install prompt); downloads remain SHA-256 verified, Windows automatic apply prefers portable artifacts, and failed verification never installs.
- Contact and disclaimer shown in Desktop About, TUI help/version, VS Code help, CLI `/version`, and Factory console; full terms are in `DISCLAIMER.md` on the release page.
- Desktop chat fixes cross-task content mixing when switching tasks during a running stream: messages, outcomes and acceptance are written to the originating task; notifications/stop affect the intended task.

### Validation

- Clean-tree `scripts/ci.sh --full` passed all 13 steps at `ba74d98c`. On the
  final feature commit `71ebdc5e`, gofmt, build, vet, the full Go test suite,
  plan-check, i18n guard, govulncheck, npm audit, service installer checks, web
  build/tests and VS Code checks all passed; desktop frontend build, desktop Go
  tests and the full desktop frontend suite (72 files / 376 tests) passed after
  seeding the embedded `frontend/dist` directory (now a full-CI step) and
  updating a stale source-order assertion for task-isolated dispatch
  (`9a0da973`).
- Real Windows Desktop/WebView2 CDP smoke verified the visible acceptance
  projection in Chinese and absent noise on generic chat (no paid model call);
  VS Code build and acceptance UI tests passed.

### Known issues

- Default evidence authority remains `auto` pending a separate reviewed switch
  decision.
- T3.3 thresholds remain advisory; Go exact interface matching needs a Go module
  root/toolchain, and Rust cross-file impl linking requires unique simple names.
- Windows installers remain unsigned.

</details>
