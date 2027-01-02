# Aruhan v2.1.60

**Release date / 发布日期：2027-01-02** · [CN checksums](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/SHA256SUMS) · [INTL checksums](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.60/SHA256SUMS)

**⬇ [下载 / Download](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.60)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Setup-2.1.60-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-amd64-2.1.60-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Setup-2.1.60-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-CLI-Setup-2.1.60-cn.exe) · [桌面](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Desktop-Setup-2.1.60-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Factory-Setup-2.1.60-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-windows-amd64-2.1.60-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-windows-arm64-2.1.60-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-darwin-amd64-2.1.60-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-darwin-arm64-2.1.60-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-amd64-2.1.60-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-arm64-2.1.60-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.60 是终端帮助与桌面启动性能补丁：`?` 快捷键浮层明确写出权限/工作模式
快捷键并支持中文全角 `？`；同时解决桌面启动时加载聊天记录慢的两大主因
（消息归档重建与重复回传）。

### TUI 快捷键帮助（`?` 浮层）

- **权限模式快捷键可见**：常规窗口高度下 `?` 实际显示的精简帮助现在列出
  `Ctrl+Y`——权限模式：安全 → 自动 → YOLO（YOLO 需连按两次），以及 `Shift+Tab`
  工作模式：执行 ↔ 计划、`F2` 文件访问范围和 `Ctrl+T` 思考档位；完整版另加
  `Ctrl+Y ×2`“10 秒内再按一次确认 YOLO，否则取消”。
- **文案更明确**：状态栏、快捷键描述和模式切换提示里含糊的“切换模式 /
  Toggle Mode”改为明确指明权限模式（`权限模式` / `Permission Mode`）；中英文
  通过 i18n 跟随界面语言切换。
- **支持全角 `？`**：中文输入法下 Shift+/ 出全角 `？`，现在 `?` 与 `？` 在输入框
  为空时都可打开/关闭帮助浮层（`Esc`、`F1` 照旧）；输入框有内容时 `？` 仍作为
  普通文本插入。banner、关闭提示和帮助条目都写明 `?/？` 与 `F1`。

### 桌面启动聊天记录加载（承接 v2.1.59）

在真实归档（245MB、27 个日志共 218MB、有效内容 51MB）上实测：`load?full=1`
从 5.2–6.7s 降到冷启约 0.8s / 热启约 0.7s。

- **归档重建（Go）**：日志重建改为整文件读入按行切片（字节定位快路径 + 完整
  解码回退），不再逐行 `bufio.Scanner` 两次 `json.Unmarshal`；写日志直接拼
  `{"h","m"}`（仅消息含换行时 `json.Compact`），不再 `json.Marshal(RawMessage)`；
  load/history 响应按字节拼装，避免对 ~51MB 二次校验；快照校验用 `json.Valid`
  + 首尾括号；墓碑判定不再 Unmarshal 整个数组。
- **压缩策略**：日志软上限 32MB → 16MB，且要求日志体积大于最新版本体积的
  1.8 倍才重写——活跃任务不再反复整文件重写，冷任务膨胀日志一次性收敛；升级后
  首次启动会顺带压缩已有的超大日志。
- **恢复后不再回传（前端）**：`ARCHIVE_RECOVER` 在归档队列中把恢复的快照登记为
  已投递，持久化挂点不再把刚下载的 51MB 原样 POST 回归档。
- **回收站巨键瘦身**：任务回收站条目在内存中保留消息体，但落盘不带消息体；
  存量的 6.8MB `aruhan_trash` 在启动时瘦身到 ≤256KB（它曾把每个 per-task 缓存
  预算压到 0KB）。软删除不删 Go 归档，恢复后历史从
  `/api/messages/archive/history` 回捞。
- **不再重复拉活动任务历史**：启动时活动任务的历史请求会等全量归档恢复落定，
  并跳过已被 `ARCHIVE_RECOVER` 覆盖的任务（之前活动任务的 24MB 会被再下载一次）。
- **冷任务懒加载（B）有意不做**：2026-10-19 的窗口化尝试因回捞失败会让历史永久
  缩水而被回退，在重新证明回捞成功语义前保持启动全量恢复。

### 兼容性

- 无需手动改配置或迁移数据。
- TUI 帮助输入：`?`/`？` 空输入时切换；`F1` 始终可切换。
- 升级后首次启动桌面端会一次性刷新存量归档（日志 `[archive] journal compacted ...`）。

### 验证

- 版本准备提交上完整本地门禁（`bash scripts/ci.sh --full`，退出码 0）：gofmt、
  `go build ./...`、`go vet ./...`、`go test -count=1 ./...`、plan-check、i18n
  门禁、govulncheck、npm audit、服务安装器、Web 控制台测试与构建、VS Code
  构建与检查、桌面 Go 测试与桌面 Vitest（102 文件 / 582 用例）。
- 定向测试：`TestHelpToggleAcceptsFullWidthQuestionMark`、`TestHelpOverlay*`、
  `desktop-wails` 归档/日志/墓碑/压缩测试、`archive-startup-recover.test.ts`、
  `archive-queue.test.ts`、`quota-mirror.test.ts`；i18n 门禁与 brand gate 通过。
- 经典 conhost 实机窗口验证：全角 `？` 可打开、再按可关闭帮助浮层；浮层列出
  `Ctrl+Y / Shift+Tab / F2 / Ctrl+T`。
- 真实 245MB 归档副本计时：`load?full=1` 冷启 6.7s → 0.75–1.42s（首次含压缩），
  热启 0.7–0.73s；活动任务 `history` 0.16s。
- 版别构建（`-Clean -TrialDays 10`）：CN 与 INTL 各暂存 71 个文件；`aruhan --version`
  显示 `2.1.60 (CN edition)` / `2.1.60 (International edition)`；SHA-256 校验通过。
  清单见 `v2.1.60-SHA256SUMS.txt` / `v2.1.60-SHA256SUMS-intl.txt`。

### 已知问题

- Windows 二进制与安装包仍未签名（SmartScreen 选择“更多信息”→“仍要运行”）。
- 桌面端冷任务懒加载（B）仍按上述原因暂缓。
- 之前版本的既有环境相关残余保持不变（真实付费媒体/STT/视觉/PLC 设备验证、
  macOS 基线、二进制 OLE/ActiveX 不解析、PDF 外链保持离线不验证）。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Setup-2.1.60-cn.exe)** —
