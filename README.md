<p align="center">
  <img src="assets/logo.png" width="88" height="88" alt="LMPlayer" />
</p>

<h1 align="center">LMPlayer</h1>

<p align="center">Android 手机 / 平板的本地及个人媒体库音乐播放器</p>

<p align="center">
  <a href="https://github.com/zyhub/LMplayer/releases/latest">下载安装包</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="PRIVACY.md">隐私政策</a> ·
  <a href="THIRD_PARTY_NOTICES.md">第三方组件</a> ·
  <a href="https://github.com/zyhub/LMPlayer-tvcar">TV / 车机版</a> ·
  <a href="LICENSE">许可说明</a>
</p>

## 简介

LMPlayer 是一款用于 Android 手机与平板的本地音乐和个人媒体库客户端。

支持直接扫描播放手机里的无损音频，现已原生支持 **飞牛音乐（直连 / FN Connect，无需音桥）**，同时也支持通过标准 **Subsonic 1.16.1 / OpenSubsonic** 协议连接自己部署的个人音乐服务器（柠檬音乐服务端、Navidrome、Gonic、Airsonic 等）。客户端本身不内置任何曲库。

## 界面截图

| 发现 | 资料库 | 多平台服务端 |
| :---: | :---: | :---: |
| <img src="assets/screenshots/01_discover.jpg" width="260" alt="发现" /> | <img src="assets/screenshots/02_library.jpg" width="260" alt="资料库" /> | <img src="assets/screenshots/03_servers.jpg" width="260" alt="添加服务器" /> |

| 播放页 · 黑胶 | 播放页 · 全屏歌词 |
| :---: | :---: |
| <img src="assets/screenshots/04_player_vinyl.jpg" width="260" alt="播放页 黑胶" /> | <img src="assets/screenshots/05_player_lyrics.jpg" width="260" alt="播放页 全屏歌词" /> |

| 横屏 · 黑胶唱机与叠碟 | 横屏 · 3D 专辑流 |
| :---: | :---: |
| <img src="assets/screenshots/06_landscape_turntable.jpg" width="440" alt="横屏 黑胶唱机与叠碟" /> | <img src="assets/screenshots/07_landscape_coverflow.jpg" width="440" alt="横屏 3D 专辑流" /> |

## 功能

- **液态玻璃界面**：底栏、悬浮播控条与弹出菜单统一半透明玻璃风格，支持跟随系统深浅色与按机型调节效果档位。
- **横竖屏播放页**：竖屏提供黑胶唱片与全屏歌词切换，横屏支持拟真唱臂黑胶叠碟和 3D 专辑流视图，支持逐字歌词与曲目 MV 播放。
- **飞牛音乐原生直连**：无需安装音桥插件，支持局域网 / 域名直连及 **FN Connect（FN ID）** 远程访问飞牛 NAS 音乐库，支持局域网自动发现、原音质播放、离线缓存、歌词以及歌单与收藏双向同步。
- **多平台自建服务端**：兼容标准 Subsonic / OpenSubsonic 服务端，支持 Token、API Key、Password 鉴权与局域网手动扫描，自动探测服务端扩展（每日推荐、最新/最常播放专辑、歌单与收藏双向同步等）。
- **本地音乐与音效**：支持 FLAC / WAV / ALAC / APE / MP3 等格式、本机音频及 SAF 目录按需扫描、离线下载缓存和多段 DSP 均衡器。
- **播客与网络电台**：支持 RSS 播客订阅管理、收听进度记忆以及 HLS 网络电台直播与收藏。
- **跨端扫码联动与大屏遥控**：内置离线扫一扫，支持为 TV / 车机端扫码登录或 6 位配对码一键授权；支持手机端液态玻璃原生大屏遥控器，同账号同局域网下可通过顶部扫一扫入口免授权一键直控大屏播放与点歌。
- **小组件与系统联动**：支持桌面播控 / 歌单 / 榜单小组件、后台悬浮胶囊（灵动岛）实时歌词、局域网投屏以及应用内检查更新。

## 下载与升级

在 [Releases](https://github.com/zyhub/LMplayer/releases/latest) 下载最新的 `LMPlayer-v2.1.6-release.apk` 直接安装即可。

- 系统要求：Android 6.0 及以上（`arm64-v8a` / `armeabi-v7a` / `x86_64`）
- 应用包名：`com.lm.player`（固定签名，新版本可直接覆盖安装）
- **从 `v1.x` 覆盖升级**：因 `v2.0` 起调整了服务端连接和缓存结构，升级后首次启动会清空旧版服务器登录记录并重新弹出用户协议与隐私政策确认框；本机扫描音乐、已下载歌曲、本地歌单、均衡器和主题设置都会保留，确认后到「设置 → 服务器管理」重新添加服务器即可。

## 说明与许可

- 本软件仅用于播放本机音频及连接使用者自行部署的个人媒体库，不提供、不存储也不分发任何版权内容。
- 本软件为独立第三方客户端，与飞牛（fnOS / 飞牛音乐 / FN Connect）及各开源音乐服务端项目均无官方隶属或授权关系，相关名称仅用于说明连接兼容性。
- 隐私与权限说明见 [PRIVACY.md](PRIVACY.md)；第三方开源组件及许可证清单（含 `Kyant0/AndroidLiquidGlass` 等致谢）见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 自 `v2.0.0` 起采用专有闭源许可（个人可免费下载使用），本仓库仅作安装包发布与更新渠道，详见 [LICENSE](LICENSE)。
