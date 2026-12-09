# Aruhan v2.1.42

**Release date / 发布日期：2026-12-09** · [CN checksums / 国内版校验和](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.42/SHA256SUMS) · [GitHub CN](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.42)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.42)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Setup-2.1.42-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-amd64-2.1.42-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Setup-2.1.42-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-CLI-Setup-2.1.42-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Desktop-Setup-2.1.42-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Factory-Setup-2.1.42-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-windows-amd64-2.1.42-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-windows-arm64-2.1.42-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-darwin-amd64-2.1.42-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-darwin-arm64-2.1.42-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-amd64-2.1.42-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-arm64-2.1.42-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.42 是一次桌面可靠性补丁。它让左侧工作区/任务列表顺序稳定，修复 daemon
冷启动时列表加载慢或被清空的问题，避免关闭标签后预览面板显示别的文件内容，
并让二进制文件显示清晰提示而不是一屏乱码。安装包名称现在也会自动带上版本号。

### 稳定的工作区与任务列表

- `workspace.list` 与 daemon `task.list` 原先直接遍历 Go map，每次调用顺序随机。
  点击工作区会触发 `workspace.changed` 刷新，任务页刷新也会重排左侧列表。现在
  两者都按 `created_at` 升序（同时间用 ID 兜底）；桌面离线兜底路径同样排序。
- 新增任务顺序回归测试：打乱创建时间后连续取 5 次列表，断言顺序一致。

### 更快且不丢数据的启动

- daemon 冷启动期间 `/api/workspace/list` 返回 503。前端原先把 503 的
  `workspaces: []` 当成功写回 localStorage 并停止重试，左侧列表可能直接消失，
  直到下一个事件才恢复。现在 `WorkspaceList()` 对非 2xx 抛错，侧栏每 2 秒重试
  （最多 40 次）并保留本地缓存，只有 200 才落盘。

### 预览正确性

- 预览内容改为**按文件路径**缓存，不再按 tab 下标。关闭/重排标签会让下标左移，
  按下标缓存会把 A.go 的内容显示在 B.tsx 标题下。成功回写发起请求时捕获的
  `filePath`，缓存保留最近 50 个文件。
- 二进制文件（含 NUL）由桌面文件 API 返回 415，并显示"无法文本预览二进制文件，
  请用对应应用打开"，不再把原始字节当文本渲染。图片/音视频/PDF/Office 仍走各自
  的 stream/extract 路径。
- stream 端点补上路径校验失败日志，与 `file.read` 对齐；图片/音视频预览失败不再
  在日志里完全不可见。
- 桌面与 daemon 统一使用 `fileutil.CanonicalPath` 做工作区边界规范化（符号链接、
  8.3 短名、多级不存在的目标）。这是**一致性修复**，工作区外路径仍然拒绝。

### 安装包版本自动跟随 VERSION

- 四个 NSIS 安装包的 `Name` 与卸载 `DisplayName` 都改为包含 `${APP_VERSION}`；
  该值由 `VERSION` 生成到 `build/_version.nsh`。组合安装包原先只显示 "Aruhan"，
  卸载项还是硬编码；现在自动跟随构建版本（窗口标题实测 "Aruhan 2.1.42 安装"）。

### 验证

- `scripts/ci.sh --full`：`ALL CHECKS PASSED (full)` —— gofmt/build/vet、全量 Go
  测试（1816s）、plan-check、i18n、govulncheck、npm audit、web、VS Code、
  desktop Go、desktop 前端（70 文件 / 368 测试）、desktop smoke 与 CDP smoke。
- Go 回归测试覆盖：任务稳定顺序、二进制内容检测、file.read 状态映射、路径
  边界/相对路径/多级不存在目标。
- 前端测试覆盖：按路径缓存、8 类错误（含 415 二进制）。
- 四个 NSIS 安装包均编译通过；组合安装包窗口标题显示注入的版本号。

### 已知问题与升级说明

- Windows 二进制与安装包仍未签名；SmartScreen 可能提示。
- 桌面预览按设计仍限工作区：工作区外的文件（如
  `%APPDATA%\Aruhan\...\daemon.log`）在 UI 中仍返回 403，即使整机权限模式。
  整机权限作用于 AI 工具；"只读 + agent 访问过白名单"仍需单独产品/安全决策。
