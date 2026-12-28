# Mini Next · 下载与更新

这是 Mini Next 的**公开分发仓库**：只放安装包、更新清单 `latest.json` 与下载页，不包含应用源码。

- 下载页（GitHub Pages）：<https://usdesign68.github.io/mininext-releases/>
- 全部版本（Releases）：<https://github.com/USdesign68/mininext-releases/releases>
- 更新清单（客户端自动更新读取）：<https://github.com/USdesign68/mininext-releases/releases/latest/download/latest.json>

## 平台

| 平台 | 状态 | 资产文件名 |
| --- | --- | --- |
| Windows 10 / 11 · x64 | 可用 | `Mini-Next_<版本>_x64-setup.exe` |
| macOS | 即将推出 | `.dmg`（发布后补） |
| Android | 即将推出 | `.apk`（发布后补） |
| iOS | 即将推出 | App Store 分发，不支持应用内自更新 |

## 每个 Release 包含什么

- 各平台安装包（当前只有 Windows 的 NSIS 安装包）；
- `latest.json`：Tauri updater 的更新清单，含版本号、安装包地址与签名；
- 安装包同名的 `.sig`：更新签名（minisign），客户端下载后先验签再安装。

> 安装包暂未做 Windows 代码签名（NotSigned），首次安装可能看到 SmartScreen 提示，点「更多信息 → 仍要运行」即可。

## 下载页

`docs/index.html` 是下载页源码，由 GitHub Pages（`main` 分支 `/docs` 目录）托管；页面直接读取本仓库的 GitHub Releases API 展示最新版本与全部历史版本。

## 许可证

Mini Next 以 **GPL-3.0-only** 发布，见 [LICENSE](LICENSE)；随安装包分发的第三方组件（mihomo、geoip.metadb、geosite.dat、wintun 等）许可见安装目录下的 `THIRD-PARTY-NOTICES.md`。