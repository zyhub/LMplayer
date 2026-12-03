<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="LMPlayer Logo" />
</p>

<h1 align="center">LMPlayer</h1>

<p align="center">
  <strong>纯净的本地高保真音频与标准 Subsonic / OpenSubsonic 个人媒体库播放器（Android 手机 / 平板）</strong>
</p>

<p align="center">
  <a href="https://github.com/zyhub/LMplayer/releases/latest">
    <img src="https://img.shields.io/badge/Release-v2.0.0-E53935?style=flat-square" alt="Release v2.0.0" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android%206.0%2B-3DDC84?style=flat-square" alt="Android 6.0+" />
  <img src="https://img.shields.io/badge/Protocol-Subsonic%20%2F%20OpenSubsonic-1976D2?style=flat-square" alt="Subsonic / OpenSubsonic" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Proprietary-546E7A?style=flat-square" alt="Proprietary License" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/zyhub/LMplayer/releases/latest">下载正式版 APK</a> ·
  <a href="#从-v1x-老版本升级须知">老版本升级说明</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="PRIVACY.md">隐私政策</a> ·
  <a href="THIRD_PARTY_NOTICES.md">第三方开源声明</a> ·
  <a href="https://github.com/zyhub/LMPlayer-tvcar">TV / 车机版</a>
</p>

---

## 产品定位与简介

**LMPlayer v2.0** 是一款专注于高保真音频体验的 **纯本地音频播放** 与 **标准 Subsonic 1.16.1 / OpenSubsonic 个人私有音乐库客户端**（Android 手机 / 平板端）。

- **多平台个人服务端通用兼容**：全面遵循标准 Subsonic 1.16.1 / OpenSubsonic 开放协议与声明式扩展能力探测，可自由连接您自行部署的 **飞牛音乐（音桥）**、**柠檬音乐服务端**、**Navidrome**、**Gonic**、**Airsonic** 等个人媒体库。
- **纯净合规架构**：客户端不内置、不存储、不分发任何版权音乐、歌词或封面内容，不包含任何商业平台接口抓取、请求头伪装或第三方脚本引擎，亦不申请「所有文件访问」高危权限。

---

## 核心特性（v2.0.0 正式版）

- **标准 Subsonic / OpenSubsonic 协议深度适配**：支持 Token（MD5+Salt）、API Key（Bearer Header）与 Password 鉴权模式，自动探测服务端 OpenSubsonic 扩展能力（同步歌词、播客单集、心情/流派、每日推荐、播放排行等）并按能力优雅启用或降级。
- **高保真本地与自建曲库播放**：基于 AndroidX Media3（ExoPlayer）音频内核，支持 FLAC、WAV、ALAC、APE、MP3、AAC、OGG 等格式；支持本机媒体库与 SAF 系统目录按需扫描、离线下载缓存（仅写入应用专属或用户显式授权目录）与多段 DSP 均衡器音效。
- **现代液态玻璃视觉体系**：融合背景采样、细腻折射与流畅阻尼动效，支持深浅外观自动跟随、横竖屏自适应布局、逐字/同步歌词展示、桌面小组件与系统灵动岛 / 通知栏实时歌词。
- **现代播客与网络电台体验**：统一现代卡片与全屏播放界面，支持订阅自建服务端播客、RSS 播客源管理及标准 HLS / 音频流网络电台收听与收藏。
- **隐私安全优先**：服务器凭据采用 Android Keystore（AES-256-GCM）加密存储；应用内置首次启动/升级合规确认门禁，未获用户同意前零联网、零扫描；可选开源歌词库（LRCLIB）可在设置内一键开关。

---

## 下载与安装

前往本仓库 [**Releases 页面**](https://github.com/zyhub/LMplayer/releases/latest) 下载最新正式版安装包：

- **安装包名称**：`LMPlayer-v2.0.0-release.apk`
- **应用包名**：`com.lm.player`
- **系统要求**：Android 6.0（API 23）及以上
- **支持架构**：`arm64-v8a`、`armeabi-v7a`、`x86_64`
- **签名延续**：沿用官方固定发布签名，支持直接覆盖安装升级；应用内「设置 → 关于 → 检查更新」将自动检测本仓库最新 Release。

> 如需电视、机顶盒或车载横屏版本，请前往 [**LMPlayer TV车机版（zyhub/LMPlayer-tvcar）**](https://github.com/zyhub/LMPlayer-tvcar)。

---

## 从 v1.x 老版本升级须知

`v2.0.0` 完成了底层合规架构重构，支持直接覆盖安装旧版 `v1.x`（沿用同包名与同发布签名）。首次启动 `v2.0.0` 时将自动完成以下安全过渡：

1. **自动清理旧版登录状态与历史在线缓存**：为确保完全脱离旧版接口与过期在线缓存，应用会自动清空旧版服务器登录配置及纯在线缓存歌曲/歌单，并重置内存鉴权状态。
2. **强制弹出合规与隐私条款确认**：升级后首次启动会弹出新版《隐私政策》与《用户协议与免责声明》，需您查阅并点击「同意并继续」后方可恢复联网与使用。
3. **本机个人数据完好保留**：您本机扫描的音乐文件、已下载至本地的音频文件、本地自建歌单、DSP 均衡器配置、外观主题与缩放偏好均会完整保留。
4. **重新连接个人服务端**：同意条款后，进入「设置 → 服务器管理」，使用标准 Subsonic / OpenSubsonic 地址及凭据重新添加您的个人媒体服务器即可恢复在线同步。

---

## 服务端兼容性

| 个人媒体服务端 | 协议支持 | 鉴权方式 |
| :--- | :--- | :--- |
| **飞牛音乐（音桥）** | Subsonic / OpenSubsonic | Token / API Key |
| **柠檬音乐服务端** | Subsonic / OpenSubsonic + 扩展探测 | Token / API Key |
| **Navidrome** | Subsonic 1.16.1 / OpenSubsonic | Token / Password |
| **Gonic / Airsonic / Lightweight Subsonic** | Subsonic 1.16.1 | Token / Password |

---

## 隐私、合规与开源致谢

- **隐私与权限说明**：本应用不运营中心化用户服务器，不收集任何个人隐私或统计追踪数据，详情请参阅 [**PRIVACY.md**](PRIVACY.md)。
- **第三方开源组件致谢**：本应用在构建与运行过程中使用了 AndroidLiquidGlass（Apache-2.0）、AndroidX & Jetpack Compose、Media3、Room、OkHttp、Retrofit、Gson、Coil、Conscrypt、Android Core Library Desugaring 等优秀开源组件。完整依赖清单、版权归属、修改声明及许可证说明请参阅 [**THIRD_PARTY_NOTICES.md**](THIRD_PARTY_NOTICES.md)。

---

## 免责声明与许可说明

1. **技术中立与版权声明**：LMPlayer 仅作为纯本地音频播放与标准 Subsonic / OpenSubsonic 个人媒体库客户端软件，不提供、不存储、不代理亦不分发任何版权媒体内容。请确保您播放的本地音频及接入的自建服务端资源均具备合法来源并遵守当地法律法规。
2. **分发许可**：自 `v2.0.0` 正式版起，LMPlayer 采用专有闭源许可（`All Rights Reserved`）以官方二进制安装包形式免费向个人用户发布，本仓库作为官方正式发布页与更新渠道使用（不含闭源业务源代码）。详见 [**LICENSE**](LICENSE)。