- UTF-16 文本会被 NUL 判定为二进制；桌面预览目前不做 UTF-16 解码，请用对应
  应用打开。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Setup-2.1.42-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-amd64-2.1.42-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Setup-2.1.42-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-CLI-Setup-2.1.42-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Aruhan-Desktop-Setup-2.1.42-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/Factory-Setup-2.1.42-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-windows-amd64-2.1.42-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-windows-arm64-2.1.42-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-darwin-amd64-2.1.42-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-darwin-arm64-2.1.42-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-amd64-2.1.42-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-linux-arm64-2.1.42-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.42 is a desktop reliability patch. It makes the left workspace/task
lists stable, fixes their slow or empty first paint during daemon cold start,
stops the preview panel from showing another file's content after a tab is
closed, and gives binary files a clear message instead of a screen of garbage.
Installers now display the version automatically as part of their name.

### Stable workspace and task lists

- `workspace.list` and daemon `task.list` iterated Go maps, so their order was
  randomized on every call. Clicking a workspace (which triggers a
  `workspace.changed` refresh) or refreshing the task page could reshuffle the
  left list. Both now sort by `created_at` ascending with an ID tiebreaker;
  the desktop offline fallback uses the same order.
- Task list ordering has a regression test that fetches the list five times
  after scrambling creation times.

### Faster, non-destructive startup

- While the daemon cold-starts, `/api/workspace/list` returns 503. The
  frontend used to treat the 503 body (`workspaces: []`) as success, persist an
  empty list, and stop retrying — the left list could disappear until another
  event arrived. `WorkspaceList()` now throws on non-2xx, and the sidebar
  retries every 2 seconds (up to 40 times) while keeping the local cache; only
  a 200 response is written back.

### Preview correctness

- Preview bodies are now cached by file path, not by tab index. Closing or
  reordering tabs shifts indices; an index-keyed cache could show A.go's body
  under B.tsx's title. The success callback writes the path captured when the
  request started, and the cache keeps the newest 50 files.
- Binary files (NUL bytes) are rejected by the desktop file API with 415 and a
  dedicated “binary file, open with its native application” message instead of
  raw bytes rendered as text. Images, audio/video, PDF and Office documents
  keep their existing stream/extract paths.
- The stream endpoint now logs path-validation failures, matching
  `file.read`; media preview failures are no longer invisible in the logs.
- Desktop and daemon now share `fileutil.CanonicalPath` for workspace boundary
  normalization (symlinks, 8.3 short names, non-existent multi-level targets).
  This is a consistency fix: paths outside the workspace are still rejected.

### Installer version follows VERSION

- `Name` and the uninstall `DisplayName` in all four NSIS installers now
  include `${APP_VERSION}`, which is generated from `VERSION` into
  `build/_version.nsh`. The combined installer previously showed “Aruhan”
  without a version and its uninstall entry was hard-coded; both now follow the
  build version automatically (verified window title: “Aruhan 2.1.42 安装”).

### Verification

- `scripts/ci.sh --full`: `ALL CHECKS PASSED (full)` — gofmt/build/vet, all Go
  tests (1816s), plan-check, i18n, govulncheck, npm audit, web, VS Code,
  desktop Go, desktop frontend (70 files / 368 tests), desktop smoke and CDP
  smoke.
- Go regression tests cover stable task order, binary-content detection,
  file-read status mapping, path boundary/relative/nested-target cases.
- Frontend tests cover the path-keyed preview cache and the 7+1 error classes
  (including 415 binary).
- All four NSIS installers compile; the combined installer window title shows
  the injected version.

### Known issues and upgrade notes

- Windows binaries and installers are still unsigned; SmartScreen may warn.
- The desktop preview remains workspace-scoped by design: files outside the
  workspace (for example `%APPDATA%\Aruhan\...\daemon.log`) still return 403 in
  the UI even in full-disk mode. Full-disk access applies to AI tools. A
  read-only, agent-touched whitelist remains a separate product/security
  decision.
- UTF-16 text files are reported as binary by the NUL heuristic; the desktop
  preview does not decode UTF-16 today. Open them with their native
  application.

### Tutorials / 教程

Bilingual PDF tutorials for every surface / 各端中英双语 PDF 教程：

| Surface | English | 中文 |
|---|---|---|
| CLI / REPL | [aruhan-cli-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-cli-en.pdf) | [aruhan-cli-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-cli-zh.pdf) |
| TUI | [aruhan-tui-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-en.pdf) | [aruhan-tui-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-tui-zh.pdf) |
| Desktop | [aruhan-desktop-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-en.pdf) | [aruhan-desktop-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-desktop-zh.pdf) |
| VS Code | [aruhan-vscode-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-vscode-en.pdf) | [aruhan-vscode-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-vscode-zh.pdf) |
| Factory | [aruhan-factory-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-factory-en.pdf) | [aruhan-factory-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.42/aruhan-factory-zh.pdf) |

</details>
