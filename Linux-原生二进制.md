# 🧰 Linux 原生二进制

> 🧭 **页面导航：** [Linux 部署方式](Linux-与-Docker) · [配置说明](配置说明) · [故障排查](故障排查) · [下载最新版本](https://github.com/Aethersailor/Rule-Bot-Client/releases/latest)

本页适合无法使用 Debian 软件包或 Docker、并且熟悉 Linux 用户和服务管理的用户。Debian、Ubuntu 等系统优先使用 [Debian 软件包](Debian-软件包)，步骤更少。

原生安装没有图形管理页面。你需要编辑 JSON 配置文件，并使用 systemd 将程序作为后台服务运行。systemd 是多数 Linux 发行版用于管理开机启动和后台服务的组件。

> 📌 **本页导航：** [下载与校验](#下载并校验文件) · [安装配置](#安装程序和配置) · [创建服务](#创建后台服务) · [更新](#更新) · [卸载](#停用或卸载)

> [!IMPORTANT]
> 同一套网络通常只需部署一个 Rule-Bot Client。只要这台设备能够访问多个 Mihomo 控制接口，就能在一份配置中添加多个监听目标；不要再在 OpenWrt 上重复安装。

## 下载并校验文件

从 [Releases](https://github.com/Aethersailor/Rule-Bot-Client/releases/latest) 下载与系统架构匹配的 `tar.gz` 和同一版本的 `checksums.txt`。以下示例使用 RISC-V 64 位压缩包；请把 `archive` 改成实际下载的精确文件名：

```sh
archive='rule-bot-client_v0.2.1_linux_riscv64.tar.gz'
package=${archive%.tar.gz}
awk -v file="./$archive" '$2 == file { print }' checksums.txt | sha256sum -c -
tar -xzf "$archive"
cd "$package"
./rule-bot-client --version
```

校验失败时不要继续安装，应重新下载文件并确认压缩包与 `checksums.txt` 来自同一版本。

## 安装程序和配置

以下命令把程序安装到 `/usr/bin`，以便复用项目提供的 systemd 服务文件：

```sh
sudo install -m 0755 rule-bot-client /usr/bin/rule-bot-client
sudo install -d -m 0755 /etc/rule-bot-client
sudo install -m 0600 config.example.json /etc/rule-bot-client/config.json
sudo editor /etc/rule-bot-client/config.json
```

先只填写 Mihomo 控制接口地址和密钥，并保持 `rule_bot.enabled=false`。Mihomo 控制接口是 Mihomo 自带的 HTTP 管理接口，配置项通常叫 `external-controller`，不是需要另行安装的程序。字段说明和多个监听目标示例见[配置说明](配置说明)。

此时不要启动程序。先创建专用服务用户和状态目录，避免产生后台服务无权读取的文件。

## 创建后台服务

以下步骤适用于带有 `systemd`、`getent`、`groupadd` 和 `useradd` 的发行版。其他发行版需要按本机的用户和服务管理方式调整。

### 1. 创建专用用户和目录

```sh
getent group rule-bot-client >/dev/null || sudo groupadd --system rule-bot-client
nologin_path=
for candidate in /usr/sbin/nologin /sbin/nologin /usr/bin/nologin /bin/false /usr/bin/false; do
  if [ -x "$candidate" ]; then
    nologin_path=$candidate
    break
  fi
done
[ -n "$nologin_path" ] || { echo '找不到 nologin 或 false 可执行文件' >&2; exit 1; }
getent passwd rule-bot-client >/dev/null || \
  sudo useradd --system --gid rule-bot-client \
    --home-dir /var/lib/rule-bot-client --no-create-home \
    --shell "$nologin_path" rule-bot-client

sudo install -d -o rule-bot-client -g rule-bot-client -m 0750 /var/lib/rule-bot-client
sudo chown -R rule-bot-client:rule-bot-client /var/lib/rule-bot-client
sudo chown root:rule-bot-client /etc/rule-bot-client/config.json
sudo chmod 0640 /etc/rule-bot-client/config.json
```

### 2. 安装 systemd 服务文件

将 `release` 改成准备安装的版本。服务文件和程序必须来自同一版本：

```sh
release='v0.2.1'
curl -fsSL \
  "https://raw.githubusercontent.com/Aethersailor/Rule-Bot-Client/$release/deploy/systemd/rule-bot-client.service" \
  -o /tmp/rule-bot-client.service
sudo install -m 0644 /tmp/rule-bot-client.service /etc/systemd/system/rule-bot-client.service
rm /tmp/rule-bot-client.service
```

项目提供的服务文件固定使用以下路径：

- 程序：`/usr/bin/rule-bot-client`
- 配置：`/etc/rule-bot-client/config.json`
- 状态和域名清单：`/var/lib/rule-bot-client`
- 运行用户：`rule-bot-client`

不要把程序改装到 `/usr/local/bin` 后直接套用该服务文件。

### 3. 以服务用户检查配置

```sh
sudo -u rule-bot-client \
  /usr/bin/rule-bot-client --config /etc/rule-bot-client/config.json --check
```

看到 `configuration is valid` 只说明格式、路径和权限检查通过，不代表已经连接 Mihomo。

如需先测试连接，可用最终服务身份前台运行。日志出现 `instance=... connected` 后按 `Ctrl+C` 结束：

```sh
sudo -u rule-bot-client \
  /usr/bin/rule-bot-client --config /etc/rule-bot-client/config.json
```

### 4. 启动后台服务

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now rule-bot-client
sudo systemctl status rule-bot-client --no-pager
```

访问一个最终由 Mihomo 兜底规则 `MATCH` 处理的新域名，等待最长一个刷新间隔后检查：

```sh
sudo cat /var/lib/rule-bot-client/domains.txt
```

如果所有连接都命中 `MATCH` 前面的其他规则，没有新增域名是正常现象。仍有疑问时查看[故障排查](故障排查)。

## 更新

从新版本的 Release 下载、校验并解压文件，不要覆盖现有配置。进入新解压目录后，先把候选程序安装到临时路径，再以服务用户检查：

```sh
sudo install -m 0755 rule-bot-client /usr/bin/rule-bot-client.new
sudo -u rule-bot-client \
  /usr/bin/rule-bot-client.new --config /etc/rule-bot-client/config.json --check
```

只有检查成功后才替换并重启：

```sh
sudo systemctl stop rule-bot-client
sudo mv /usr/bin/rule-bot-client.new /usr/bin/rule-bot-client
sudo systemctl start rule-bot-client
sudo systemctl status rule-bot-client --no-pager
```

候选检查失败不会影响当前服务，可以删除 `/usr/bin/rule-bot-client.new` 后继续排查。保留上一版本压缩包，便于必要时按相同步骤换回旧程序。

如果目标版本同时更新了 systemd 服务文件，应下载同一标签下的新文件、审阅差异，并在替换后运行 `sudo systemctl daemon-reload`。使用环境变量凭据时，还要确保检查命令获得与 systemd 服务相同的受限环境。

## 查看版本

```sh
rule-bot-client --version
```

输出包含版本、源码提交和构建时间。

## 停用或卸载

以下命令移除程序和后台服务，但保留配置、域名数据和专用系统用户：

```sh
sudo systemctl disable --now rule-bot-client
sudo rm /etc/systemd/system/rule-bot-client.service
sudo rm /usr/bin/rule-bot-client
sudo systemctl daemon-reload
```

确认不再需要后，再单独检查和处理 `/etc/rule-bot-client`、`/var/lib/rule-bot-client` 及 `rule-bot-client` 用户。不要把这些数据与程序一起直接删除。
