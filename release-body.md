# Aruhan v2.1.44

**Release date / 发布日期：2026-12-14** · [CN checksums / 国内版校验和](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/SHA256SUMS) · [INTL checksums / 国际版校验和](https://github.com/xizhihao1/Aruhan/releases/download/v2.1.44/SHA256SUMS) · [Gitee](https://gitee.com/guleng2005/Aruhan-AI/releases/tag/v2.1.44)

**⬇ [下载 / Download](https://github.com/xizhihao1/Aruhan-AI/releases/tag/v2.1.44)**

<details name="lang">
<summary><strong>中文 / Chinese</strong></summary>

**⬇ [立即下载 Windows 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Setup-2.1.44-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-amd64-2.1.44-cn.tar.gz) · 全部平台见下表

## 下载 / Download

| 平台 | 安装包 | 说明 | 下载 |
|---|---|---|---|
| Windows | 合集：CLI + 桌面 | 一次安装 CLI 与桌面端。 | [Aruhan 安装包](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Setup-2.1.44-cn.exe) |
| Windows | 单独安装包 | 只安装需要的端。 | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-CLI-Setup-2.1.44-cn.exe) · [桌面](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Desktop-Setup-2.1.44-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Factory-Setup-2.1.44-cn.exe) |
| Windows | 便携 ZIP | 免安装，解压即用。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-windows-amd64-2.1.44-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-windows-arm64-2.1.44-cn.zip) |
| Windows arm64 | TUI 安装器 | Windows ARM 终端界面安装器。 | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 构建用浏览器打开界面。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI 压缩包 | CLI 与 TUI 的 tar.gz 压缩包。 | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-darwin-amd64-2.1.44-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-darwin-arm64-2.1.44-cn.tar.gz) |
| Linux | 桌面应用 | 原生前端；请把匹配的 CLI 放在同一目录（或加入 `PATH`）。headless 二进制启动后用浏览器打开界面。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory 压缩包 | CLI、TUI 与 Factory 的 tar.gz 压缩包。 | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-amd64-2.1.44-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-arm64-2.1.44-cn.tar.gz) |
| VS Code | 扩展 | 在 VS Code 扩展视图安装。 | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-vscode-cn.vsix) |
| 全部 | 完整性校验 | 所有分发文件的校验和。 | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/SHA256SUMS) |

安装、升级、PATH、Gatekeeper 与 SmartScreen 说明见 [INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md)；
完整资产列表在页面最下方。

## 中文


v2.1.44 是一次工程智能升级。代码图现在能为 Aruhan 支持的主流语言解析接口与
继承分派，包括 Go 的隐式接口和 Rust 的 trait。`impact` 与 `callers` 会把
经由接口/父类到达方法的调用方纳入结果，同时不会把兄弟实现的调用方算进来。
本次还落地了 Code Pack M3 真实模型基线与回归门禁，以及证据留存控制。

### 跨语言动态分派

- `impact` / `callers` 沿祖先与后代展开同名同签名方法，不跨兄弟分支；
  上限 4 层 / 200 个类型，在查询期完成。
- Java、Kotlin：成员改为类作用域，接口方法进入符号表，`extends`/`implements`
  变成真实关系。
- C#：类/接口/结构的父类型变成真实关系。
- TypeScript/JavaScript：`extends`/`implements` 边指向真实符号，接口方法
  入符号表，接口类型接收者可解析。
- Python：类方法改为类作用域，基类建立连接。
- Go：接口方法进入符号表，同文件方法挂到接收者类型；根目录是 Go 模块且
  有工具链时用 `go/types` 精确计算接口满足（含嵌入晋升、指针接收者、导入
  别名），否则回退结构化匹配。
- Rust：`trait` 方法与 `impl Trait for Type` 方法改为类作用域；同文件与
  简单名唯一的跨文件 impl 都会连接类型与 trait。
- `cmd/codemapper-metric` 可按 truth JSON 度量分派调用方的 precision /
  recall；Java+Go 对抗夹具为 0 误报 / 100% 召回，并进入 CI。

### Code Pack M3 基线与门禁

- 记录 30 任务真实模型 pilot（DeepSeek CN，`profile=code`）：30/30 通过，
  平均新增 token 7,799.8，0 超时，平均墙钟 52.9s。
- `scripts/scorecard-gate.mjs` 对比发布候选与基线：任务数、通过率、token
  上浮 10%、0 超时、P95 墙钟上浮 25%；退出码 1 阻断候选。
- 付费门禁不进入 `scripts/ci.sh`，每个发布候选单独运行。

### 证据留存与审计

- 证据存储/留存只读报告、配额 dry-run、tombstone 删除。
- 可选 HMAC-SHA256 链（`seq`、`prev_hmac`、`hmac`），通过
  `ARUHAN_EVIDENCE_AUDIT_KEY` 开启。

### 可靠性修复

