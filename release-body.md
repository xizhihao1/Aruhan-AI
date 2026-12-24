# Aruhan v2.1.53

**Release date / 发布日期：2026-12-25** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.53/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.53)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Setup-2.1.53-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-amd64-2.1.53-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Setup-2.1.53-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-CLI-Setup-2.1.53-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Desktop-Setup-2.1.53-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Factory-Setup-2.1.53-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-windows-amd64-2.1.53-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-windows-arm64-2.1.53-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-darwin-amd64-2.1.53-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-darwin-arm64-2.1.53-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-amd64-2.1.53-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-arm64-2.1.53-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.53 是 v2.1.52 以来的文档质量、媒体/PLC 对等与桌面稳定性版本。

### 桌面端可靠性与交互

- **附件与输入栏加固**：取消原生文件选择对话框不再导致 Windows 桌面闪退；
  修复所有文件打开入口、预览宽度自适应、任务级预览隔离与左侧栏任务重命名。
- **文档版式预览**：Desktop 与 VS Code 支持通过本机 LibreOffice 显式打开
  docx/xlsx/pptx/pdf 版式预览，支持翻页、本地化失败态与按请求精确取消
  （`document.render_preview` / `document.cancel_preview`，可选 `request_id`）。
- **Mermaid 渲染隔离**：先解析校验，对含风险字符的 flowchart 节点标签做保守
  自动加引号修复；关闭 Mermaid 错误图注入并清理临时节点；聊天区自动滚动只
  更新自身容器，`html/body` 使用 `overflow: clip`，避免 Mermaid 解析失败把整窗
  顶起或布局错位。
- **国际化与发行版隔离**：CLI、Desktop、VS Code 与 Factory 的 CN/INTL 文案、
  生成文件与发布二进制 token 门禁保持一致。

### 文档生成与 Office 工作流

- **工具与契约**：显式 docs 工具 profile、`ARUHAN_TOOL_PROFILE=auto` 自动路由、
  `ARUHAN_DOC_LIGHT_CONTRACT=1` 显式 opt-in 轻契约（默认关闭）、提示词/工具
  schema 去重与任务级 ToolSearch 保留。
- **DOCX**：确定性零模型 linter（包/XML/目录/表格/字体/页眉页脚/元数据检查），
  lint error 阻断 `docs_rubric` 证据、warning 仅诊断；追加样式感知、CJK 字体
  解析、页眉页脚、可选 `cover_toc_body` 分节页码与前置空白页眉页脚、读取回显
  表格与元数据，以及安全的 SmartArt/嵌入 OOXML 文本提取。
- **XLSX**：追加行沿用样式/数字格式/列宽；图表引用与缓存刷新；条件格式、数据
  验证与纵向合并单元格范围同步；公式错误报告与读取检查。
- **PPTX 与 PDF**：按演示顺序读取与备注映射、表格/图表文本提取、追加页修复；
  PDF references 离线解析命名动作与远程目标（不联网）、版式预览与 RichPDF
  换行/空白修复。
- **证据与门禁**：docs rubric/evidence 集成、渲染门禁扩展与受控 DeepSeek A/B
  记录；复核后 W1 auto 保持显式 opt-in，轻契约恢复默认关闭的显式 opt-in。

### 媒体、语音与 PLC 对等

- **音频治理**：独立 `audio.json` 模型目录、配额/计价/用量/资产存储，API/
  控制台/客户端管理以及 `factory media prune-audio-*` 清理命令。
- **CN/INTL 媒体对等**：CN 通义 Qwen TTS/ASR 与数字人适配器；视频首尾帧/图片
  参数能力矩阵；受控 opt-in 通义临时上传 broker；未核验图片编辑/视觉评审
  契约保持失败关闭，仅提供显式 mock 路径。
- **语音与数字人**：结果气泡内联 TTS 播放、daemon 主机录音与
  `voice.transcribe` / `voice.cancel` RPC、Desktop/VS Code 麦克风入口、数字人
  结构化提交/状态 RPC 与两端表单/视频预览。
