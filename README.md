# RouteLite CR660x 固件

小米 CR660x 平台 **2026.11.28-r10** 固件与中文刷入说明，内置面板 **v2026.11.27.1**。

## 下载

到 [固件发布页](https://github.com/kunc0803/routelite-cr660x-firmware/releases/tag/2026.11.28-r10) 下载所需镜像和 `SHA256SUMS`，刷入前先阅读 [刷入说明](AGENT-INSTALL.txt)。

- `sysupgrade.bin`：已运行兼容 OpenWrt / Kwrt / RouteLite 的设备升级使用。

适用 CR6606 / CR6608 / CR6609。TR608 / TR609 需先确认底层为兼容 CR6608 / CR6609 板型与分区；不能仅凭 CPU 相同判断兼容。

本仓库只提供固件、校验值和刷入说明，不提供原厂解锁工具、一键脚本、引导镜像或个人恢复备份。仅供已运行兼容 OpenWrt / Kwrt / RouteLite 的设备升级；原厂系统不适用。

## 出厂设置

管理地址 http://10.10.10.1 ，面板 http://10.10.10.1:9527 ，管理账号密码 root / root ，主 Wi-Fi route / 12345678 。首次使用请设置自己的密码与订阅。

## 配置与核查

固件为出厂镜像，不包含分享者的订阅、节点认证、Wi-Fi 设置、SSH 密钥和 Tailscale 身份。核查范围见 [SHARE-CHECK.txt](SHARE-CHECK.txt)。整机固件版本与面板在线版本分开记录。

本仓库不代表小米官方发布。第三方组件保留各自许可证；本仓库不对第三方组件另行授予许可证，也不提供私有源码仓库访问权。

## 安装 Agent 必须告知用户

刷入完成后，Agent 必须明确说明如何连接路由器、系统后台和 RouteLite 面板的实际访问地址、默认管理账号密码以及当前实际登录方式，不能只回复“刷机完成”。如恢复或更改了 IP、Wi-Fi 或密码，应以最终配置为准；对后台访问和 Wi-Fi 的验证结果也要如实说明。详细要求见 [刷入说明](AGENT-INSTALL.txt)。

## 给安装 Agent 的要求

请先阅读本 README、AGENT-INSTALL.txt 和 SHA256SUMS，核对设备型号、当前 OpenWrt 系统与镜像兼容性，备份本机配置后刷入。提前记录用户希望保留的管理 IP，刷完仅恢复本机兼容配置。

完成后必须告诉用户：如何连接路由器、后台和面板的实际链接、默认账号密码、最终实际登录方式，以及哪些功能已验证。默认系统后台为 http://10.10.10.1 ，RouteLite 面板为 http://10.10.10.1:9527 ，管理账号密码 root / root；主 Wi-Fi route / 12345678。如用户更改了这些设置，以实际配置为准。

## 下载文件

- 固件文件（sysupgrade.bin）：用于兼容 OpenWrt 设备升级。
- SHA256SUMS：固件 SHA256 校验值。
- README.txt：本说明的随包版本。
- AGENT-INSTALL.txt：刷入流程及完成后的强制交接要求。
- SHARE-CHECK.txt：个人配置泄露核查范围。
