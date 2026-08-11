# OpenWrt 使用指南

[Wiki 首页](Home) · [Linux 与 Docker](Linux-与-Docker) · [配置说明](配置说明) · [故障排查](故障排查) · [隐私说明](https://github.com/Aethersailor/Rule-Bot-Client/blob/master/PRIVACY.md)

OpenWrt 软件包包含 Rule-Bot Client 核心程序、procd 服务、UCI 配置和 LuCI 管理页面。本页适用于只有 OpenWrt 设备适合长期运行客户端的用户。

> **部署选择：** 同一套网络通常只需部署一个 Rule-Bot Client。一个 OpenWrt 客户端可以同时连接本机或其他设备上的多个 Mihomo、OpenClash 或 Nikki Controller，不需要在每台路由器和 Linux 主机上重复安装。只有网络相互隔离、单一部署位置无法访问全部 Controller 时，才需要多个客户端。

> **固件升级提醒：** 本项目的 OpenWrt 包只通过 GitHub Releases 发布，不属于 OpenWrt 官方软件源。普通固件升级、Attended Sysupgrade（值守式升级）或 `owut` 都不能保证保留或自动重装它。条件允许时，优先把客户端部署到常驻 Linux、NAS 或其他 Docker 设备；只有 OpenWrt 是唯一合适的常驻设备时，再采用本页方案。

## 支持范围

| OpenWrt 系列 | 包格式 | 支持的包架构 |
| --- | --- | --- |
| 24.10 | IPK（`opkg`） | `x86_64`、`aarch64_generic`、`mips_24kc`、`mipsel_24kc` |
| 25.12 | APK（`apk`） | `x86_64`、`aarch64_generic`、`mips_24kc`、`mipsel_24kc` |

统一安装脚本会读取设备实际使用的包管理器、OpenWrt 系列和包架构。无法找到唯一匹配项时，脚本会停止，不会尝试安装通用 Linux 压缩包。

## 安装前

需要满足以下条件：

- 路由器能够通过 HTTPS 访问 GitHub Releases。
- 路由器正在运行 OpenClash、Nikki，或能够访问另一台设备上的 Mihomo 外部控制器。
- Mihomo 日志级别为 `info` 或更详细。
- 已确认有权收集经过这台路由器的域名数据。

> **隐私提醒：** 软件包安装后会启用服务并尝试启动。默认工作模式是「仅本地收集」，默认启用 OpenClash 自动发现；如果 OpenClash 正在运行且配置有效，客户端可能立即开始把新域名写入路由器。Rule-Bot 默认关闭，不会自动外发。

## 安装正式版本

1. 下载最新正式 Release 中的统一安装脚本：

   ```sh
   wget -O /tmp/install-rule-bot-client-openwrt.sh \
     https://github.com/Aethersailor/Rule-Bot-Client/releases/latest/download/install-rule-bot-client-openwrt.sh
   ```

2. 查看脚本内容：

   ```sh
   cat /tmp/install-rule-bot-client-openwrt.sh
   ```

3. 执行安装：

   ```sh
   sh /tmp/install-rule-bot-client-openwrt.sh
   ```

脚本会下载同一 Release 中的 `openwrt-manifest.tsv`，匹配当前设备，校验软件包大小和 SHA-256，最后交给 `opkg` 或 `apk` 安装。

如需离线安装，可从 [Releases](https://github.com/Aethersailor/Rule-Bot-Client/releases/latest) 下载匹配的单包，并对照 `openwrt-manifest.tsv` 或 `openwrt-checksums.txt` 校验。OpenWrt 25.12 的 APK 尚未使用软件源密钥签名，手工安装本地包时需要显式允许未签名包：

```sh
# OpenWrt 24.10（示例为 x86_64）
opkg install ./luci-app-rule-bot-client_0.2.0-r1_x86_64.ipk

# OpenWrt 25.12（示例为 x86_64）
apk add --allow-untrusted ./luci-app-rule-bot-client-0.2.0-r1_x86_64.apk
```

不要跨 OpenWrt 系列或包架构安装。统一安装脚本已经包含这项检查，普通用户优先使用脚本即可。真正离线安装时，设备还需已有软件包声明的依赖；缺少 `ca-bundle`、`rpcd`、`ucode`、`ucode-mod-fs` 或 `luci-base` 时，还要一并准备当前 OpenWrt 版本的依赖包。

## 首次配置

安装完成后，打开 LuCI 的「服务 → Rule-Bot Client」。

### 1. 连接 Mihomo

进入「监听目标」：

- 使用 OpenClash 时，默认已经启用自动发现。选择「测试连接」确认状态。
- 使用 Nikki 时，启用 Nikki 自动适配器，保存后再选择「测试连接」。
- Mihomo 位于其他设备或使用其他管理方式时，选择「添加目标」，填写显示名称、Controller URL 和 Controller 密钥。
- 多个目标可以同时启用。每个目标独立连接和重连，结果写入同一个本地清单并全局去重。

手工 Controller URL 只填写源地址，例如 `http://192.168.1.2:9090`，不要附加 `/logs`、查询参数或用户名密码。没有设置 Mihomo `secret` 时，Controller 密钥可以留空。

如果 Controller 跨越不可信网络，使用 HTTPS 或受保护的专用网络。不要把未鉴权的 Mihomo Controller 直接暴露到公网。

### 2. 选择收集方式

进入「收集与 Rule-Bot」：

- 首次使用建议选择「仅本地收集」。确认连接和本地结果正常后，再考虑启用 Rule-Bot。
- 域名模式建议保持「可注册域名」。例如 `service.example.co.uk` 会保存为 `example.co.uk`。
- 持久存储默认使用 `/etc/rule-bot-client/data/`，路由器重启后仍然保留。
- 临时存储位于 `/tmp`，重启后会丢失。
- 外部存储必须填写已经挂载的 `/mnt/...` 目录。启动服务或应用配置时，如果没有检测到该挂载，系统会拒绝继续，不会改写到 Overlay。运行期间不要移除挂载；客户端不会持续监控挂载状态。

启用「本地收集并发送 Rule-Bot」时，还需填写服务方提供的完整入口和 Token。首次启用时保持「发送已有域名」关闭，避免把历史清单一次性外发。

### 3. 保存并验证

1. 选择「保存并应用」。
2. 在「概览」确认服务状态为运行中。
3. 确认目标实例为已连接。保存成功只代表配置可以启动，不代表离线 Controller 已经连通。
4. 产生一次此前未收集、实际命中 `MATCH` 的有效域名。
5. 等待最长一个刷新间隔，再打开「本地结果」确认新域名已经出现。

「本地结果」可以搜索、下载或清空当前结果。清空操作会同时重置 Rule-Bot 投递状态，而且无法撤销；执行前应先导出需要保留的数据。

## 服务总开关

「概览」和「收集与 Rule-Bot」都提供服务总开关：

- 关闭后，设置会持久保存，服务立即停止。
- 开启后，系统先检查配置，再启动服务。
- 开关状态在路由器重启后保持不变。

服务关闭时，重新加载和重启按钮不可用。

## 备份与固件升级

「备份与恢复」页面可以导出和导入 Rule-Bot Client 数据。备份包含：

- UCI 配置；
- 手工配置的 Controller 和 Rule-Bot 凭据（自动发现的 OpenClash、Nikki 密钥不包含在内）；
- 自定义 CA 证书与排除清单；
- 持久化域名清单和 Rule-Bot 状态；
- 固件升级后的恢复脚本。

自动发现的密钥、生成后的运行配置和运行状态位于 `/var/run/rule-bot-client/`，不会进入备份。

备份文件包含敏感配置和域名数据。下载后应限制访问，不要上传到公开网盘、Issue 或聊天记录。

LuCI 的域名导出和备份文件上限均为 4 MiB。恢复时，上传的压缩包本身和解包后的文件总量也都不得超过 4 MiB。输出文件只追加且不会自动过期；接近或超过上限时，先通过 SSH 在受限位置复制和整理数据，再执行备份或固件升级。

本项目软件包不在 OpenWrt 官方软件源中，因此需要把「保留配置」和「保留软件包」分开理解：

- 普通 `sysupgrade` 默认不会保留手工安装的软件包。
- Attended Sysupgrade（值守式升级）和 `owut` 也不能从 OpenWrt 官方源重装本项目的 Release 包。保留包列表包含无法取得的软件包时，镜像构建可能停止；如果最终安装的升级镜像没有包含 Rule-Bot Client，核心程序、procd 服务和 LuCI 页面都会消失。
- 选择保留设置且 sysupgrade 保留清单完整时，UCI 配置、默认 `/etc/rule-bot-client/data/` 中的持久化数据和恢复脚本可以继续保留。`/tmp` 中的临时数据不会保留；外部存储的数据由对应挂载独立保存。

OpenWrt 对普通升级、Attended Sysupgrade 和 `owut` 的行为说明见[保留软件包](https://openwrt.org/docs/guide-user/installation/sysupgrade.packages)和 [`owut` 使用指南](https://openwrt.org/docs/guide-user/installation/sysupgrade.owut)。

因此，完成固件升级后应分别检查软件包和配置，不能只凭配置仍在就判断插件可用。升级前建议：

1. 在「备份与恢复」页面导出备份。
2. 确认页面显示 sysupgrade 保留清单完整。
3. 完成固件升级。
4. 检查 Rule-Bot Client 软件包是否存在；如果已经丢失，重新下载 `releases/latest` 中的统一安装脚本并执行，或使用 `/etc/rule-bot-client/recover.sh` 按指定包 URL 和 SHA-256 恢复软件包。
5. 返回「概览」和「本地结果」验证服务、连接与数据。

恢复脚本不会自动运行。

## 更新 Rule-Bot Client

更新前先导出备份，然后按「安装正式版本」中的地址重新下载统一安装脚本并执行。生成后的脚本固定对应一个 Release；不要复用 `/tmp` 中以前下载的旧脚本，否则只会重新安装旧版本。

更新完成后，检查：

1. 「概览」中的服务状态和实例连接状态。
2. 「日志与诊断」中的包管理器、架构和保留清单状态。
3. 「本地结果」中的既有数据和新收集结果。

如遇问题，转到[故障排查](故障排查)。

## 卸载

先在「备份与恢复」页面导出需要保留的数据，然后按设备的包管理器卸载：

```sh
# OpenWrt 24.10
opkg remove luci-app-rule-bot-client

# OpenWrt 25.12
apk del luci-app-rule-bot-client
```

软件包卸载脚本会停止并禁用服务。不要假设包管理器会删除全部配置和持久化数据；需要清理残留文件时，先检查和备份，再单独处理。