- **工业/PLC**：从 `io-map.yaml` 生成 ST/SCL、MCU C 头文件、Modbus 映射、HMI
  tags、测试向量与 manifest 的 `PLCIntegrationPack`；可选 `PLCVerify` 外部
  适配器；导出路径/导入落盘选项；只读 Modbus FC1/FC2；支持认证/加密与 X.509
  用户认证的 OPC UA 会话；PLC 包/planner/安装脚本分发。

### 构建、安全与验证

- 发布定版 staging 自动执行发行版二进制 token 门禁，与
  `check-edition-binary.mjs` 共用 token 清单；`Makefile e2e-editions` 增加两端
  检查。
- 依赖与供应链清理（`es-toolkit` 1.53.1 override、govulncheck、生产
  `npm audit`）。
- Go、Web、VS Code 与 Desktop 均覆盖 CI 与定向回归；最终验证证据见下方。

### 已知问题

- Windows 二进制与安装包仍未签名。
- 真实付费媒体/STT/图片编辑/视觉模型调用与真实 PLC 设备/编译器未验证（无媒体
  付费额度，外部硬件/工具链不可用）；相关路径保持显式门禁或仅 mock。
- Microsoft Word 与 macOS Office/Keynote 人工基线仍待外部环境；PDF 外链可达性
  按离线策略不联网验证。
- 二进制 OLE/ActiveX 仅识别不解析；嵌入 OOXML 文本仅提取 1 层。
- 本地试用标记是使用护栏而非不可篡改的授权边界；付费授权仍以服务端租约
  校验为准。

---

## Validation / 验证

- **Validation baseline `152b2f98`** (code identical to the release tag; the release commit adds release docs and the rebuilt tracked web console asset): all 14 full-CI gates passed. The `bash
  scripts/ci.sh --full` run completed gofmt (7s), go build (33s), go vet (13s),
  go test `./...` (1911s), plan-check 105/105 (53s), i18n guard + CN baseline
  (1s), govulncheck (18s), npm audit `--omit=dev` (83s), service installer tests
  (7s) and web npm test/build (65s). That run stopped at the VS Code extension
  step because three `node_modules` directories had been emptied externally;
  after `npm ci` restored dependencies, the same commit passed VS Code extension
  lint/build/settings guards/webview/i18n/event checks (35+48+77+49 guards),
  Desktop frontend build (101 files, total gzip 2,494,194), Desktop Go tests,
  and Desktop Vitest (90 files / 507 tests).
- **Edition builds**: CN and INTL artifacts built with `build-all.ps1 -Clean` /
  `-Edition intl -Clean -TrialDays 10`; each edition has 59 files, 34 binaries
  passed the edition token gate, and all 57 checksum entries per edition verified
  (`sha256sum -c` exit 0). Checksums are in `v2.1.53-SHA256SUMS.txt` (CN) and
  `v2.1.53-SHA256SUMS-intl.txt` (INTL).
- **Targeted regressions**: Mermaid repair/diagram and chat scroll containment
  16 tests passed; Desktop frontend build passed (101 files, 2,494,194 gzip);
  engine/query/eval regressions after the W2.1 opt-in revert passed
  (`internal/engine` 67.7s, `internal/query` 23.3s, `internal/eval` 2.3s).

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Setup-2.1.53-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-amd64-2.1.53-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Setup-2.1.53-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-CLI-Setup-2.1.53-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Aruhan-Desktop-Setup-2.1.53-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/Factory-Setup-2.1.53-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-windows-amd64-2.1.53-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-windows-arm64-2.1.53-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-darwin-amd64-2.1.53-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-darwin-arm64-2.1.53-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-amd64-2.1.53-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-linux-arm64-2.1.53-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.53/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.53 is a document-quality, media/PLC parity and Desktop stability release
since v2.1.52.

### Desktop reliability and UI

- **Attachment and composer hardening**: native file-dialog cancellation no
  longer crashes the Windows app; all file-open entry points, preview width
  adaptation, task-scoped preview isolation and sidebar task rename are fixed.
- **Explicit document layout preview**: Desktop and VS Code can open a real
  LibreOffice-rendered layout preview for docx/xlsx/pptx/pdf, with page
  navigation, localized failure states and request-scoped cancel
  (`document.render_preview` / `document.cancel_preview` with optional
  `request_id`).
