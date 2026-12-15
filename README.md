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
| SideStore Community Store | SideStore 社区维护的综合源，23 个应用，以模拟器和工具为主 | `https://community-apps.sidestore.io/sidecommunity.json` |
| AltStore 官方源 | AltStore 官方源，Delta 等官方应用 | `https://apps.altstore.io/` |
| SideStore 官方源 | SideStore 官方源 | `https://apps.sidestore.io/` |
| Laincat 工具箱 | 中文维护者自用源，83 个应用，自动跟随上游 GitHub Release 更新 | `https://github.com/laincat/AltStore/releases/download/latest/apps.json` |
| Laincat 工具箱（CNB 镜像） | 同上，国内镜像，GitHub 连不上时用这个 | `https://cnb.cool/laincat/AltStore/-/git/raw/main/apps.json` |

## 单应用 / 专题源

| 名称 | 说明 | 源链接 |
| --- | --- | --- |
| Provenance | 多平台复古游戏模拟器官方源 | `https://provenance-emu.com/apps.json` |
| DolphiniOS | GameCube / Wii 模拟器官方源 | `https://altstore.oatmealdome.me/` |
| iSH | iOS 上的 Linux shell 官方源 | `https://ish.app/altstore.json` |
| UTM | iOS 虚拟机（跑 Windows/Linux/Android）官方源 | `https://alt.getutm.app` |
| PojavLauncher | iOS 上跑 Minecraft Java 版 | `https://alt.crystall1ne.dev` |
| Feather | 设备端 IPA 签名安装工具官方源 | `https://github.com/khcrysalis/Feather/raw/main/app-repo.json` |
| RetroArch | Libretro 官方多平台模拟器前端 | `https://buildbot.libretro.com/stable/altstore.json` |
| ARMSX2 | PS2 模拟器（PCSX2 分支）官方源 | `https://ios.armsx2.net/apps.json` |
| Burrito's AltStore Repo | 模拟器与工具合集（UTM、Provenance、iNDS 等） | `https://burritosoftware.github.io/altstore/channels/burritosource.json` |
| PokeMMO | 宝可梦 MMO 官方源 | `https://pokemmo.eu/altstore/` |
| Stremio（非官方源，100★） | 免费流媒体应用 Stremio 的 AltStore 格式源，IPA 指向官方 dl.strem.io CDN；官方源是加密清单格式多数签名工具解析不了，这个是标准 JSON 版 | `https://raw.githubusercontent.com/gorlev/stremio-altstore/main/stremio-ios.json` |
| Recon Bolt Revived | 开源 Valorant iOS 伴侣应用（战绩、MMR/RR、每日商店与夜市提醒、准星、12 个桌面组件） | `https://raw.githubusercontent.com/TMaume/Recon-Bolt-Revived/main/source.json` |

## 上游仓库

- AltGallery（584★）：https://github.com/bebound/AltGallery （浏览站：https://altgallery.fromkk.com）
- Kevin's GitHub Sideload Source：https://github.com/KB01111/Sideload-Sources （浏览站：https://kb01111.github.io/Sideload-Sources/）
- Laincat 工具箱：https://github.com/laincat/AltStore

## 源目录（找更多源时看）

- awesome-altstore（198★）：https://github.com/victordedomenico/awesome-altstore — AltStore 源的精选清单
- CaseyCZ iOS Hub（21★）：https://caseycz.github.io/iOS-Hub/ — 在线目录，源状态每 6 小时检查一次

## 说明

- 本仓库只做链接收藏，不托管、不打包任何 IPA。
- 侧载应用的签名与续签请用自己的 Apple ID / 证书；免费 Apple ID 有 7 天有效期和数量限制。
- 源链接失效或有新源想加，开 issue 或直接改 README。
