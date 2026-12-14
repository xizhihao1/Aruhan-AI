# Aruhan v2.1.45

**Release date / 发布日期：2026-12-15** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.45/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.45/SHA256SUMS)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.45)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Setup-2.1.45-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-amd64-2.1.45-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Setup-2.1.45-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-CLI-Setup-2.1.45-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Desktop-Setup-2.1.45-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Factory-Setup-2.1.45-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-windows-amd64-2.1.45-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-windows-arm64-2.1.45-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-darwin-amd64-2.1.45-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-darwin-arm64-2.1.45-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-amd64-2.1.45-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-arm64-2.1.45-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.45 是 2.1.44 之后的加固版本：新增可审计安全门禁、按租户隔离的证据/工件存储、跨机器 HMAC 审计复制，并修复真实私有语料上发现的召回缺口。

### 加固

- 证据存储/留存/API 按租户隔离，拒绝路径穿越，SQL/路径过滤并遮蔽绝对路径。
- HMAC 审计 bundle 导出/导入：校验链、拒绝篡改/截断/错钥，幂等合并到复制 tombstone，不改写本地历史。
- 内容寻址 artifact blob 存储，按租户/项目配额、失败关闭、原子写、读取校验、显式 dry-run GC。
- T0.8 影子切换门禁：要求 ≥30 条对比且零 material divergence；真实 37 条影子对比通过门禁（回滚演练 90/90 文件不变）；默认权威仍为 `auto`。
- T3.3 调参工具与 415 条九域 advisory 分析；运行时默认未改。
- 控制台修复：多租户工件库媒体任务请求按所选项目过滤。

### Codemapper

- Go 用 `go/types` 精确接口匹配（嵌入晋升、指针接收者、导入别名），无工具链时结构化回退。
- 支持 Rust 跨文件 trait impl。
- Python/Dart 跨文件召回修复在真实脱敏语料验证：precision 100%、FPR 0%、recall 100%（61/61 调用边）。

### 已知问题

- T0.8 默认权威仍为 `auto`（覆盖 31 任务/1 配置/4 域），需更广样本后再切。
- T3.3 阈值仍为 advisory；新域样本为 3 任务×10 次，不代表生产分布。
- Go 精确匹配需要 Go 工具链与模块根；Rust 跨文件 impl 需简单名唯一。
- Windows 安装包仍未签名。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Setup-2.1.45-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-amd64-2.1.45-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Setup-2.1.45-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-CLI-Setup-2.1.45-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Aruhan-Desktop-Setup-2.1.45-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/Factory-Setup-2.1.45-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-windows-amd64-2.1.45-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-windows-arm64-2.1.45-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-darwin-amd64-2.1.45-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-darwin-arm64-2.1.45-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-amd64-2.1.45-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-linux-arm64-2.1.45-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.45/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.45 is a post-2.1.44 hardening release. It adds auditable safety gates,
tenant-scoped evidence/artifact storage, cross-machine HMAC audit replication,
and closes the recall gaps found on a real private corpus.

### Hardening

- Tenant-scoped evidence storage/retention/API paths with traversal rejection, SQL/path isolation and path masking.
- HMAC audit bundle export/import: verifies chains, rejects tampering/truncation/wrong key, idempotent merge into replicated tombstones; local history never rewritten.
- Content-addressed artifact blob storage with per-tenant/project quotas, fail-closed limits, atomic writes, verified reads, explicit dry-run GC.
- T0.8 shadow switch gate: requires >=30 comparisons and zero material divergence; real 37-comparison shadow run passed the gate (rollback drill 90/90 files unchanged); default authority remains `auto`.
- T3.3 tuning utility and 415-record nine-domain advisory analysis; runtime defaults unchanged.
- Console fix: multi-tenant artifacts page now scopes media jobs to the selected project.

### Codemapper

- Exact Go interface matching via `go/types` (embedded promotion, pointer receivers, import aliases) with structural fallback.
- Cross-file Rust trait impl support.
- Python/Dart cross-file recall fixes validated on a desensitized real corpus: precision 100%, FPR 0%, recall 100% (61/61 caller edges).

### Known issues

- T0.8 default authority remains `auto` (coverage is 31 tasks / 1 config / 4 domains); a broader sample is required before switching.
- T3.3 thresholds remain advisory; new-domain samples are 3 tasks x10 runs and not production-representative.
- Go exact matching needs a Go toolchain/module root; Rust cross-file impl linking requires unique simple names.
- Windows installers remain unsigned.

</details>
