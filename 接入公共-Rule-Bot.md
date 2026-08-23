# 🔗 接入公共 Rule-Bot

> 🧭 **页面导航：** [Wiki 首页](Home) · [配置说明](配置说明) · [OpenWrt 使用指南](OpenWrt-使用指南) · [Linux 部署方式](Linux-与-Docker) · [故障排查](故障排查)

本文以项目配套的公共 [Rule-Bot（@asailor_rulebot）](https://t.me/asailor_rulebot) 为例，说明从申请个人 Token 到确认 Rule-Bot 已经处理域名的完整流程。这个公共服务用于把通过检查的域名补充到 [Custom_OpenClash_Rules 的 `rule/Custom_Direct.list`](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/rule/Custom_Direct.list)。仓库工作流随后生成供不同使用方式选择的派生规则；具体规则格式和使用方法以 Custom_OpenClash_Rules 文档为准。

启用发送前，同时阅读 [Rule-Bot Client 隐私说明](https://github.com/Aethersailor/Rule-Bot-Client/blob/master/PRIVACY.md)和 [Rule-Bot 服务端隐私说明](https://github.com/Aethersailor/Rule-Bot/blob/master/PRIVACY.md)。两份说明分别覆盖本地采集与发送、服务端检查与公开提交。

> [!NOTE]
> 只需要在本地保存域名时，不需要申请 Token。保持 Rule-Bot 关闭即可，本地收集不依赖公共服务。

> [!IMPORTANT]
> 公共 Rule-Bot 的个人 Token 不是 Mihomo 控制接口密钥，也不是通过 BotFather 申请的 Telegram Bot Token。使用公共服务时，不需要自行部署 Rule-Bot，也不需要创建 Telegram 机器人。

## 完整流程

`确认本地收集正常` → `私聊公共 Rule-Bot` → `同意隐私说明` → `申请 Token 并通过群成员验证` → `保存完整提交地址和个人 Token` → `填写 Rule-Bot Client` → `启用并验证处理结果`

## 1. 先确认本地收集正常

申请 Token 前，先保持 Rule-Bot 关闭，并完成以下检查：

1. 确认 Rule-Bot Client 正在运行。
2. 确认至少一个 Mihomo 控制接口已经连接。
3. 访问一个此前未收集、最终由兜底规则 `MATCH` 处理的域名。
4. 确认「本地结果」或本地域名清单出现该域名。

本地没有结果时，接入 Rule-Bot 也不会产生提交。先按[故障排查](故障排查#已连接但没有收集到域名)修复本地收集，再继续后续步骤。

> [!CAUTION]
> Rule-Bot Client 可能观察个人、家庭或组织网络访问的域名。启用发送前，必须确认有权收集和提交这些数据。通过检查的域名会公开进入目标 GitHub 规则仓库及提交历史，之后关闭客户端或吊销 Token 不能撤回已有公开提交。

## 2. 打开公共 Rule-Bot

1. 在 Telegram 中私聊 [@asailor_rulebot](https://t.me/asailor_rulebot)。
2. 发送 `/start`，打开机器人首页。
3. 选择「🔗 Rule-Bot Client」。

Token 申请和管理必须在私聊中完成，不要在交流群中发送 Token 或完整提交地址。

## 3. 阅读并同意隐私说明

1. 在「Rule-Bot Client Community 接入」页面选择「🛡️ 隐私说明」。
2. 阅读页面中的数据范围、账号关联和公开范围。
3. 需要查看完整内容时，选择「📖 完整隐私说明」。
4. 确认接受后，选择「✅ 同意隐私说明」。

不同意隐私说明时，不要申请 Token。仍可继续使用 Rule-Bot Client 的本地收集功能。

## 4. 申请个人 Token

1. 返回「Rule-Bot Client Community 接入」页面。
2. 选择「🔑 申请 Token」。
3. 如果机器人提示尚未通过群成员验证，选择「📢 加入群组」，加入 [Custom OpenClash Rules 交流群](https://t.me/custom_openclash_rules_group)。
4. 返回机器人，选择「✅ 已加入，重新验证」。验证成功后，重新进入「🔗 Rule-Bot Client」，再次选择「🔑 申请 Token」。

机器人签发凭据后，会另外发送一条凭据消息，其中包含：

- **接口入口**：Rule-Bot Client 需要填写的完整提交地址；
- **个人 Token**：当前 Telegram 账号对应的访问令牌；
- **有效期至**：当前 Token 的到期时间。

选择「📋 复制入口」和「📋 复制 Token」，立即保存两项内容。Token 只在签发时显示一次。不要只记录网站域名，也不要自行删改接口入口中的路径。

> [!WARNING]
> 个人 Token 的作用类似密码。不要把 Token、完整提交地址、包含真实凭据的配置、截图或日志发送到群聊、Issue 或公开仓库。妥善保存后，可以选择「🗑️ 删除凭据消息」；删除消息不会吊销 Token。

## 5. 填写 Rule-Bot Client

根据部署方式选择一种配置方法。首次启用时，保持「发送已有域名」关闭，避免一次性发送本地清单中的历史内容。

### OpenWrt

1. 打开「服务 → Rule-Bot Client → 收集与 Rule-Bot」。
2. 把「工作模式」改为「本地收集并发送 Rule-Bot」。
3. 把机器人提供的「接口入口」完整粘贴到「完整提交地址」。
4. 把机器人提供的「个人 Token」粘贴到「Token」。
5. 保持「发送已有域名」关闭。
6. 选择「保存并应用」。

页面重新加载后，Token 输入框不会显示原值；页面提示已经配置 Token 即表示凭据已保存。不要为了确认而反复重新粘贴或重新签发。

### Linux、Windows 或 Docker Compose

编辑当前正在使用的 `config.json`，把现有 `rule_bot` 部分改为以下结构。不要覆盖已有的 `instances`、`output` 和其他配置：

```json
"rule_bot": {
  "enabled": true,
  "endpoint": "paste-the-complete-endpoint-from-rule-bot",
  "token": "paste-your-personal-token",
  "send_existing": false,
  "privacy": {
    "reduce_to_registrable_domain": true,
    "exclude_suffixes": []
  }
}
```

`endpoint` 必须填写机器人提供的完整接口入口，`token` 必须填写当前有效的个人 Token。JSON 中的逗号和引号必须保持正确。

按部署方式检查配置：

Debian 软件包或 systemd 服务：

```sh
sudo -u rule-bot-client \
  /usr/bin/rule-bot-client --config /etc/rule-bot-client/config.json --check
sudo systemctl restart rule-bot-client
sudo journalctl -u rule-bot-client -n 100 --no-pager
```

Docker Compose：

```sh
cd /opt/rule-bot-client
docker compose run --rm rule-bot-client --config /data/config.json --check
docker compose restart rule-bot-client
docker compose logs --tail=100
```

Windows 便携版：

```powershell
.\rule-bot-client.exe --config .\config.json --check
```

检查成功后，结束正在运行的旧进程，再重新执行 `rule-bot-client.exe`；如果使用任务计划程序或其他启动方式，应通过原方式重新启动。

看到 `configuration is valid` 只表示配置、凭据格式和文件权限通过检查，不表示客户端已经连接 Mihomo，也不表示公共 Rule-Bot 已经收到域名。

## 6. 验证接入结果

配置生效后，按以下顺序验证：

1. 确认后台服务仍在运行。
2. 确认 Mihomo 监听目标仍然显示已连接。
3. 等待一个新的、最终由 `MATCH` 处理且未被本地排除的域名进入本地清单。
4. 查看「日志与诊断」、当前 Windows 窗口、systemd 日志或 Docker 日志中的 Rule-Bot 处理结果。

以下结果表示当前域名已经处理完成，不需要重试：

- 已添加到公开规则；
- 规则中已经存在；
- GeoSite 域名库已经覆盖；
- 服务端策略拒绝添加。

不是每个本地域名都会写入 GitHub。客户端会先执行本地去重和排除，Rule-Bot 还会检查已有规则、GeoSite 域名库和服务端策略。

如果日志持续重试，按状态处理：

- HTTP `401` 或 `403`：Token 错误、过期或已经吊销，也可能是入口前方的代理拒绝请求；
- HTTP `404`：完整提交地址不正确，不要自行拼接或删改路径；
- HTTP `429`：达到服务端速率限制，客户端会自动延长等待时间并重试；
- HTTP `5xx` 或网络错误：公共 Rule-Bot 暂时不可用，客户端会保留发送进度并重试。

更多判断步骤见[故障排查：本地有域名，但 Rule-Bot 没有添加规则](故障排查#本地有域名但-Rule-Bot-没有添加规则)。

## 7. 续签、吊销或停止发送

- **Token 即将到期或已经遗失**：私聊机器人，进入「🔗 Rule-Bot Client」，选择「🔄 重新签发 Token」。新 Token 签发后，旧 Token 立即失效；随后必须更新客户端配置。
- **不再使用公共 Rule-Bot**：先在客户端关闭 Rule-Bot 发送，再在机器人接入页面选择「🚫 吊销当前 Token」。
- **撤回隐私同意**：在「🛡️ 隐私说明」中选择「🚫 撤回同意并吊销 Token」。当前 Token 会同时吊销，但既有公开规则不会删除或修改。

关闭 Rule-Bot 发送不会删除本地域名清单。重新启用时，如果发送进度文件仍然存在，客户端会从原进度继续。

---

⚙️ [查看全部配置字段](配置说明#可选发送给-Rule-Bot) · 🩺 [排查发送失败](故障排查#Rule-Bot-一直重试) · 🔐 [客户端隐私说明](https://github.com/Aethersailor/Rule-Bot-Client/blob/master/PRIVACY.md) · 🔐 [服务端隐私说明](https://github.com/Aethersailor/Rule-Bot/blob/master/PRIVACY.md)
