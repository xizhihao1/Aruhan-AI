# Aruhan v2.1.54

**Release date / 发布日期：2026-12-25** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.54/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.54)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Setup-2.1.54-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-amd64-2.1.54-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Setup-2.1.54-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-CLI-Setup-2.1.54-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Desktop-Setup-2.1.54-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Factory-Setup-2.1.54-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-windows-amd64-2.1.54-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-windows-arm64-2.1.54-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-darwin-amd64-2.1.54-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-darwin-arm64-2.1.54-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-amd64-2.1.54-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-arm64-2.1.54-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.54 是针对 v2.1.53 的更新通道与“关于”页面正确性补丁版本。

### 发行版仓库与关于页修正

- **Desktop 关于页**：国内版链接到 Gitee `https://gitee.com/guleng2005/Aruhan-AI`
  （标签 Gitee）；国际版链接到 GitHub `https://github.com/xizhihao1/Aruhan`
  （标签 GitHub）。移除了错误的占位地址 `github.com/aruhan-project/aruhan`。
  Vite 会常量折叠 edition 分支，CN 打包产物不包含国际版 GitHub 发布地址，INTL
  打包产物不包含国内版 Gitee 地址。
- **VS Code 扩展元数据**：源 `package.json` 的 repository/homepage/bugs 指向国内版
  Gitee 发布仓库；国际版 VSIX 打包前由 `release-meta.mjs` 改写为 GitHub 仓库，
  打包后 `build-all.ps1` 自动恢复源文件。移除了错误的占位地址
  `github.com/Aruhan-project/Aruhan`。
- 更新检查继续保持发行版隔离：CN 只查询 Gitee 并选择 `-cn` 资产；INTL 只查询
  GitHub 并选择 `-intl` 资产；不做跨发行版回退，二进制 token 门禁继续禁止跨版
  地址/供应商。

### Desktop 自动更新闭环

- 更新页显示真实当前版本（来自后端状态或更新检查返回），不再写死 `1.0.0`；
  更新入口提升到设置主导航。
- 启动自动检查（默认开启）后的安全更新流程：
  1. 如启用“自动安装”opts-in，仍直接下载校验并应用/重启；
  2. 否则在“自动下载”开启（默认）时，后台下载便携更新包并做 SHA-256 校验；
  3. 弹出通知提示“安装并重启”，点击后直接应用已校验缓存包，不重复下载。
- 后端 `/api/update/download` 支持 `prefer_portable`；`/api/update/apply` 会复用
  内存中已校验的下载包，缓存缺失或失效时重新下载。
- 自动下载覆盖 Windows amd64/arm64 便携归档和 Linux/macOS 二进制/归档；Windows
  安装版仍可能需要管理员权限或手动安装器，Desktop 自动替换不会顺带升级单独安装
  的 CLI/daemon。

### VS Code 自动更新流程

- 每日按 edition 检查发现新版本后，在后台自动下载并 SHA-256 校验对应的
  CN/INTL VSIX，随后提示“安装并重载 / 稍后”；若后台下载失败，回退到原有手动
  “下载并安装”提示。
- 安装继续通过编辑器扩展 API 完成，并提示重载窗口。

### Factory 更新

- Factory 控制台保留 edition 隔离的更新横幅与一键应用（`/api/system/update`、
  `/api/system/update/apply`），并在启动检查之外增加每 30 分钟复查（后台标签页
  跳过）。
- 服务端更新沿用 Factory 产品二进制/归档与 Windows staged helper 重启或 Unix
  原子替换流程；以系统服务运行时可能需要管理员/停服务权限。

### 已知问题

- Windows 二进制与安装包仍未签名；静默自动安装为显式 opt-in，默认关闭。
- Desktop 自动更新替换的是桌面程序本身；单独安装的 CLI/daemon 组件需要单独更新
  或使用组合安装包。
- Factory 以系统服务运行时，替换二进制前可能需要提升权限或先停止服务。
- 既有残余保持不变：真实付费媒体/STT/视觉/图片编辑/PLC 设备验证不可用；
  Word/macOS Office 真机基线待外部环境；PDF 外链可达性保持离线不验证；二进制
  OLE/ActiveX 不解析。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约校验
  为准。

---

## Validation / 验证

