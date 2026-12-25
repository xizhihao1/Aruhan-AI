# Aruhan v2.1.55

**Release date / 发布日期：2026-12-25** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.55/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.55/SHA256SUMS)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.55)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Setup-2.1.55-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-amd64-2.1.55-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Setup-2.1.55-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-CLI-Setup-2.1.55-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Desktop-Setup-2.1.55-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Factory-Setup-2.1.55-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-windows-amd64-2.1.55-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-windows-arm64-2.1.55-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-darwin-amd64-2.1.55-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-darwin-arm64-2.1.55-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-amd64-2.1.55-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-arm64-2.1.55-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.55 改进了语音采集、输入区与编辑重发行为、whisper/ffmpeg 兼容性，以及
本地静态 HTML 预览。

### 语音采集与转写

- **会话式主机录音**：新增 `voice.start` / `voice.stop` / `voice.cancel`
  RPC，可连续录音且不阻塞当前回合。录音单实例互斥、最长 120 秒自动停止；
  `voice.stop` 复用现有 STT 配额/台账与无损 transcript 流程；`voice.cancel`
  终止录音并清理临时音频。返回文本仅插入输入框编辑，绝不自动发送。
- **Desktop 与 VS Code 语音 UI**：优化麦克风弹窗/面板流程、录音状态、取消
  行为、错误文案映射，以及插入到输入框当前光标/选区且不自动发送。
- **whisper/ffmpeg 兼容**：改进 whisper 输出解析、Windows 音频设备枚举、
  真实二进制测试覆盖与 STT 命令错误处理。

### 输入区与编辑重发

- **Desktop 输入区布局**：抽取 composer 布局计算，优化语音/麦克风控件与
  输入区行为，并更新图标与测试。
- **编辑重发历史**：`query.WithHistoryReplace` 标记“请求自带历史为权威”的
  调用，编辑后重发较短消息时会替换运行时旧会话记录，而不是保留更长的旧
  历史；Desktop 与 VS Code 的编辑重发路径均已接入并补测试。
- **daemon/query 可靠性**：更新 voice RPC dispatch/schema、会话原子解析测试
  以及工具/会话处理。

### 桌面文件预览

- **长文件滚动**：约束 CodeMirror 预览/编辑容器高度，使 `.cm-editor` 按面板
  高度解析、滚动留在 `.cm-scroller` 内部；代码/文本预览不再撑出屏幕后被
  `overflow:hidden` 裁掉且没有滚动条。

### 静态 HTML 预览

- **回环静态服务**（`f438decc`）：Desktop 本地静态 HTML 预览改为按目录启动
  回环 HTTP 服务，替代 `srcdoc` iframe，从而支持相对 CSS/JS/图片、根路径
  资源、`localStorage` 和同源 `fetch`。
- **安全边界**：服务限定在 HTML 所在目录，带 token+cookie 鉴权、工作区校验、
  隐藏文件/路径穿越/符号链接拒绝及显式 MIME 类型。

### 已知问题

- 真实麦克风权限、物理音频设备与真实 whisper/ffmpeg 配置仍依赖运行环境；
  测试覆盖 mock/本地可用路径，真实 UI E2E 仅在开发环境验证。
- Windows 二进制与安装包仍未签名。
- v2.1.54 的更新组件限制与既有残余保持不变（Desktop 自动更新只替换桌面程序；
  Factory 服务更新可能需要管理员权限；真实付费媒体/STT/视觉/图片编辑/PLC
  设备验证未执行；Word/macOS 基线待外部环境；PDF 外链保持离线不验证；二进制
  OLE/ActiveX 不解析）。

---

## Validation / 验证

- Full CI (`bash scripts/ci.sh --full`) on release commit `a0c1bf35` (version prep `854ea002` plus the Desktop preview scroll fix): exit 0, 14/14 steps passed; `go test ./...` 2526s; plan-check 105/105; web 182 tests; Desktop Vitest 94 files / 520 tests; VS Code build and settings/RPC checks passed.
- Edition builds (`-Clean -TrialDays 10` for CN and INTL): 59 files each; text leak scan and binary token gate passed (34 binaries per edition); CN and INTL `SHA256SUMS` verified 57/57; `aruhan --version` reports 2.1.55 for both editions; CN/INTL VSIX metadata point to Gitee/GitHub respectively.

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Setup-2.1.55-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-amd64-2.1.55-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Setup-2.1.55-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-CLI-Setup-2.1.55-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Aruhan-Desktop-Setup-2.1.55-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/Factory-Setup-2.1.55-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-windows-amd64-2.1.55-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-windows-arm64-2.1.55-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-darwin-amd64-2.1.55-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-darwin-arm64-2.1.55-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-amd64-2.1.55-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-linux-arm64-2.1.55-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.55/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.55 improves voice capture, composer/edit-resend behavior, whisper/ffmpeg
compatibility, and local static HTML previews.

### Voice capture and transcription

- **Session-based host recording**: added `voice.start` / `voice.stop` /
  `voice.cancel` RPCs for continuous host recording without blocking the turn.
  Recording is single-instance, auto-stops after up to 120 seconds, and
  `voice.stop` reuses the existing STT quota/ledger and lossless transcript
  flow; `voice.cancel` aborts the recorder and removes the temporary clip. Text
  is returned for editing and is never sent automatically.
- **Desktop and VS Code voice UI**: refined microphone dialog/panel flow,
  recording state, cancel behavior, error mapping, and insertion at the active
  cursor/selection without auto-send.
- **whisper/ffmpeg compatibility**: improved whisper output parsing, Windows
  audio device enumeration, real-binary test coverage, and STT command error
  handling.

### Composer and edit-resend

- **Desktop composer layout**: extracted composer layout calculations, refined
  voice/microphone controls and input-area behavior, and updated related icons
  and tests.
- **Edit-and-resend history**: `query.WithHistoryReplace` marks requests whose
  supplied history is authoritative so editing and resending a message replaces
  stale runtime-session transcript instead of keeping the longer old history.
  Wired through Desktop and VS Code edit-resend paths with tests.
- **Daemon/query reliability**: updated voice RPC dispatch/schema, session
  atomic-resolution tests and tool/session handling.

### Desktop file preview

- **Long-file scrolling**: constrained the CodeMirror preview/edit container's
  height so `.cm-editor` resolves to the panel height and scrolling stays inside
  `.cm-scroller`. Code/text previews no longer grow past the screen and get
  clipped without a scrollbar.

### Static HTML preview

- **Loopback static server** (`f438decc`): Desktop local static HTML previews
  now use a per-directory loopback HTTP server instead of a `srcdoc` iframe, so
  relative CSS/JS/images, root-path assets, `localStorage` and same-origin
  `fetch` work.
- **Security boundaries**: serving is confined to the HTML directory with
  token+cookie authentication, workspace validation, hidden-file/traversal/
  symlink rejection and explicit MIME types.

### Known issues

- Real microphone permissions, physical audio devices and real whisper/ffmpeg
  configurations remain environment-dependent; tests cover mocked and
  available local paths, and real UI E2E was verified in the development
  environment only.
- Windows binaries and installers remain unsigned.
- Update/component and existing residuals from v2.1.54 remain (Desktop
  auto-update replaces the desktop binary only; Factory service updates may
  need elevation; paid media/STT/vision/image-edit/PLC device verification not
  performed; Word/macOS baselines external; PDF external links offline-only;
  binary OLE/ActiveX not parsed).

</details>
