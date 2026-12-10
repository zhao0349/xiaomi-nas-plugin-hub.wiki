# Xiaomi NAS Plugin Hub Wiki

欢迎来到 **Xiaomi NAS Plugin Hub** 用户文档与帮助中心。本项目面向已获取 `root` 权限的小米 NAS（当前主要围绕 ARM64 架构的 RP05 开发与验证，Hub 当前稳定基线 `v1.3.4`），提供开源社区插件中心与运行底座，并与小米原厂应用市场及官方应用和平共存。

> 说明：本项目为社区非官方工具，与小米无官方隶属关系。默认仅启用仓内第一方签名插件源；如需安装第三方插件或添加自定义软件源，可在市场右上角「自定义安装」中通过 `root` SSH 开启开发者模式。

## 快速入口

- **先看界面再决定**：[在线交互演示](https://zhao0349.github.io/xiaomi-nas-plugin-hub/) · [离线交互体验包（ZIP）](https://zhao0349.github.io/xiaomi-nas-plugin-hub/xiaomi-nas-plugin-hub-demo-offline.zip)
- **新手部署**：[RP05 首次安装指南](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/INSTALL.md) · [GitHub Releases](https://github.com/zhao0349/xiaomi-nas-plugin-hub/releases/latest) · [CNB 国内镜像](https://cnb.cool/zhao0349/xiaomi-nas-plugin-hub)
- **常见问题**：[常见问题（FAQ）](FAQ)（覆盖安装验签、登录入口、更新与卸载、开发者模式、10 款内置插件与诊断排障）
- **日常维护与扩展**：[部署、升级与回退手册](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/DEPLOYMENT.md) · [订阅插件软件源](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/PLUGIN_SOURCES.md) · [独立插件开发与发布](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/EXTENSION_DEVELOPMENT.md)
- **兼容性与边界**：[RP05 实机覆盖与已知边界](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/VALIDATION.md#rp05-实机覆盖与边界) · [提交 Issue 反馈](https://github.com/zhao0349/xiaomi-nas-plugin-hub/issues)

## 内置第一方插件

目录内置 10 款常用插件，程序目录、配置状态与 `/nas/pool0` 用户数据彼此分离，按需安装与独立更新：

| 插件 | 主要功能 | 专项说明 |
| :--- | :--- | :--- |
| 设备管家（`devicemanager`） | 实时遥测、硬盘 SMART 休眠保护、UPS 供电与自动关机策略、Windows 同窗监测 | [设计契约与断电说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/adapters/devicemanager/DESIGN.md) |
| Docker 控制台（`dockerctl`） | 容器、镜像、Compose 编排、卷与网络管理，按需分级宿主授权 | [专项安全规范](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/adapters/dockerctl/SECURITY.md) |
| qBittorrent（`qbittorrent`） | 受管下载容器部署与 BT 磁力链 / 种子链接下载管理 | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/QBITTORRENT_API_CONTRACT.md) |
| Motrix（`motrix`） | HTTP(S) 直链与 BT 磁力链受管下载管理 | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/MOTRIX_API_CONTRACT.md) |
| 115 网盘同步（`115sync`） | 115 网盘与 NAS 目录单向同步（开放平台账号实机验收暂缓） | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/115SYNC_API_CONTRACT.md) |
| 阿里云盘同步（`aliyundrivesync`） | 阿里云盘与 NAS 目录单向同步（开放平台账号实机验收暂缓） | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/ALIYUNDRIVESYNC_API_CONTRACT.md) |
| WebDAV 文件桥（`webdav`） | HTTPS 局域网共享、DDNS / frp 远程访问、WebDAV / OpenList / 网盘传输 | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/WEBDAV_API_CONTRACT.md) |
| 摄像头录像（`nvr`） | RTSP 摄像头接入、持续/变动/定时录像、时间轴回放与多端下载 | [使用与接口说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/NVR_API_CONTRACT.md) |
| 小爱点歌台（`songloft`） | 小爱音箱连续播放 NAS 歌单，支持局域网 DLNA 与小米云点歌 | [使用说明](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/adapters/songloft/README.md) |
| PC 增量备份（`pcbackup`） | 搭配独立 Windows 绿色便携伴侣，纯出站单向增量备份本机目录到 NAS | [Windows 伴侣指南](https://github.com/zhao0349/xiaomi-nas-plugin-hub/blob/main/docs/PCBACKUP_COMPANION.md) |
