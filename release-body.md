# Aruhan v2.1.52

**Release date / 发布日期：2026-12-19** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.52/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.52)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Setup-2.1.52-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-amd64-2.1.52-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Setup-2.1.52-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-CLI-Setup-2.1.52-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Desktop-Setup-2.1.52-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Factory-Setup-2.1.52-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-windows-amd64-2.1.52-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-windows-arm64-2.1.52-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-darwin-amd64-2.1.52-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-darwin-arm64-2.1.52-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-amd64-2.1.52-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-arm64-2.1.52-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.52 是桌面端文件预览可用性修复版本，同时包含 v2.1.51 以来的构建与
文档一致性清理。

### 桌面端文件预览标签

- **当前选中标签清晰可辨**：活动文件标签现在使用独立底色
  （`--hg-bg-primary`）、边框、品牌色底部下划线和半粗体文字。此前活动标签
  背景与预览面板底色实际相同，只靠轻微的文字明暗差异区分。
- **活动标签自动滚入可视区**：打开或切换文件时会自动滚动标签栏，无需手动
  拖动横向滚动条；追加到末尾的自动打开文件会立即显示出来。
- **窄面板对齐**：右侧停靠栏较窄、活动标签宽于可视区域时，优先对齐标签
  左边缘，保证文件图标和文件名开头可见。
- **保留无障碍语义**：`role="tab"`、`aria-selected`、`tabIndex` 和单标签
  关闭按钮保持不变；标签边框预留占位，切换时布局不跳动。

### 构建与文档一致性

- `CLAUDE.md` 改为说明 `build-all.ps1 -TrialDays`（以及
  `pkg/constants.TrialDays`），不再引用已移除的 `-Expires`。
- `scripts/release/build-edition.ps1` 移除了失效的 `-Expires` 包装参数。
- `hanger-go/README.md` 版本同步到当前版本；README、手册、CI 手册与发布文档
  的 Node 门槛统一为 `22.22.2+`；根 README 的 Go 版本修正为 `1.26.12`。
- 纳入已审阅的 `ARUHAN.md` 项目指南。

### 验证

- 新增 `test/file-preview-tab-style.test.ts` 回归断言，覆盖活动标签样式与
  自动滚动逻辑。
- `npx vitest run test/file-preview-tab-style.test.ts`、Desktop 前端
  `npm run lint`、`npm run build` 通过。
- 桌面端 CDP 屏幕级测试
  （`ARUHAN_DESKTOP_PREVIEW_TABS_ONLY=1 node hanger-go/scripts/desktop-cdp-smoke.mjs`）
  在真实 Wails 窗口通过：通过真实资源管理器点击打开 14 个长文件名文件，
  最后自动打开的标签滚入可视区，且底色、下划线和字重与未选中标签不同。
- `bash scripts/ci.sh --full` 在 Go 1.26.12 下通过（包含 412 项 Desktop
  前端测试）。
- CN 与 INTL 均以 `-TrialDays 10` 构建；校验和见
  `v2.1.52-SHA256SUMS.txt` 与 `v2.1.52-SHA256SUMS-intl.txt`，已校验通过。

### 已知问题

- Windows 安装包仍未签名。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Setup-2.1.52-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-amd64-2.1.52-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Setup-2.1.52-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-CLI-Setup-2.1.52-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Aruhan-Desktop-Setup-2.1.52-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/Factory-Setup-2.1.52-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-windows-amd64-2.1.52-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-windows-arm64-2.1.52-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-darwin-amd64-2.1.52-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-darwin-arm64-2.1.52-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-amd64-2.1.52-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-linux-arm64-2.1.52-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.52/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.52 is a Desktop file-preview usability release, together with build and
documentation consistency cleanups since v2.1.51.

### Desktop file preview tabs

- **Selected tab is clearly visible**: the active file tab now uses a distinct
  background (`--hg-bg-primary`), a border, a brand-colored bottom underline,
  and semibold text. Previously its background resolved to the same color as
  the preview panel, leaving only a slight text-color difference.
- **Active tab scrolls into view**: opening or switching files now scrolls the
  tab strip so the active tab is visible without manually dragging the
  horizontal scrollbar. Newly auto-opened files appended at the end are shown
  immediately.
- **Narrow dock handling**: when the active tab is wider than the visible tab
  strip in a narrow right dock, the strip aligns the tab's left edge so the
  file icon and the beginning of the file name stay visible.
- **Accessibility preserved**: `role="tab"`, `aria-selected`, roving `tabIndex`
  and per-tab close buttons remain unchanged; tab borders reserve space so
  switching does not shift the layout.

### Build and documentation consistency

- `CLAUDE.md` now documents `build-all.ps1 -TrialDays` (and
  `pkg/constants.TrialDays`) instead of the removed `-Expires` parameter.
- `scripts/release/build-edition.ps1` no longer exposes the dead `-Expires`
  wrapper parameter.
- `hanger-go/README.md` version synced to the current release, Node requirement
  unified to `22.22.2+` across README/manual/CI runbook/release docs, and the
  root README Go version corrected to `1.26.12`.
- Added the reviewed `ARUHAN.md` project guide.

### Validation

- New `test/file-preview-tab-style.test.ts` regression checks cover distinct
  active-tab styling and active-tab auto-scroll wiring.
- `npx vitest run test/file-preview-tab-style.test.ts`, Desktop frontend
  `npm run lint`, and `npm run build` passed.
- Desktop CDP screen-level test
  (`ARUHAN_DESKTOP_PREVIEW_TABS_ONLY=1 node hanger-go/scripts/desktop-cdp-smoke.mjs`)
  passed in a real Wails window: 14 long-named files were opened through real
  Explorer clicks, the last auto-opened tab was scrolled into view, and its
  background/underline/weight differed from inactive tabs.
- `bash scripts/ci.sh --full` passed on Go 1.26.12 (including 412 Desktop
  frontend tests).
- CN and INTL editions were built with `-TrialDays 10`; checksums in
  `v2.1.52-SHA256SUMS.txt` and `v2.1.52-SHA256SUMS-intl.txt` verified.

### Known issues

- Windows installers remain unsigned.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.

</details>
