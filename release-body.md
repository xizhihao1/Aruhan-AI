# Aruhan v2.1.41

**Release date / 发布日期：2026-12-08** · [CN checksums / 国内版校验和](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.41/SHA256SUMS) · [GitHub CN](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.41)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.41)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Setup-2.1.41-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-amd64-2.1.41-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Setup-2.1.41-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-CLI-Setup-2.1.41-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Desktop-Setup-2.1.41-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Factory-Setup-2.1.41-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-windows-amd64-2.1.41-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-windows-arm64-2.1.41-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-darwin-amd64-2.1.41-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-darwin-arm64-2.1.41-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-amd64-2.1.41-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-arm64-2.1.41-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/master/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.41 是一次可靠性补丁。它让文件访问失败给出可执行原因，补上"系统提示点名的
工具"和"模型真正能看到的工具"之间的缺口，并加固了两条真实会话里反复撞到的
守卫报错。同时修复了 Windows 下 worktree 清理可能删除共享运行态的问题。

### 文件访问与预览可靠性

- **相对路径按 workspace 根解析。** daemon 文件 RPC（`file.read` / `file.write`）
  和桌面预览不再按进程 cwd（桌面/IDE 拉起时是安装目录）解析相对路径。
  `internal/x.go` 现在解析到活跃 workspace 内；`../` 逃逸仍会被拒绝。
- **预览失败会说清原因。** 文件不存在、路径在工作区外、超过 8 MB 读取上限、
  daemon 未就绪、读取超时分别给出不同提示，不再统一显示"加载失败"。失败态
  按文件路径记录（不是 tab 下标），关闭标签不会把错误串到别的文件；重试会先
  清空失败态再加载。
- **权限档位文案更准确。** "全电脑文件"明确说明它作用于 AI 工具；桌面预览
  即使在整机模式下也仍然只限当前工作区。

### 系统提示与工具列表保持一致

- **提示词点名的工具进入请求。** PowerShell、Skill、SkillDiscovery、Agent、
  ExitWorktree、ShellOutput、KillShell 加入 Tier-0 核心集（以及动态核心）。
  此前它们只能通过 `ToolSearch` 发现，导致模型在 Windows 上持续用 Git Bash
  的 `ls`/`grep`，或声称 Agent/Skill 不存在。
- **默认分层也能用 ToolSearch 发现工具。** 非空、小结果集的搜索命中在默认与
  动态分层下都会提升进下一轮请求；此前提升只在 `ARUHAN_DYNAMIC_TOOLS=1` 时
  生效，默认会话看得到搜索结果却永远进不了 tools 数组。
- **提示词遵守会话白名单。** PromptBuilder 的可用工具集现在与请求构建器使用
  同一套 allowlist/只读判定，Factory 工位和只读会话不会再被要求调用必然被
  拒绝的工具。
- 注入的 git 上下文不再引用不存在的 `BashTool`。

### 可执行的守卫报错

- **`verify_cmd` 拒绝信息说明契约。** 报错现在给出实际执行 shell（Windows 为
  cmd.exe，其他平台为 sh）、工作区根 cwd、禁止的组合字符，以及 `-C` 类
  目录参数替代写法，避免模型反复尝试 `cd x && ...`。
- **MultiEdit 歧义指向真实文件。** 行号改为按磁盘原文计算（失败的 MultiEdit
  整体回滚，磁盘未变）；如果是前序内存 edit 才制造了歧义，会明确标注行号来源
  是内存，并说明磁盘文件未修改。

### Factory 与测试可靠性

- **worktree 删除先断开共享链接。** Windows 下 `git worktree remove` 可能沿
  junction 删除共享的 `.factory/memory` 或 `node_modules`；清理现在先断开这些
  链接再删除 worktree。
- WinPTY Ctrl+C 测试不再依赖控制台回显，改为等待命令自身输出的就绪标记，
  在 WinPTY 下稳定通过。

### 安全

- `dompurify` 在其声明的 `^3.4.17` 范围内升级到 3.5.1；`npm audit --omit=dev`
  为 0。

### 验证

- `scripts/ci.sh --full`：`ALL CHECKS PASSED (full)` —— 全量 Go 测试
  （1806s）、gofmt/build/vet、plan-check、i18n、govulncheck、npm audit、
  web、VS Code、desktop Go、desktop 前端（69 文件 / 364 测试）。
- 真实 Wails/WebView2 CDP UI smoke 通过：设置导航、模型设置、终端 13 项、
  Git 暂存/提交/分支，以及 Cron/任务/团队/技能/记忆/智能体/Hook/MCP 的创建
  删除；截图已核对。
- CN 与 INTL 两个发行版由同一源码构建，各自带 SHA256 清单。

### 已知问题与升级说明