- **Validation baseline `8ab89c8a`** (code identical to the release tag; the release commit adds release docs/checksums and the rebuilt tracked web console asset): `bash scripts/ci.sh --full` exit 0, `[ci] ALL CHECKS PASSED (full)`, all 14 steps passed: gofmt 5s, go build 27s, go vet 10s, go test `./...` 1850s, plan-check 105/105 27s, i18n guard + CN baseline 0s, govulncheck 19s, npm audit `--omit=dev` 28s, service installer tests 6s, web npm test/build 64s, VS Code extension build/checks 23s, Desktop frontend build 66s, Desktop Go tests 32s, Desktop frontend Vitest 436s (91 files / 510 tests passed).
- **Edition-specific verification**: CN/INTL update checks returned their own channels (CN Gitee `Aruhan-AI`, INTL GitHub `Aruhan`); Desktop CN bundle contains only the Gitee release URL and INTL only the GitHub release URL; VSIX packaging test confirmed INTL package metadata points to GitHub and restores the CN source metadata after packaging; Factory console 182 tests and build passed.
- **Edition builds / checksums**: CN and INTL built with `build-all.ps1 -Clean` / `-Edition intl -Clean -TrialDays 10`; 59 files per edition, 34 binaries passed the edition token gate, and 57/57 checksum entries per edition verified (`sha256sum -c` exit 0). Built VSIX metadata verified per edition: CN repository is Gitee `Aruhan-AI`, INTL repository is GitHub `xizhihao1/Aruhan`. Checksums are in `v2.1.54-SHA256SUMS.txt` (CN) and `v2.1.54-SHA256SUMS-intl.txt` (INTL).

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Setup-2.1.54-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-amd64-2.1.54-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Setup-2.1.54-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-CLI-Setup-2.1.54-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Aruhan-Desktop-Setup-2.1.54-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/Factory-Setup-2.1.54-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-windows-amd64-2.1.54-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-windows-arm64-2.1.54-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-darwin-amd64-2.1.54-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-darwin-arm64-2.1.54-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-amd64-2.1.54-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-linux-arm64-2.1.54-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.54/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.54 is an update-channel and About-page correctness release for v2.1.53.

### Edition-correct repositories and About pages

- **Desktop About**: CN editions now link to Gitee `https://gitee.com/guleng2005/Aruhan-AI`
  (label Gitee); INTL editions link to GitHub `https://github.com/xizhihao1/Aruhan`
  (label GitHub). The broken placeholder `github.com/aruhan-project/aruhan` is removed.
  Vite constant-folds the edition branch, so the CN bundle contains no INTL GitHub
  release URL and the INTL bundle contains no CN Gitee URL.
- **VS Code extension metadata**: the source `package.json` repository/homepage/bugs
  points to the CN Gitee release repository; `release-meta.mjs` rewrites them to the
  INTL GitHub repository during INTL VSIX packaging and `build-all.ps1` restores the
  source file after packaging. The previous placeholder `github.com/Aruhan-project/Aruhan`
  is removed.
- Update checks remain edition-scoped: CN queries only Gitee and selects `-cn`
  artifacts; INTL queries only GitHub and selects `-intl` artifacts. There is no
  cross-edition fallback; the edition binary token gate continues to reject
  cross-edition URLs/providers.

### Desktop update flow

- The Updates page now shows the real current version (from backend status or the
  update check response) instead of a hard-coded `1.0.0`, and is reachable directly
  from Settings navigation.
- Startup auto-check (default on) now follows a safe auto-update flow:
  1. opt-in silent auto-apply still applies and restarts when enabled;
  2. otherwise, with Auto Download on (default), the portable edition artifact is
     downloaded and SHA-256 verified in the background;
  3. a notification asks the user to install and restart; clicking it applies the
     cached verified package without downloading again.
- Backend `/api/update/download` accepts `prefer_portable`; `/api/update/apply`
  reuses the cached verified download when it is present and valid, falling back
  to a fresh download otherwise.
- Auto-download applies to Windows amd64/arm64 portable archives and Linux/macOS
  binaries/tarballs; Windows installed copies may still require elevation or the
  manual installer, and automatic desktop replacement does not upgrade a separate
  CLI/daemon installation.

### VS Code update flow

- After the daily edition-scoped check, a newer version now downloads and SHA-256
  verifies the matching CN/INTL VSIX in the background, then prompts **Install and
  Reload** / **Later**; if background download fails, the previous manual
  Download and Install prompt remains as fallback.
- Installation uses the editor extension API and offers a window reload.

### Factory update

- The Factory web console keeps the edition-scoped update banner and one-click
  apply (`/api/system/update`, `/api/system/update/apply`), and now re-checks every
  30 minutes (skipping hidden tabs) in addition to startup.
- Server update application uses the Factory product binary/archive and keeps the
  existing Windows staged-helper restart or Unix atomic replace flow. Service
  installs may require administrator/service-stop permissions.

### Known issues

- Windows binaries and installers remain unsigned; silent desktop auto-apply is
  opt-in and default off.
- Desktop auto-update replaces the desktop application binary; separately installed
  CLI/daemon components may require their own update or combined installer.
- Factory running as a system service may need elevated permissions/service restart
  before replacing its binary.
- Existing residuals remain: real paid media/STT/vision/image-edit/PLC device
  verification unavailable; Word/macOS Office baselines external; PDF external-link
  reachability offline-only; binary OLE/ActiveX not parsed.
- The local trial marker is a usage guardrail, not a tamper-proof license boundary;
  server-side lease verification remains the authority for paid licenses.

</details>
