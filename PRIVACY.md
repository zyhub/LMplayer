# LMPlayer 隐私政策与权限说明

**生效与更新日期**：2026 年 12 月 17 日
**适用应用**：LMPlayer Android 手机 / 平板版（`com.lm.player`）

---

## 一、产品定位与零数据收集原则

LMPlayer 是一款本地高保真音频播放与标准 Subsonic / OpenSubsonic 协议客户端工具。开发者不运营任何中心化用户账号服务器，**不收集、不统计、不向开发者或任何第三方广告/分析平台上传您的个人信息、设备标识或听歌行为数据**。

## 二、本地存储与网络通信说明

1. **服务器连接配置**：您主动添加的私有服务器地址、用户名、API Key 或连接密码仅加密保存于本机应用私有数据库中（通过 Android Keystore AES-256-GCM 加密；若设备 Keystore 不可用，则仅暂存于内存会话而不以明文落盘）。
2. **本机音频扫描**：仅在您同意本政策并主动授予媒体音频读取权限或通过系统文件选择器（SAF）授权目录后，在设备本地读取音频标签元数据用于构建本地资料库，文件列表绝不会上传至外部服务器。
3. **媒体流、播客与电台请求**：曲库、封面、歌词、歌单、播客及网络电台请求仅发送至您自行配置的 Subsonic / OpenSubsonic 服务器或您手动添加的 RSS / 直播流地址。
4. **开源歌词库（LRCLIB，可选）**：如您在设置中开启了「开源歌词库兜底（LRCLIB）」，仅在本地及自建服务端均无歌词时向 `lrclib.net` 查询曲名与歌手名对应的同步歌词；您可随时在设置中一键关闭。
5. **应用更新检查**：应用内「检查更新」仅请求 `https://api.github.com/repos/zyhub/LMplayer/releases/latest` 获取最新版本信息与官方签名 APK 下载地址，强制 HTTPS 传输并在安装前核验包名与数字签名一致性。
6. **本地崩溃诊断日志**：发生未捕获异常时，仅在设备本地保存机型、系统版本与异常堆栈供您自行排查，不会在后台自动上传。

## 三、最小化权限清单

- `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`（仅 Android 12 及以下）：扫描与播放本机已有音频文件。本应用**不申请** `MANAGE_EXTERNAL_STORAGE`（所有文件访问）高危权限。
- `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` / `CHANGE_WIFI_MULTICAST_STATE`：连接用户自建的 Subsonic / OpenSubsonic 服务器及局域网 DLNA / AirPlay 音频投屏。
- `POST_NOTIFICATIONS` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK`：用于在锁屏与通知栏提供媒体播放控制。
- `CAMERA`（可选，按需申请）：仅在您主动使用内置「扫一扫」识别大屏登录二维码或点歌二维码时调用相机进行本机离线解码，不会录制、保存或上传任何画面与图像。
- `SYSTEM_ALERT_WINDOW`（可选）：仅在您主动启用后台悬浮胶囊歌词时申请。
- `REQUEST_INSTALL_PACKAGES`（可选）：仅在您主动确认下载并安装官方更新包时由系统调起安装器。

## 四、数据控制权

您可随时在应用内删除已配置的服务器、清空缓存与诊断日志，或通过系统设置撤回权限并卸载应用以彻底清除全部本机数据。
