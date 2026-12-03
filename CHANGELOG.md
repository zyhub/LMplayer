# 更新日志（Changelog）— LMPlayer

## v2.0.0（2026-12-03）

### 架构与合规里程碑
- **全面重构为纯净 Subsonic / OpenSubsonic 客户端**：移除全部旧版非标准商业平台接口、请求头伪装逻辑与动态脚本执行引擎，统一遵循标准 Subsonic 1.16.1 / OpenSubsonic 开放协议及扩展能力探测，通用兼容飞牛音乐（音桥）、柠檬音乐、Navidrome、Gonic、Airsonic 等个人媒体服务器。
- **权限最小化**：彻底移除 `MANAGE_EXTERNAL_STORAGE`（所有文件访问）权限，本地音频仅通过标准媒体音频读取权限及系统 SAF 目录授权访问。
- **旧版覆盖升级安全过渡**：从 `v1.x` 覆盖升级至 `v2.0.0` 时，自动清理旧版服务器登录配置与历史纯在线缓存（完好保留本机扫描音乐、已下载音频、本地歌单、均衡器与主题设置），并强制弹出《隐私政策》与《用户协议与免责声明》确认门禁。

### 界面与体验更新
- **播客与网络电台统一现代界面**：移除复古拟物化电台皮肤，统一采用高清晰度现代卡片与全屏播放交互体验。
- **官方更新链路与声明完善**：保持官方 GitHub Releases（`zyhub/LMplayer`）HTTPS 签名校验更新通道；完善应用内及仓库第三方开源组件声明（`THIRD_PARTY_NOTICES.md`）。
- **分发许可变更**：自 `v2.0.0` 正式版起转为专有闭源许可（`All Rights Reserved`）二进制免费发布。

### 正式版安装包校验信息
- 文件名：`LMPlayer-v2.0.0-release.apk`
- 应用包名：`com.lm.player`（`versionCode = 72`，`versionName = 2.0.0`）
- 文件大小：`13.07 MB`（`13,707,940` 字节）
- SHA-256：`4BEE1003258A7EE6A033832F13B7B90DA8DDC7ABE6457EFDC6AFF9E47F7E12E9`