- **Mermaid rendering containment**: risky flowchart node labels are repaired
  conservatively before parsing, parse-before-render avoids injecting error
  diagrams into `document.body`, temporary Mermaid nodes are cleaned up, and
  chat auto-scroll now updates only its own container with `html/body
  overflow: clip`. This prevents a failed Mermaid block from shifting or
  breaking the whole Desktop window.
- **i18n and edition separation**: CN/INTL strings, generated i18n files and
  release binary token gates stay consistent across CLI, Desktop, VS Code and
  Factory.

### Document generation and Office workflows

- **Token-aware tools and contracts**: explicit docs tool profile, automatic
  docs routing behind `ARUHAN_TOOL_PROFILE=auto`, opt-in light contract via
  `ARUHAN_DOC_LIGHT_CONTRACT=1` (default off), schema/prompt deduplication and
  task-scoped ToolSearch retention.
- **DOCX**: deterministic zero-model linter (package/XML/TOC/table/font/
  header-footer/metadata checks) with structured results; lint errors block
  `docs_rubric` evidence while warnings stay advisory; style-aware append,
  CJK font resolution, running headers/footers, opt-in `cover_toc_body` section
  page numbering with blank front-matter header/footer, tables and metadata in
  read-back, plus safe SmartArt and embedded OOXML text extraction.
- **XLSX**: append-row style/number-format/width carry-over; chart reference
  and cache refresh; conditional-formatting, data-validation and vertical
  merged-cell range extension; formula-error reporting and read-back checks.
- **PPTX and PDF**: presentation-order reading and notes mapping, table/chart
  text extraction, append-slide correctness, PDF references offline parsing
  (including named actions and remote targets without fetching), render
  previews and RichPDF whitespace/wrapping fixes.
- **Evidence and gates**: docs rubric/evidence integration, render gate
  expansion (XLSX/TOC/LongTable/TemplatePPTX/GeometryFonts/W3Layout/W4Append/
  W38PageNumberMode) and controlled DeepSeek A/B records; W1 auto remains
  opt-in and the light contract remains opt-in default off after review.

### Media, voice and PLC parity

- **Audio governance**: independent `audio.json` catalog, quotas, pricing,
  usage and asset stores with API/console/client management and
  `factory media prune-audio-*` maintenance commands.
- **CN/INTL media parity**: CN Tongyi Qwen TTS/ASR and DigitalHuman adapters;
  model-level video frame/image capability matrices; brokered Tongyi temporary
  uploads behind explicit opt-in; unverified image-edit/vision-review contracts
  stay fail-closed with explicit mock-only paths.
- **Voice and digital humans**: inline TTS playback in result bubbles, daemon
  host recording and `voice.transcribe` / `voice.cancel` RPCs, Desktop and
  VS Code microphone input, structured digital-human submit/status RPCs and
  Desktop/VS Code forms with video preview.
- **Industrial/PLC**: `PLCIntegrationPack` from `io-map.yaml` (ST/SCL, C header,
  Modbus map, HMI tags, test vectors, manifest), optional `PLCVerify` external
  adapter, path/import-export options, read-only Modbus FC1/FC2, authenticated
  and encrypted OPC UA sessions with X.509 user authentication, and PLC
  pack/planner/installer distribution.

### Build, security and verification

- Release staging now runs the edition binary token gate automatically using
  the same token list as `check-edition-binary.mjs`; `Makefile e2e-editions`
  checks both editions.
- Dependency and supply-chain cleanups (`es-toolkit` 1.53.1 override,
  govulncheck, production `npm audit`).
- CI and targeted regressions cover Go, Web, VS Code and Desktop; see
  Validation below for the final release build evidence.

### Known issues

- Windows binaries and installers remain unsigned.
- Real paid media/STT/image-edit/vision-model provider calls and real
  PLC devices/compilers were not verified (no paid media quota; external
  hardware/toolchains unavailable). Those paths remain explicitly gated or
  mock-only.
- Microsoft Word and macOS Office/Keynote baselines remain pending external
  environments; PDF external-link reachability is intentionally not fetched.
- Binary OLE/ActiveX objects are identified but not parsed; only one level of
  embedded OOXML text is extracted.
- The local trial marker is a usage guardrail, not a tamper-proof license
  boundary; server-side lease verification remains the authority for paid
  licenses.

</details>
