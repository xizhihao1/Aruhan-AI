# Release v2.1.58 — International edition / 国际版

**Version v2.1.58** · **International edition** · [README](README.md) · [Install](INSTALL.md) · [License](LICENSE) · [Disclaimer](DISCLAIMER.md)

Aruhan is a local-first AI engineering workspace: CLI, terminal UI, desktop
app, VS Code extension, and the Factory control plane share one runtime and
one configuration directory. This release contains compiled artifacts only.

## Assets

| Asset | Bytes |
|---|---|
| **darwin/aruhan-darwin-amd64-2.1.58-intl.tar.gz** | 46542961 |
| **darwin/aruhan-darwin-arm64-2.1.58-intl.tar.gz** | 43934120 |
| **darwin/factory-darwin-amd64-2.1.58-intl.tar.gz** | 48587868 |
| **darwin/factory-darwin-arm64-2.1.58-intl.tar.gz** | 45685846 |
| **linux/aruhan-linux-amd64-2.1.58-intl.tar.gz** | 45831347 |
| **linux/aruhan-linux-arm64-2.1.58-intl.tar.gz** | 42359686 |
| **linux/factory-linux-amd64-2.1.58-intl.tar.gz** | 47857975 |
| **linux/factory-linux-arm64-2.1.58-intl.tar.gz** | 44084978 |
| **vscode/aruhan-vscode-intl.vsix** | 95371370 |
| **windows/Aruhan-CLI-Setup-2.1.58-intl.exe** | 23603237 |
| **windows/Aruhan-Desktop-Setup-2.1.58-intl.exe** | 35952155 |
| **windows/aruhan-desktop-windows-amd64-2.1.58-intl.zip** | 16533990 |
| **windows/aruhan-desktop-windows-arm64-2.1.58-intl.zip** | 13956173 |
| **windows/Aruhan-Setup-2.1.58-intl.exe** | 35963389 |
| **windows/aruhan-tui-installer-windows-amd64-intl.exe** | 82104832 |
| **windows/aruhan-tui-installer-windows-arm64-intl.exe** | 76509184 |
| **windows/aruhan-windows-amd64-2.1.58-intl.zip** | 31379401 |
| **windows/aruhan-windows-arm64-2.1.58-intl.zip** | 28832997 |
| **windows/Factory-Setup-2.1.58-intl.exe** | 36660550 |

## Notes / 说明

This build ships foreign model and media providers only.
Mainland-China providers are filtered from the catalog, settings, and every
outbound request; there is no cross-edition fallback.
The terms of service of each provider still apply where you deploy it; you
remain responsible for local compliance.

本构建只包含国外模型与媒体供应商。
中国境内供应商会从目录、设置和所有对外请求中过滤，不存在跨发行版回退。
各供应商的服务条款在你部署地区仍然适用；本地合规由使用者负责。

## Licensing / 授权

Official release builds include a 10-day evaluation period from the first run.
The first-run record is encrypted with a machine-bound key and anchored; deleting
it alone blocks startup. Continued use after the evaluation period,
commercial use, private/on-premises deployment, custom development, and
source-code or perpetual buyout require a separate written license.
Contact **37735973@qq.com**.

官方发布包包含从首次运行起算的 10 天评估期。首次运行记录使用机器绑定密钥加密
并保存锚点；只删除该记录会阻止启动。评估期结束后继续使用、商业使用、
私有化/本地部署、定制开发以及源码或永久买断，需要另行签署书面授权。
联系 **37735973@qq.com**。

See [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). Source code is not
published in this repository.
