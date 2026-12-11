# iOS 侧载软件源收藏

AltStore / SideStore / LiveContainer / Feather 可用的软件源（source）收藏，只收开源与免费应用的源。所有链接已于 2026-12-11 逐个验证可访问、返回有效 JSON。

## 怎么添加

- **SideStore**：设置 → 软件源（Sources）→ 添加源 → 粘贴下面的源链接
- **AltStore**：Browse → Sources → `+` → 粘贴源链接
- **LiveContainer / Feather**：在各自的软件源管理里添加同样链接

## 综合源（应用多，优先加这两个）

| 名称 | 说明 | 源链接 |
| --- | --- | --- |
| AltGallery | 精选 GitHub 开源 iOS 应用，127 个应用，有中文说明，更新活跃 | `https://raw.githubusercontent.com/bebound/AltGallery/master/all-apps.json` |
| AltGallery（代理版） | 同上，下载走 gh-proxy 镜像，国内连不上 GitHub 时用这个 | `https://raw.githubusercontent.com/bebound/AltGallery/master/all-apps-proxy.json` |
| Kevin's GitHub Sideload Source | 51 个可侧载应用，IPA 直链上游 GitHub Release，不打包不篡改，每 6 小时自动更新 | `https://kb01111.github.io/Sideload-Sources/source.json` |

## 单应用 / 专题源

| 名称 | 说明 | 源链接 |
| --- | --- | --- |
| Provenance | 多平台复古游戏模拟器官方源 | `https://provenance-emu.com/apps.json` |
| DolphiniOS | GameCube / Wii 模拟器官方源 | `https://altstore.oatmealdome.me/` |
| iSH | iOS 上的 Linux shell 官方源 | `https://ish.app/altstore.json` |

## 上游仓库

- AltGallery：https://github.com/bebound/AltGallery （浏览站：https://altgallery.fromkk.com）
- Kevin's GitHub Sideload Source：https://github.com/KB01111/Sideload-Sources （浏览站：https://kb01111.github.io/Sideload-Sources/）

## 说明

- 本仓库只做链接收藏，不托管、不打包任何 IPA。
- 侧载应用的签名与续签请用自己的 Apple ID / 证书；免费 Apple ID 有 7 天有效期和数量限制。
- 源链接失效或有新源想加，开 issue 或直接改 README。
