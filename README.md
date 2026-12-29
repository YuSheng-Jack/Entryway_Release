<p align="center">
  <img src="entryway_logo.png" width="96" alt="Entryway 应用图标">
</p>
<h1 align="center">Entryway 官方下载</h1>
<p align="center"><strong>一扇门，通往你的全部影音。</strong><br>Official releases for Android, Android TV, macOS and Windows.</p>
<p align="center">
  <a href="https://www.entryway.top/#download"><strong>下载最新版 · Download</strong></a> ·
  <a href="https://github.com/YuSheng-Jack/Entryway_Release/releases">GitHub Releases</a> ·
  <a href="https://gitea.yamby.cn/yusheng/Entryway_Release/releases">Gitea Releases</a> ·
  <a href="https://wiki.entryway.top/">用户手册</a> ·
  <a href="https://www.entryway.top/#film">产品短片</a>
</p>

Entryway 是**永久免费**的个人影音客户端，可跨服务器搜片、比较同一部电影的不同版本，也能直接播放网盘、NAS 和本地的影片与音乐。应用不内置片源，请添加自己有权使用的内容。

## 选择安装包

[官网下载页](https://www.entryway.top/#download)提供主线路、备用线路和每个文件的 SHA-256 校验值。四端独立更新，GitHub 的 **Latest** 标签只标记其中一个平台的版本。

| 设备 | 系统要求 | 安装包 | GitHub 下载与更新日志 | 上手指南 |
| --- | --- | --- | --- | --- |
| Android 手机 / 平板 | Android 8.1+ | `arm64-v8a` APK | [手机版](https://github.com/YuSheng-Jack/Entryway_Release/releases?q=%22Entryway+Android+Phone%22) | [添加资源](https://wiki.entryway.top/phone/getting-started/) |
| Android TV / 盒子 / 投影仪 | Android 6.0+ | 64 位 `arm64-v8a` 或 32 位 `armeabi-v7a` APK | [TV 版](https://github.com/YuSheng-Jack/Entryway_Release/releases?q=%22Entryway+Android+TV%22) | [配置电视](https://wiki.entryway.top/tv/getting-started/) |
| Mac | macOS 15.0+ | Apple Silicon / Intel 通用 DMG | [macOS 版](https://github.com/YuSheng-Jack/Entryway_Release/releases?q=%22Entryway+macOS%22) | [首次打开](https://wiki.entryway.top/macos/getting-started/) |
| Windows 电脑 | Windows 10 / 11 | x64 EXE | [Windows 版](https://github.com/YuSheng-Jack/Entryway_Release/releases?q=%22Entryway+Windows%22) | [安装向导](https://wiki.entryway.top/windows/getting-started/) |
| iOS | 待公布 | **预计 2027 年春节前发布** | 暂无安装包 | — |

**电视按系统位数选包。** 有些电视的芯片是 64 位，系统却只支持 32 位应用。这时请选择 TV 版的 `armeabi-v7a` 包。手机和电视使用不同的 APK。

在 GitHub 或 Gitea 上，按设备查找 `android-phone-v`、`android-tv-v`、`macos-v` 或 `windows-v` 开头的标签。展开 **Assets / 附件**，下载 APK、DMG 或 EXE。自动生成的 `Source code` 压缩包无法安装。

## 安装与升级

- **Android 手机与 TV** 打开 APK 安装。正式版从 1.0.1 起可在「设置 › 关于」检查更新并覆盖安装。若仍在用 1.0 之前的 Preview 版，请先导出并确认备份可用，再卸载旧版、安装正式版并恢复。
- **macOS** 打开 DMG，将 Entryway 拖入「应用程序」。升级时手动下载新 DMG 并替换旧应用。
- **Windows** 运行 EXE 安装。以后可在「偏好设置 › 服务与系统 › 关于与诊断」开启应用内自动更新，或运行新版安装包覆盖升级。

首次安装遇到系统提示时，先核对下载来源和 SHA-256，再查阅[安装与更新指南](https://wiki.entryway.top/installation/)。校验值不一致时请停止安装并重新下载。

**用手机配置电视**

让 Android 手机和电视连上同一个局域网，在电视端选择「用手机配置」，再从手机端「设置 › 其它 › 发送配置到电视」输入配对码。[查看配对步骤](https://wiki.entryway.top/phone/send-to-tv/)

## 从选片到续播

**一次搜索，比较不同版本。** 如果家里的 Emby 存了 4K 原盘，另一台 Jellyfin 上有 1080p 版本，搜到片名后，打开详情页就能比较不同来源和画质。在客厅可以看 4K，出门前可以把 1080p 版下载到手机。

**没有媒体服务器也能建库。** 把 NAS、网盘或本地文件夹加入影视库，Entryway 会读取海报和 NFO，按季、集整理剧集。还可以用追剧日历查看更新，用观影账本回顾看过的作品。

**听歌也能用自己的曲库。** 连接音乐服务器，按歌手或专辑选歌。手机支持曲目交叉淡入淡出，电视能全屏显示逐词歌词，Windows 可以把歌词悬浮在桌面上。

**换设备时沿用已有配置。** 四端都能通过 WebDAV v4 加密同步服务器配置、播放书签和常用偏好。播放进度可以由媒体服务器或授权后的 Trakt 同步。TV 不接收私密条目，部分网盘需要在新设备上重新登录。

## 媒体来源

| 类型 | 四端都支持 | 补充说明 |
| --- | --- | --- |
| 影视 | Emby、Jellyfin、Plex、飞牛影视、极影视 | 极影视通过 Emby 兼容接口连接 |
| 音乐与有声书 | Navidrome、Subsonic / OpenSubsonic、极音乐、飞牛音乐 | Android 手机版还支持 Audiobookshelf |
| 本地与 NAS | 本地文件夹、SMB、WebDAV、AList / OpenList、CloudDrive2 | TV 可直接浏览 U 盘 |
| 网盘 | 夸克、115、UC、天翼云盘、中国移动云盘、联通云盘、光鸭云盘 | Windows 另支持百度网盘和 OneDrive |
| 直播与点播 | IPTV（M3U / TXT、XMLTV 节目单）、苹果 CMS v10、TVBox | macOS 和 Windows 可录制直播，Windows 还支持 30 分钟时移 |
| 订阅与扩展 | MoviePilot 订阅 | 手机、Mac 和 Windows 可添加 Stremio 插件和 JS 组件 |

## 四端能力对照

四端都支持选音轨、在线找字幕、AI 字幕翻译和弹幕匹配。弹幕可来自弹弹Play、哔哩哔哩、LogVar 或本地文件。使用云端翻译或识别时，需要自行配置服务，服务商可能收费。

| 功能 | Android 手机 / 平板 | Android TV | macOS | Windows |
| --- | --- | --- | --- | --- |
| 操作与浏览 | 触控手势、海报球搜索、平板双栏设置 | 遥控器、拼音与扫码搜片 | 原生快捷键、独立播放窗口 | 键盘快捷键、进度条精准跳转 |
| 播放引擎 | ExoPlayer / mpv | ExoPlayer / mpv | AetherEngine + Metal | 独立 libmpv 播放器 |
| 画质 | HDR Vivid、杜比视界 P7 合成、RIFE 补帧 | HDR Vivid、杜比视界 P5、帧率匹配 | 杜比视界 P7 双层合成、HDR 高光扩展 | HDR 与杜比视界映射、跨屏校色、智能插帧 |
| 声音 | 人声增强、耳机空间化 | 音频直通、立体声降混 | TrueHD Atmos / DTS:X 解码为空间音频 | 音频直通、Hi-Fi 音乐与 DoP |
| 未加密原盘 | DVD / 蓝光 HDMV 菜单 | DVD / 蓝光 HDMV 菜单 | ISO / IMG 标题和章节 | 本地与 SMB 支持菜单，HTTP 直链播放主正片 |
| 离线下载 | 单集、整季、弹幕 | 不支持 | 媒体服务器单个项目 | 单集、整季 |
| 语音转字幕 | 本机 Whisper 或云端 | 云端识别 | 本机 Whisper 或云端 | 本机 Whisper 或云端 |
| 投屏与多窗 | Google Cast / DLNA 发送、画中画 | DLNA 接收 | 多窗口、画中画，AirPlay 仅限原生播放且与画中画互斥 | 最多四窗分屏，无投屏收发 |
| 隐私与家庭 | 私密锁、生物识别 | 儿童观看时长限制 | PIN、Touch ID | PIN、Windows Hello |

四端均支持 HDR 和杜比视界。实际画质、音频输出和补帧效果取决于片源、播放引擎、设备和外接显示器或音响。

## 帮助与反馈

[用户手册](https://wiki.entryway.top/) · [常见问题](https://wiki.entryway.top/faq/) · [使用说明](https://wiki.entryway.top/statement/) · [隐私政策](https://wiki.entryway.top/privacy/)

加入 [Entryway Buddys Telegram 用户群](https://t.me/+HijM8zx0Rbo2MDFl) 交流使用经验或反馈问题。请附上应用版本、设备型号、系统版本和复现步骤。发送截图或诊断日志前，请遮住私人地址、账号和访问凭据。

<p align="center">
  <a href="https://t.me/+HijM8zx0Rbo2MDFl"><img src="community-telegram.png" width="156" alt="扫描二维码加入 Entryway Buddys Telegram 用户群"></a>
</p>

本仓库提供官方安装包、更新说明与发布记录。Entryway 源码不公开，客户端永久免费。
