# 📡 OpenWrt 使用指南

> 🧭 **页面导航：** [Wiki 首页](Home) · [Linux 部署方式](Linux-与-Docker) · [配置说明](配置说明) · [故障排查](故障排查) · [隐私说明](https://github.com/Aethersailor/Rule-Bot-Client/blob/master/PRIVACY.md)

OpenWrt 软件包包含 Rule-Bot Client 程序、后台服务、配置和 LuCI 管理页面。LuCI 是 OpenWrt 的 Web 管理界面。本页适用于只有 OpenWrt 设备适合长期运行客户端的用户。

本文所说的「Mihomo 控制接口」是 Mihomo 自带的 HTTP 管理接口，配置项通常叫 `external-controller`，不是需要另外安装的程序。

Rule-Bot 是可选的配套服务，用来进一步检查域名是否需要补充规则。首次使用可以保持关闭，本地收集不依赖 Rule-Bot。

> 📌 **本页导航：** [支持范围](#支持范围) · [安装](#安装正式版本) · [首次配置](#首次配置) · [备份与升级](#备份与固件升级) · [更新客户端](#更新-rule-bot-client) · [卸载](#卸载)

> [!IMPORTANT]
> **部署选择：** 同一套网络通常只需部署一个 Rule-Bot Client。一个 OpenWrt 客户端可以同时连接本机或其他设备上的多个 Mihomo 控制接口，不需要在每台路由器和 Linux 主机上重复安装。只有网络相互隔离、单一部署位置无法访问全部控制接口时，才需要多个客户端。

> [!WARNING]
> **固件升级提醒：** 本项目的 OpenWrt 包只通过 GitHub Releases 发布，不属于 OpenWrt 官方软件源。普通固件升级、Attended Sysupgrade（在线定制固件升级）或 `owut` 命令行升级工具，都不能保证保留或自动重装这个第三方包。
>
> 条件允许时，优先把客户端部署到常驻 Linux、NAS 或其他能够运行 Docker 的设备。只有 OpenWrt 是唯一合适的常驻设备时，再采用本页方案。

## 支持范围

| OpenWrt 系列 | 软件包格式 | 支持的设备架构 |
| --- | --- | --- |
| 24.10 | IPK（使用 `opkg` 安装） | `x86_64`、`aarch64_generic`、`mips_24kc`、`mipsel_24kc` |
| 25.12 | APK（使用 `apk` 安装） | `x86_64`、`aarch64_generic`、`mips_24kc`、`mipsel_24kc` |

统一安装脚本会自动读取软件包管理器、OpenWrt 系列和设备架构。如果找不到唯一匹配的软件包，脚本会停止，不会尝试安装通用 Linux 压缩包。

## 安装前

确认以下条件：

- 路由器能够通过 HTTPS 访问 GitHub Releases。
- 路由器正在运行使用 Mihomo 内核的 OpenClash 或 Nikki，或者能够访问另一台设备上的 Mihomo 控制接口。
- Mihomo 日志级别为 `info` 或更详细。
- 已确认有权收集经过这台路由器的域名数据。

不知道 Mihomo 控制接口是什么，或不知道地址和密钥在哪里时，先阅读[配置说明：Mihomo 控制接口是什么](配置说明#Mihomo-控制接口是什么)。OpenClash 和 Nikki 用户通常可以使用自动发现，不需要手工填写地址。

> [!CAUTION]
> **隐私提醒：** 软件包安装后会启用后台服务并尝试启动。默认工作模式是「仅本地收集」，并默认启用 OpenClash 自动发现。如果 OpenClash 正在运行且配置有效，客户端可能立即开始把新域名写入路由器。Rule-Bot 发送功能默认关闭，不会自动把域名发送到外部。

## 安装正式版本

普通用户使用统一安装脚本即可：

1. 下载最新正式版本的安装脚本：

   ```sh
   wget -O /tmp/install-rule-bot-client-openwrt.sh \
     https://github.com/Aethersailor/Rule-Bot-Client/releases/latest/download/install-rule-bot-client-openwrt.sh
   ```

2. 查看下载的脚本：

   ```sh
   cat /tmp/install-rule-bot-client-openwrt.sh
   ```

3. 执行安装：

   ```sh
   sh /tmp/install-rule-bot-client-openwrt.sh
   ```

脚本会下载同一正式版本中的软件包清单，匹配当前设备，校验下载文件的大小和 SHA-256 校验值，然后交给 `opkg` 或 `apk` 安装。

### 进阶：离线安装

无法在路由器上访问 GitHub 时，可以从 [Releases](https://github.com/Aethersailor/Rule-Bot-Client/releases/latest) 下载匹配的软件包，并对照 `openwrt-manifest.tsv` 或 `openwrt-checksums.txt` 校验。

OpenWrt 25.12 的 APK 尚未使用软件源密钥签名，因此手工安装本地包时需要明确允许未签名包：

```sh
# OpenWrt 24.10（示例为 x86_64）
opkg install ./luci-app-rule-bot-client_0.3.3-r1_x86_64.ipk

# OpenWrt 25.12（示例为 x86_64）
apk add --allow-untrusted ./luci-app-rule-bot-client-0.3.3-r1_x86_64.apk
```

不要跨 OpenWrt 系列或设备架构安装。离线安装还要求路由器已经具备软件包声明的依赖；缺少 `ca-bundle`、`rpcd`、`ucode`、`ucode-mod-fs` 或 `luci-base` 时，需要同时准备当前 OpenWrt 版本的依赖包。普通用户优先使用统一安装脚本，它会自动完成版本和架构检查。

## 首次配置

安装完成后，在 OpenWrt Web 管理界面中打开「服务 → Rule-Bot Client」。

### 1. 连接 Mihomo 控制接口

进入「监听目标」页面：

- **使用 OpenClash**：默认已经启用自动发现。选择「测试连接」确认状态。
- **使用 Nikki**：启用 Nikki 自动适配器，保存后再选择「测试连接」。
- **Mihomo 位于其他设备**：选择「添加目标」，填写显示名称、「控制器地址」和「控制器密钥」。这里的「控制器」就是 Mihomo 控制接口。
- **需要采集多个 Mihomo**：添加或启用多个监听目标。每个目标独立连接，结果写入同一个本地域名清单并统一去重。

手工填写的控制接口地址只包含协议、主机和端口，例如 `http://192.168.1.2:9090`。不要附加 `/logs`、查询参数、用户名或密码。Mihomo 没有设置 `secret` 时，「控制器密钥」可以留空。

控制接口需要跨越不可信网络时，使用 HTTPS 或受保护的专用网络。不要把没有设置密钥的 Mihomo 控制接口直接暴露到公网。

### 2. 选择保存和发送方式

进入「收集与 Rule-Bot」页面：

- 首次使用建议选择「仅本地收集」。确认连接和本地结果正常后，再考虑启用 Rule-Bot。
- 域名模式建议保持「可注册域名」。例如，`service.example.co.uk` 保存为 `example.co.uk`，从而减少完整子域带来的识别风险。
- 持久存储默认使用 `/etc/rule-bot-client/data/`，路由器重启后仍会保留。
- 临时存储位于 `/tmp`，路由器重启后会丢失。
- 外部存储必须填写已经挂载的 `/mnt/...` 目录。保存配置或启动服务时，如果系统没有检测到该挂载，服务会拒绝启动，不会改写到路由器内置存储。服务运行期间不要移除挂载；客户端不会持续监控挂载状态。

启用「本地收集并发送 Rule-Bot」时，还需要填写服务方提供的完整提交地址和访问令牌（Token）。首次启用时保持「发送已有域名」关闭，避免一次性发送本地域名清单中的历史内容。

### 3. 保存并验证

1. 选择「保存并应用」。
2. 在「概览」确认服务状态为运行中。
3. 在「监听目标」确认相应目标显示已连接。保存成功只代表配置可以启动，不代表离线的 Mihomo 已经连通。
4. 访问一个此前未收集的域名，并在 Mihomo 管理面板、OpenClash 日志或连接详情中确认它最终由兜底规则 `MATCH` 处理。
5. 等待最长一个刷新间隔，再打开「本地结果」，确认新域名已经出现。所有连接都命中前面的其他规则时，没有新增域名是正常现象。

「本地结果」页面可以搜索、下载或清空当前结果。清空操作会同时重置 Rule-Bot 发送进度，而且无法撤销。执行前，先导出需要保留的数据。

## 开启或关闭服务

「概览」和「收集与 Rule-Bot」页面都提供服务总开关：

- 关闭后，设置仍会保存，但后台服务会立即停止。
- 开启后，系统先检查配置，再启动后台服务。
- 路由器重启后，开关状态保持不变。

服务关闭时，重新加载和重启按钮不可用。

## 备份与固件升级

「备份与恢复」页面可以导出和导入以下数据：

- OpenWrt 配置；
- 手工填写的 Mihomo 控制接口密钥和 Rule-Bot 访问令牌；自动发现的 OpenClash、Nikki 密钥不包含在内；
- 自定义证书颁发机构（CA）证书和域名排除清单；
- 持久化域名清单和 Rule-Bot 发送进度；
- 固件升级后用于重新安装软件包的恢复脚本。

自动发现的密钥、程序生成的运行配置和运行状态位于 `/var/run/rule-bot-client/`，不会进入备份。

备份文件包含敏感配置和域名数据。下载后应限制访问，不要上传到公开网盘、Issue 或聊天记录。

LuCI 的域名导出和备份文件上限都是 4 MiB。恢复时，上传的压缩包本身和解压后的文件总量也都不能超过 4 MiB。输出文件只追加新内容，并且不会自动过期。接近上限时，先通过 SSH 把数据复制到权限受限的位置并进行整理，再执行备份或固件升级。

### 为什么升级后插件可能消失

本项目软件包不在 OpenWrt 官方软件源中，因此「保留配置」和「保留软件包」是两件事：

- 普通 `sysupgrade` 固件升级默认不会保留手工安装的软件包。
- Attended Sysupgrade（在线定制固件升级）和 `owut` 命令行升级工具也无法从 OpenWrt 官方软件源取得本项目的 Release 包。如果升级工具要求保留这个包，镜像构建可能因为找不到软件包而停止。如果最终安装的升级镜像没有包含 Rule-Bot Client，程序、后台服务和 LuCI 管理页面都会消失。
- 选择保留设置且 sysupgrade 保留清单完整时，OpenWrt 配置、默认 `/etc/rule-bot-client/data/` 中的持久化数据和恢复脚本可以继续保留。`/tmp` 中的临时数据不会保留；外部存储的数据由对应挂载独立保存。

OpenWrt 的相关说明见[保留软件包](https://openwrt.org/docs/guide-user/installation/sysupgrade.packages)和 [`owut` 使用指南](https://openwrt.org/docs/guide-user/installation/sysupgrade.owut)。

### 升级前后需要做什么

1. 在「备份与恢复」页面导出备份。
2. 确认页面显示 sysupgrade 保留清单完整。
3. 完成 OpenWrt 固件升级。
4. 检查 Rule-Bot Client 软件包和 LuCI 页面是否仍然存在。如果软件包已经丢失，重新下载 `releases/latest` 中的统一安装脚本并执行；也可以使用 `/etc/rule-bot-client/recover.sh`，通过指定的软件包 URL 和 SHA-256 校验值重新安装。
5. 返回「概览」「监听目标」和「本地结果」，检查服务、Mihomo 连接和已有数据。

配置仍然存在，不代表软件包仍然存在。恢复脚本不会自动运行。

## 更新 Rule-Bot Client

打开「服务 → Rule-Bot Client → 软件更新」：

- 选择「检查更新」只读取 GitHub 最新稳定版，不会安装；
- 选择「安装更新」会安装页面显示、与当前软件包格式和设备架构完全匹配的版本；
- 开启「自动更新」后，设备每天检查一次。默认关闭，保存设置后才会生效。

更新程序会核对下载大小和 SHA-256，并验证候选程序及现有配置。安装期间会保留服务原有启用状态、UCI 配置和持久化数据；新服务无法正常运行时会尝试换回原版本。网络中断、找不到唯一匹配的软件包或校验失败时不会安装。

更新完成后，依次检查「概览」中的服务状态、「监听目标」中的 Mihomo 连接，以及「本地结果」中的已有数据和新收集结果。

这里更新的是 Rule-Bot Client 软件包，不能代替 OpenWrt 固件升级。固件升级后第三方软件包仍可能消失，应按上一节恢复。

如遇问题，转到[故障排查](故障排查)。

## 卸载

先在「备份与恢复」页面导出需要保留的数据，再按设备的软件包管理器卸载：

```sh
# OpenWrt 24.10
opkg remove luci-app-rule-bot-client

# OpenWrt 25.12
apk del luci-app-rule-bot-client
```

卸载时，软件包脚本会停止并禁用后台服务。软件包管理器不保证删除全部配置和持久化数据。需要清理残留文件时，先检查和备份，再单独处理。