- 删除已废弃的 `TaskProfile`/`VerifyTask`/`CheckSafety`/`GuidanceEngine`
  自治路径；完成判定继续走验收契约 + 证据账本。
- GoalJob 在同进程心跳竞争下不再重复执行任务（跨进程 flock 前增加租户级
  进程内锁）。
- 桌面端在所有平台拒绝 git 辅助函数中的 `..\` 与绝对路径。
- 证据 pill 的可访问名称包含可见文本（桌面与 VS Code），Windows CDP
  无障碍 smoke 通过。
- Web 控制台测试固定 locale；TUI 布局断言先剥离 ANSI。
- Scorecard 复制任务工作区时跳过构建产物，避免多 GB 拷贝。

### 验证

- `scripts/ci.sh --fast`：gofmt、build、vet、全量 Go 测试、plan-check
  （105/105）、i18n 全部通过。
- 分派夹具：Java、Kotlin、C#、TypeScript、Python、Go、Rust 各 5/5
  调用边；跨文件 Java 与调用方归属回归均有覆盖。
- 索引升级：`code_meta.format` 升到 `4`，下一次 `SyncIndex` 忽略内容
  hash 全量重抽一次；format 与新索引同事务提交，崩溃会重试而不是留下
  新旧符号混用的图。

### 已知问题与升级说明

- 真实私有代码误报率仍需私有/脱敏语料；度量工具已就绪，仓库夹具只是
  CI 门禁。
- Go 精确匹配需要 Go 工具链与模块根；否则结构化回退不展开嵌入晋升、不区分
  指针/值接收者方法集、不解析导入别名。
- Rust 跨文件 impl 只在类型与 trait 简单名在索引中唯一时连边。
- 不内置任何 LSP 服务；Aruhan 使用已安装的服务，缺失时回退到自有抽取器。
- Windows 安装包仍未签名。
- 交互回合的证据账本仍处于影子/双写阶段，默认权威未切换；
  `tool_profile` 仍为 `full`，workset 注入仍为 opt-in。多租户证据隔离、
  跨机 HMAC 复制、artifact blob 存储/配额属于发布后的加固项。

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

**⬇ [Download Aruhan for Windows](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Setup-2.1.44-cn.exe)** —
[macOS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-amd64-cn) · [Linux](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-amd64-2.1.44-cn.tar.gz) · all platforms below

## Download / 下载

| Platform | Package | What it is | Download |
|---|---|---|---|
| Windows | Bundle: CLI + desktop | Single installer for the CLI and desktop app. | [Aruhan bundle installer](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Setup-2.1.44-cn.exe) |
| Windows | Separate installers | Install only the surface you need. | [CLI](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-CLI-Setup-2.1.44-cn.exe) · [Desktop](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Aruhan-Desktop-Setup-2.1.44-cn.exe) · [Factory](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/Factory-Setup-2.1.44-cn.exe) |
| Windows | Portable ZIP | No-install ZIP; unpack and run. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-windows-amd64-2.1.44-cn.zip) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-windows-arm64-2.1.44-cn.zip) |
| Windows arm64 | TUI installer | Terminal UI installer for Windows on ARM. | [amd64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-installer-windows-amd64-cn.exe) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-installer-windows-arm64-cn.exe) |
| macOS | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless builds serve the UI in a browser. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-amd64-cn) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-darwin-arm64-cn) |
| macOS | CLI/TUI tarball | CLI and TUI in a .tar.gz archive. | [Intel](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-darwin-amd64-2.1.44-cn.tar.gz) · [Apple Silicon](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-darwin-arm64-2.1.44-cn.tar.gz) |
| Linux | Desktop app | Native front end; keep the matching CLI in the same folder (or on `PATH`). Headless binary opens a local browser UI. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-linux-amd64-cn) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-linux-arm64-cn) |
| Linux | CLI/TUI/Factory tarball | CLI, TUI and Factory in a .tar.gz archive. | [x64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-amd64-2.1.44-cn.tar.gz) · [arm64](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-linux-arm64-2.1.44-cn.tar.gz) |
| VS Code | Extension | Install from the VS Code Extensions view. | [VSIX](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/aruhan-vscode-cn.vsix) |
| All | Integrity | Checksums for every distributed file. | [SHA256SUMS](https://github.com/xizhihao1/Aruhan-AI/releases/download/v2.1.44/SHA256SUMS) |

Installation, upgrade, PATH, Gatekeeper and SmartScreen notes are in
[INSTALL.md](https://github.com/xizhihao1/Aruhan-AI/blob/main/INSTALL.md); the full asset list is at the bottom of this page.

## English


v2.1.44 is an engineering-intelligence release. The code graph now resolves
interface and inheritance dispatch across the mainstream languages Aruhan
supports, including Go's implicit interfaces and Rust traits. Impact analysis
and caller queries include the callers that reach a method through an
interface or base class, without attributing a sibling implementation's
callers. The release also lands the Code Pack M3 real-model baseline and its
regression gate, plus evidence-retention controls.

### Dynamic dispatch across languages

- `impact` and `callers` expand a method to same-name, same-signature methods
  along ancestors and descendants, never across sibling branches. The walk is
  bounded (4 levels / 200 types) and runs at query time.
- Java and Kotlin: class-scoped members, indexed interface methods, real
  `extends`/`implements` relations.
- C#: class/interface/struct supertypes become real relations.
- TypeScript/JavaScript: `extends`/`implements` edges now point at real
  symbols, interface methods are indexed, and interface-typed receivers
  resolve.
- Python: class methods are class-scoped and base classes are linked.
- Go: interface methods are indexed; same-file methods link to their receiver
  type; interface satisfaction is computed exactly with `go/types` when the
  root is a Go module with a toolchain (including embedded promotion, pointer
  receivers and import aliases), with a structural fallback otherwise.
- Rust: `trait` methods and `impl Trait for Type` methods are class-scoped;
  same-file and unique cross-file impls link types to their traits.
- `cmd/codemapper-metric` measures dispatch caller precision/recall against a
  truth JSON. The adversarial Java+Go fixture is 0 false positives / 100%
  recall and runs in CI.

### Code Pack M3 baseline and gate

- Recorded a 30-task real-model pilot (DeepSeek CN, `profile=code`): 30/30
  passed, 7,799.8 average new tokens, 0 timeouts, 52.9 s average wall clock.
- `scripts/scorecard-gate.mjs` compares a release candidate against the
  baseline: task count, pass rate, +10% token ceiling, zero timeouts and +25%
  P95 wall ceiling. Exit code 1 blocks the release candidate.
- The paid gate stays outside `scripts/ci.sh`; run it per release candidate.

### Evidence retention and audit

- Read-only storage/retention reporting, dry-run quota decisions and
  tombstone-aware deletes for evidence artifacts.
- Optional HMAC-SHA256 chain (`seq`, `prev_hmac`, `hmac`) for tombstones,
  enabled with `ARUHAN_EVIDENCE_AUDIT_KEY`.

### Reliability fixes

- Removed the deprecated `TaskProfile`/`VerifyTask`/`CheckSafety`/
  `GuidanceEngine` autonomy path; completion stays on acceptance contracts
  plus the evidence ledger.
- GoalJob no longer executes one job twice under same-process heartbeat
  contention (per-tenant in-process lock before the cross-process flock).
- Desktop rejects Windows-style `..\` and absolute paths in git helpers on
  every host.
- Evidence pill accessible names include their visible text (desktop and
  VS Code); the Windows CDP accessibility smoke passes.
- Web console tests are locale-pinned; TUI layout assertions strip ANSI first.
- Scorecard workspace copies skip build outputs, avoiding multi-GB fixture
  copies.

### Verification

- `scripts/ci.sh --fast`: gofmt, build, vet, all Go tests, plan-check (105/105)
  and i18n pass.
- Dispatch fixtures: Java, Kotlin, C#, TypeScript, Python, Go and Rust each
  reach 5/5 expected caller edges; cross-file Java and caller-attribution
  regressions are covered.
- Index upgrade: `code_meta.format` is now `4`; the next `SyncIndex` ignores
  content hashes and re-extracts every file once. The format marker commits in
  the same transaction, so a crash retries instead of leaving a mixed graph.

### Known issues and upgrade notes

- True private-code false-positive rate still needs a private/desensitized
  corpus; the harness is ready, the fixture is the CI gate.
- Go exact matching requires a Go toolchain and a module root; otherwise the
  structural fallback does not expand embedded promotion, does not distinguish
  pointer/value receiver method sets, and does not resolve import aliases.
- Rust cross-file impls are linked only when the type and trait simple names
  are unique in the index.
- LSP servers are never bundled; Aruhan uses an installed server when present
  and falls back to its own extractors.
- Windows installers remain unsigned.
- The evidence ledger still runs in shadow/dual-write for interactive turns;
  the default authority is not switched. `tool_profile` stays `full` and
  workset injection stays opt-in. Multi-tenant evidence isolation, cross-
  machine HMAC replication and artifact blob storage/quota remain post-release
  hardening items.

### Tutorials / 教程

| Surface | English | 中文 |
|---|---|---|
| CLI / REPL | [aruhan-cli-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-cli-en.pdf) | [aruhan-cli-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-cli-zh.pdf) |
| TUI | [aruhan-tui-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-en.pdf) | [aruhan-tui-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-tui-zh.pdf) |
| Desktop | [aruhan-desktop-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-en.pdf) | [aruhan-desktop-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-desktop-zh.pdf) |
| VS Code | [aruhan-vscode-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-vscode-en.pdf) | [aruhan-vscode-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-vscode-zh.pdf) |
| Factory | [aruhan-factory-en.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-factory-en.pdf) | [aruhan-factory-zh.pdf](https://gitee.com/guleng2005/Aruhan-AI/releases/download/v2.1.44/aruhan-factory-zh.pdf) |

</details>