- Windows 二进制与安装包仍未签名；SmartScreen 可能提示。
- 桌面预览按设计仍限工作区；工作区外文件请在工具中使用绝对路径。
- 教程内容与 2.1.40 一致，仅更新版本标识。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Setup-2.1.41-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-amd64-2.1.41-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Setup-2.1.41-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-CLI-Setup-2.1.41-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Aruhan-Desktop-Setup-2.1.41-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/Factory-Setup-2.1.41-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-windows-amd64-2.1.41-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-windows-arm64-2.1.41-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-darwin-amd64-2.1.41-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-darwin-arm64-2.1.41-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-amd64-2.1.41-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-linux-arm64-2.1.41-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/master/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.41 is a reliability patch. It makes file-access failures actionable,
closes the gap between the tools the system prompt names and the tools the model
can actually see, and hardens two guard messages that models kept hitting in
real sessions. It also fixes a Windows worktree cleanup bug that could delete
shared runtime state.

### File access and preview reliability

- **Relative paths resolve against the workspace root.** The daemon file RPC
  (`file.read` / `file.write`) and the desktop preview no longer resolve
  relative paths against the process cwd (the install directory when launched
  by the desktop/IDE). `internal/x.go` now resolves inside the active
  workspace; `../` escapes are still rejected.
- **Preview failures say what happened.** A missing file, a path outside the
  workspace, the 8 MB read cap, an unavailable daemon and a timeout now produce
  distinct messages instead of one generic “load failed”. The failure state is
  keyed by file path (not tab index), so closing a tab cannot leak an error onto
  another file, and Retry clears the state before reloading.
- **Scope copy is explicit.** “Full disk” now states that it applies to AI
  tools; the desktop preview remains workspace-scoped even in full-disk mode.

### The prompt and the tool list now agree

- **Tools named by the prompt are in the request.** PowerShell, Skill,
  SkillDiscovery, Agent, ExitWorktree, ShellOutput and KillShell joined the
  Tier-0 core set (and the dynamic core). Previously they were reachable only
  through `ToolSearch`, so the model kept using Git Bash `ls`/`grep` on Windows
  or claimed that Agent/Skill did not exist.
- **ToolSearch discovery works in the default tier.** Non-empty, narrow search
  hits are promoted into the next request in both the default and dynamic
  tiers; previously promotion was gated on `ARUHAN_DYNAMIC_TOOLS`, so default
  sessions could see a tool in the search result but never in the tools array.
- **Session allowlists are honored by the prompt.** The PromptBuilder's enabled
  tool set now applies the same allowlist/read-only predicates as the request
  builder, so Factory stations and read-only sessions are not instructed to
  call tools that will be rejected.
- The injected git context no longer refers to a non-existent `BashTool`.

### Actionable guard failures

- **`verify_cmd` rejections explain the contract.** The error now names the
  executing shell (cmd.exe on Windows, sh elsewhere), the workspace-root cwd,
  the forbidden chaining characters, and the `-C`-style alternative, instead of
  letting the model retry `cd x && ...`.
- **MultiEdit ambiguity points at the real file.** Line numbers now come from
  the on-disk file, because a failed MultiEdit writes nothing. When an earlier
  in-memory edit is what made the match ambiguous, the message labels the
  numbers as memory-based and states that the file was not modified.

### Factory and test reliability

- **Worktree removal detaches shared links first.** On Windows, `git worktree
  remove` could follow junctions and delete shared `.factory/memory` or
  `node_modules`; the cleanup now detaches those links before removing the
  worktree.
- The WinPTY Ctrl+C test no longer depends on console echo: it waits for a
  command-emitted readiness marker, so it is stable under WinPTY.

### Security

- `dompurify` is updated to 3.5.1 within its declared `^3.4.17` range;
  `npm audit --omit=dev` is clean.

### Verification

- `scripts/ci.sh --full`: `ALL CHECKS PASSED (full)` — all Go tests
  (1806s), gofmt/build/vet, plan-check, i18n, govulncheck, npm audit, web,
  VS Code, desktop Go, and desktop frontend (69 files / 364 tests).
- A real Wails/WebView2 CDP UI smoke passed: settings navigation, model
  settings, 13 terminal checks, Git staging/commit/branch, and CRUD for
  cron/task/team/skill/memory/agent/Hook/MCP; screenshots were reviewed.
- CN and INTL editions are built from the same source with their own SHA256
  manifests.

### Known issues and upgrade notes

- Windows binaries and installers are still unsigned; SmartScreen may warn.
- The desktop preview remains workspace-scoped by design; use absolute paths
  in tools for files outside the workspace.
- Tutorial content is unchanged from 2.1.40 apart from the version label.

### Tutorials / 教程

Bilingual PDF tutorials for every surface / 各端中英双语 PDF 教程：

| Surface | English | 中文 |
|---|---|---|
| CLI / REPL | [aruhan-cli-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-cli-en.pdf) | [aruhan-cli-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-cli-zh.pdf) |
| TUI | [aruhan-tui-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-en.pdf) | [aruhan-tui-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-tui-zh.pdf) |
| Desktop | [aruhan-desktop-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-en.pdf) | [aruhan-desktop-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-desktop-zh.pdf) |
| VS Code | [aruhan-vscode-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-vscode-en.pdf) | [aruhan-vscode-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-vscode-zh.pdf) |
| Factory | [aruhan-factory-en.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-factory-en.pdf) | [aruhan-factory-zh.pdf](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.41/aruhan-factory-zh.pdf) |

</details>
