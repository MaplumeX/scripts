# scripts

个人脚本集合。

## Debian 服务器初始化

`debian-init.sh` 会完成系统升级、可选创建 sudo 用户、随机 SSH 高位端口、防火墙（交互选择 UFW 或 iptables）、
Fail2ban、上海时区与 Chrony 时间同步，以及 BBR + fq 配置（支持 Debian 12 及以上版本）。

### 一键运行

在 Debian 12+ 服务器上执行：

```bash
curl -fsSL https://raw.githubusercontent.com/MaplumeX/scripts/main/debian-init.sh | sudo bash
```

如果当前已经是 `root` 用户，也可以执行：

```bash
curl -fsSL https://raw.githubusercontent.com/MaplumeX/scripts/main/debian-init.sh | bash
```

> 脚本会升级系统、修改 SSH 端口并重置已有防火墙规则。请保持当前 SSH
> 会话，在执行完成后另开终端测试输出的新 SSH 端口，确认可正常登录后再
> 关闭原会话。

### 下载后运行

```bash
curl -fLO https://raw.githubusercontent.com/MaplumeX/scripts/main/debian-init.sh
sudo bash debian-init.sh
```

运行时会交互式提示：
- 选择防火墙（`UFW` 或 `iptables`，默认 `UFW`）
- 是否创建新的 `sudo` 用户（输入用户名与两次确认密码，自动安装 `sudo` 并加入 `sudo` 组）

也支持通过环境变量跳过交互：

```bash
curl -fsSL https://raw.githubusercontent.com/MaplumeX/scripts/main/debian-init.sh \
  | sudo FIREWALL=iptables NEW_SUDO_USER=ops NEW_SUDO_PASSWORD='your-password' bash
```

首次运行会在 `20000-60000` 中选择一个未监听的随机端口；重复运行会沿用该
端口。如需重新随机生成端口：

```bash
curl -fsSL https://raw.githubusercontent.com/MaplumeX/scripts/main/debian-init.sh | sudo FORCE_NEW_SSH_PORT=1 bash
```

脚本会重置已有防火墙规则，只放行 `80/tcp`、`443/tcp` 和新的 SSH 端口（选择 `iptables` 时会同时配置 IPv4/IPv6 并通过 `iptables-persistent` 持久化）。
执行完成后先保持当前连接，再开一个终端确认新 SSH 端口可以登录。