[macOS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-amd64-cn) · [Linux](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-amd64-2.1.60-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Setup-2.1.60-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-CLI-Setup-2.1.60-cn.exe) · [Desktop](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Aruhan-Desktop-Setup-2.1.60-cn.exe) · [Factory](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/Factory-Setup-2.1.60-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-windows-amd64-2.1.60-cn.zip) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-windows-arm64-2.1.60-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-darwin-amd64-2.1.60-cn.tar.gz) · [Apple Silicon](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-darwin-arm64-2.1.60-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-linux-amd64-cn) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-amd64-2.1.60-cn.tar.gz) · [arm64](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-linux-arm64-2.1.60-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.60/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://gitee.com/guleng2005/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.60 is a terminal-help and desktop-startup performance patch. It makes
the `?` shortcut overlay name the permission/work-mode shortcuts explicitly
and accept the Chinese full-width `？`, and removes the two biggest causes of
slow desktop history loading at startup (message-archive rebuild and
duplicate re-upload).

### TUI shortcut help (`?` overlay)

- **Permission mode shortcut visible**: the compact help overlay (what `?`
  shows at normal window heights) now lists `Ctrl+Y` — permission mode: safe
  → auto → YOLO (press twice for YOLO) — plus `Shift+Tab` work mode:
  act ↔ plan, `F2` file access scope and `Ctrl+T` thinking effort. The full
  overlay adds the second `Ctrl+Y` confirmation hint (`within 10s, otherwise
  cancelled`).
- **Clearer wording**: ambiguous “Switch mode / 切换模式” labels in the status
  bar, shortcut descriptions and mode-switch toast now name the permission
  mode (`权限模式` / `Permission Mode`); zh/en follow the UI language through
  i18n.
- **Full-width `？` accepted**: with a Chinese IME, Shift+/ produces `？`;
  both `?` and `？` now toggle the help overlay when the input is empty and
  close it while open (`Esc` and `F1` work as before). With text in the
  input, `？` is still inserted as normal text. Banner, close hint and help
  rows document `?/？` and `F1`.
- **Tool calls spacing carried from v2.1.59**: no change in this release.

### Desktop startup history loading (builds on v2.1.59)

Measured on the real archive (245MB, 27 journals / 218MB, active data only
51MB): `load?full=1` fell from 5.2–6.7s to ~0.8s cold / ~0.7s warm.

- **Archive rebuild (Go)**: journal reconstruction reads the whole `.jsonl`
  and slices lines (byte-positioned fast path, full-decode fallback) instead
  of `bufio.Scanner` with two full `json.Unmarshal` per line; journal lines
  are written directly (compacting only when a message has newlines) instead
  of `json.Marshal(RawMessage)`; load/history responses are assembled
  byte-wise instead of revalidating ~51MB; snapshot checks use `json.Valid`
  plus bracket check; tombstone detection no longer unmarshals the array.
- **Compaction policy**: journal soft limit 32MB → 16MB and compaction now
  also requires the log to exceed 1.8× the latest-version bytes — active
  tasks are no longer rewritten repeatedly while cold bloated logs converge
  once. Oversized existing logs are compacted on the first startup after
  upgrade.
- **No re-upload after recovery (frontend)**: `ARCHIVE_RECOVER` marks
  recovered snapshots as delivered in the archive queue, so the persistence
  hook no longer re-POSTs the just-downloaded 51MB back to the message
  archive.
- **Recycle-bin key slimmed**: task trash entries keep their message bodies
  in memory but are persisted without them; a bloated `aruhan_trash` key
  (6.8MB measured, which drove every per-task localStorage budget to 0KB) is
  slimmed to ≤256KB on startup. Soft delete keeps the Go archive, so restored
  history rehydrates from `/api/messages/archive/history`.
- **No duplicate active-task fetch**: the startup history fetch for the
  active task now waits for the full archive load and skips tasks already
  covered by `ARCHIVE_RECOVER` (previously the active task's 24MB was
  downloaded a second time).
- **Lazy loading of cold tasks (B) is intentionally not enabled**: the
  2026-10-19 windowing attempt was reverted because failed recovery shrank
  histories permanently; full startup recovery stays until its failure
  semantics are re-proven.

### Compatibility

- No configuration or data migration required.
- TUI help input: `?`/`？` empty-input toggle; `F1` always toggles.
- The first desktop start after upgrading refreshes existing archives once
  (logged as `[archive] journal compacted ...`).

### Verification

- Full local gate on the release prep (`bash scripts/ci.sh --full`, exit 0):
  gofmt, `go build ./...`, `go vet ./...`, `go test -count=1 ./...`,
  plan-check, i18n guard, govulncheck, npm audit, service installers, web
  console tests + build, VS Code build and checks, desktop Go tests and
  desktop Vitest (102 files / 582 tests).
- Targeted: `TestHelpToggleAcceptsFullWidthQuestionMark`,
  `TestHelpOverlay*`, `desktop-wails` archive/journal/tombstone/compaction
  tests, `archive-startup-recover.test.ts`, `archive-queue.test.ts`,
  `quota-mirror.test.ts`; i18n guard and brand gate pass.
- Real classic-conhost window check: full-width `？` opens and closes the help
  overlay; overlay lists `Ctrl+Y / Shift+Tab / F2 / Ctrl+T`.
- Archive timing on a copy of the real 245MB archive: `load?full=1` 6.7s cold
  → 0.75–1.42s (first run includes compaction), warm 0.7–0.73s; active-task
  `history` 0.16s.
- Edition builds (`-Clean -TrialDays 10`): CN and INTL staged 71 files each;
  `aruhan --version` reports `2.1.60 (CN edition)` /
  `2.1.60 (International edition)`; SHA-256 checksums verified. Checksums:
  `v2.1.60-SHA256SUMS.txt` / `v2.1.60-SHA256SUMS-intl.txt`.

### Known issues

- Windows binaries and installers remain unsigned (SmartScreen: More info →
  Run anyway).
- Desktop cold-start lazy loading (B) remains deferred as above.
- Environment-dependent residuals from earlier releases remain (real paid
  media/STT/vision/PLC device verification, macOS baselines, binary
  OLE/ActiveX not parsed, PDF external links remain offline-only).

</details>
