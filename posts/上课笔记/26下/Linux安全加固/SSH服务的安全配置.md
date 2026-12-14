---
title: SSH服务的安全配置
published: 2026-09-18
tags:
  - 上课
category: Linux安全加固
---
# SSH
## 一、SSH 基础与配置文件语法

SSH 服务端主配置文件是：

```text
/etc/ssh/sshd_config
```

客户端配置文件是 `/etc/ssh/ssh_config` 和 `~/.ssh/config`，不要混淆。本文只讨论服务端 `sshd_config`。

基本操作：

```bash
# RHEL / Rocky / AlmaLinux
systemctl enable --now sshd
systemctl restart sshd

# Ubuntu / Debian 服务名通常是 ssh
systemctl enable --now ssh
systemctl restart ssh
```

修改配置后的正确顺序：

```bash
sshd -t          # 先做语法检查
systemctl restart sshd
```

**重要：修改 SSH 配置时不要退出当前已连接的会话。** 另开一个终端测试新连接，确认能登录后再关闭旧会话，避免配置错误把自己锁在服务器外。

`sshd_config` 语法要点：

- 每行格式为 `关键字 参数值`，中间用空格分隔，不是 `=`。
- `#` 开头为注释。
- 大多数关键字**第一次出现的值生效**；较新发行版会在文件开头 `Include /etc/ssh/sshd_config.d/*.conf`，因此 drop-in 文件中的值可能优先于主文件后面的配置。
- `Match` 块从 `Match` 开始，到下一个 `Match` 或文件末尾结束；块内配置只对匹配的用户/地址生效，并覆盖全局配置。
- 修改后用 `sshd -t` 检查语法，用 `sshd -T` 查看最终生效配置。

---

## 二、sshd_config 核心配置项逐项作用

### 2.1 你笔记中涉及的配置项

| 配置项                            | 示例                                        | 作用与注意                                                                                                                                                                              |
| ------------------------------ | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PermitRootLogin`              | `PermitRootLogin no`                      | 是否允许 root 直接通过 SSH 登录。`no` 表示完全禁止 root 远程登录，无论密码还是密钥；普通用户登录后可用 `sudo` 或 `su` 提权。其他值：`yes` 允许；`prohibit-password` 只允许 root 用密钥、禁止密码；`forced-commands-only` 仅允许带强制命令的密钥。生产环境推荐 `no`。 |
| `AllowUsers`                   | `AllowUsers alice bob`                    | 登录白名单，只允许列出的用户。支持 `user@host` 限定来源。**一旦设置，未列出的所有用户都会被拒绝**，包括 root。多个用户用空格分隔。更适合临时精确控制；用户多时用 `AllowGroups` 更好。                                                                      |
| `PubkeyAuthentication`         | `PubkeyAuthentication yes`                | 是否允许公钥认证。密钥登录必须为 `yes`。默认通常就是 `yes`。                                                                                                                                               |
| `AuthorizedKeysFile`           | `AuthorizedKeysFile .ssh/authorized_keys` | 指定用户公钥文件位置。相对路径相对于用户家目录，`.ssh/authorized_keys` 即 `~/.ssh/authorized_keys`。也可写 `%h/.ssh/authorized_keys`。可指定多个文件，用空格分隔。                                                             |
| `PasswordAuthentication`       | `PasswordAuthentication yes`              | 是否允许密码认证。密钥部署稳定后建议改为 `no`。关闭前必须确认密钥登录可用，并保留一个已登录会话。                                                                                                                                |
| `KbdInteractiveAuthentication` | `KbdInteractiveAuthentication no`         | 是否允许键盘交互认证，常与 PAM 配合。关闭密码登录时，通常也要设为 `no`，避免通过 PAM 交互路径仍然使用密码。旧版本中对应 `ChallengeResponseAuthentication`。                                                                             |
| `UsePAM`                       | `UsePAM yes`                              | 是否启用 PAM。现代发行版通常保持 `yes`，以便账户锁定、密码策略、会话管理等机制生效。不要随意关闭。                                                                                                                             |

> 注意：`AllowUsers` 和 `PermitRootLogin no` 同时存在时，root 会被双重拒绝。若只写 `AllowUsers alice`，则除 alice 外的普通用户也不能登录。

### 2.2 常用安全加固配置项

| 配置项 | 推荐示例 | 作用与注意 |
|---|---|---|
| `Port` | `Port 22` | SSH 监听端口。改非标准端口可减少扫描噪音，但不是安全边界；改端口后必须同步防火墙和 SELinux 端口策略，否则服务看似启动但连不上。 |
| `ListenAddress` | `ListenAddress 0.0.0.0` | 限定监听的 IP。多网卡服务器若只允许内网管理，可写内网地址，减少暴露面。 |
| `AddressFamily` | `AddressFamily any` | 监听 IPv4/IPv6。`any`、`inet`、`inet6`。一般保持默认。 |
| `LoginGraceTime` | `LoginGraceTime 30` | 用户完成认证的宽限时间，超时断开。缩短可减少未认证连接占用。 |
| `MaxAuthTries` | `MaxAuthTries 3` | 单次连接最大认证尝试次数。超过后断开，降低暴力破解效率。 |
| `MaxSessions` | `MaxSessions 4` | 每个网络连接允许的最大会话数。限制复用连接开过多会话。 |
| `MaxStartups` | `MaxStartups 10:30:60` | 限制并发未认证连接数，格式为“开始拒绝:随机丢弃:完全拒绝”的百分比。用于缓解连接耗尽。 |
| `PermitEmptyPasswords` | `PermitEmptyPasswords no` | 禁止空密码账户登录。必须保持 `no`。 |
| `StrictModes` | `StrictModes yes` | 检查用户家目录、`.ssh`、`authorized_keys` 的权限和属主。若家目录或公钥文件可被组/其他用户写，密钥登录会被拒绝。默认 `yes`，不要关闭。 |
| `AuthenticationMethods` | `AuthenticationMethods publickey` | 指定必须通过的认证方式。`publickey` 表示仅公钥；`publickey,password` 表示公钥加密码双因素。设置后优先于单独的口令/密钥开关，改前务必先测试。 |
| `DenyUsers` | `DenyUsers baduser` | 用户黑名单。与 `AllowUsers` 同时存在时，OpenSSH 按 `DenyUsers`、`AllowUsers`、`DenyGroups`、`AllowGroups` 顺序检查。 |
| `AllowGroups` | `AllowGroups sshusers` | 按组设置登录白名单，比逐用户 `AllowUsers` 更易维护。用户必须属于该组。 |
| `DenyGroups` | `DenyGroups nogroup` | 按组拒绝登录。 |
| `X11Forwarding` | `X11Forwarding no` | 是否允许 X11 转发。服务器不需要图形转发时设为 `no`，减少攻击面。 |
| `AllowTcpForwarding` | `AllowTcpForwarding no` | 是否允许 TCP 端口转发/隧道。不需要 SSH 隧道时设为 `no`；若业务依赖隧道则保留 `yes` 或用 `local`/`remote` 限制。 |
| `GatewayPorts` | `GatewayPorts no` | 控制远程端口转发是否绑定到非回环地址。保持 `no` 可避免把内网服务意外暴露。 |
| `PermitTunnel` | `PermitTunnel no` | 是否允许 tun/tap 隧道。不需要时设为 `no`。 |
| `PermitUserEnvironment` | `PermitUserEnvironment no` | 是否允许用户通过 `~/.ssh/environment` 和 `environment=` 设置环境变量。保持 `no` 更安全。 |
| `ClientAliveInterval` | `ClientAliveInterval 300` | 服务端每隔多少秒向客户端发送保活探测。配合下一项可实现空闲超时断开。 |
| `ClientAliveCountMax` | `ClientAliveCountMax 2` | 保活探测无响应多少次后断开。上例约 10 分钟无响应断开。 |
| `UseDNS` | `UseDNS no` | 是否对客户端 IP 做反向 DNS 解析。设为 `no` 可加快登录，避免 DNS 故障导致认证慢。 |
| `LogLevel` | `LogLevel VERBOSE` | 日志详细程度。排错时可设 `VERBOSE`，能看到公钥指纹等；常规可用 `INFO`。 |
| `SyslogFacility` | `SyslogFacility AUTH` | 日志设施，通常保持 `AUTH`。 |
| `Banner` | `Banner /etc/issue.net` | 登录前显示提示信息。不需要可注释或 `none`。注意不要泄露系统版本。 |
| `PrintMotd` | `PrintMotd no` | 是否打印 `/etc/motd`。仅影响登录提示，不影响安全。 |
| `Subsystem sftp` | `Subsystem sftp internal-sftp` | 定义 SFTP 子系统。`internal-sftp` 是内置实现，常用于配合 `ChrootDirectory` 做 SFTP 牢笼。 |
| `HostKey` | 默认即可 | 指定服务器主机密钥文件。一般不要删除或随意更换，否则客户端会报主机密钥变更。 |
| `Include` | `Include /etc/ssh/sshd_config.d/*.conf` | 加载额外配置文件。由于“首次值生效”，放在文件开头时 drop-in 配置优先于主文件后续同名项。 |

### 2.3 Match 块

`Match` 用于对特定用户、组、来源地址做差异化配置，例如只允许 alice 用密钥：

```ini
Match User alice
    PasswordAuthentication no
    AuthenticationMethods publickey
```

注意：`Match` 块内的配置会覆盖全局配置；块结束于下一个 `Match` 或文件末尾。修改后同样用 `sshd -t` 检查。

---

## 三、基于口令的 SSH 安全验证

目标：禁止 root 直接远程登录，只允许指定普通用户通过密码登录。普通用户登录后再用 `sudo` 提权。

编辑：

```bash
vim /etc/ssh/sshd_config
```

全局段加入或修改：

```ini
PermitRootLogin no
AllowUsers alice
PasswordAuthentication yes
```

检查并重启：

```bash
sshd -t
systemctl restart sshd
```

从另一台内网终端验证：

```bash
ssh alice@服务器IP
ssh root@服务器IP     # 应被拒绝
```

说明：

- `PermitRootLogin no` 禁止 root 直接 SSH，但不影响本地控制台登录、`su`、`sudo`。
- `AllowUsers alice` 表示只允许 alice 登录，其他普通用户也会被拒绝。若不想限制其他用户，可暂时不写 `AllowUsers`，只用防火墙限制来源。
- 基于口令的安全性取决于密码强度和失败次数限制；建议配合 `MaxAuthTries`、`LoginGraceTime`、防火墙和 Fail2ban 等。

---

## 四、基于密钥的 SSH 安全验证

### 4.1 服务端配置

```ini
PermitRootLogin no
AllowUsers alice
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication yes        # 过渡期保留，密钥验证成功后再改 no
KbdInteractiveAuthentication no
UsePAM yes
StrictModes yes
```

检查并重启：

```bash
sshd -t
systemctl restart sshd
```

### 4.2 客户端生成密钥并安装公钥

在**客户端**执行：

```bash
ssh-keygen -t ed25519 -a 100
# 或使用 RSA：
# ssh-keygen -t rsa -b 4096

ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@服务器IP
ssh -i ~/.ssh/id_ed25519 alice@服务器IP
```

如果不用 `ssh-copy-id`，手动复制公钥内容到服务器目标用户：

```bash
# 客户端查看公钥
cat ~/.ssh/id_ed25519.pub

# 服务器上以 alice 登录后追加
mkdir -p ~/.ssh
chmod 700 ~/.ssh
vim ~/.ssh/authorized_keys   # 粘贴公钥，一行一个
chmod 600 ~/.ssh/authorized_keys
chmod go-w ~
```

RHEL 系若启用 SELinux，修复家目录 SSH 上下文：

```bash
restorecon -Rv ~/.ssh
```

### 4.3 密钥稳定后关闭密码登录

确认密钥可以登录后，再改为：

```ini
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
AllowUsers alice
```

然后：

```bash
sshd -t
systemctl restart sshd
```

**不要先关闭密码再测试密钥。** 正确顺序是：保留密码登录 → 部署公钥 → 新终端验证密钥登录成功 → 再关闭密码 → 保留旧会话测试新连接。

---

## 五、完整配置示例

以下示例适合“只允许 alice 通过密钥登录，禁止 root 直接登录”的独立服务器。`PasswordAuthentication yes` 可先保留用于过渡，稳定后改 `no`。

```ini
# /etc/ssh/sshd_config
Include /etc/ssh/sshd_config.d/*.conf

Port 22
AddressFamily any
ListenAddress 0.0.0.0

SyslogFacility AUTH
LogLevel VERBOSE

LoginGraceTime 30
PermitRootLogin no
StrictModes yes
MaxAuthTries 3
MaxSessions 4
MaxStartups 10:30:60

PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication yes
KbdInteractiveAuthentication no
UsePAM yes
PermitEmptyPasswords no

AllowUsers alice

X11Forwarding no
AllowTcpForwarding no
GatewayPorts no
PermitTunnel no
PermitUserEnvironment no

ClientAliveInterval 300
ClientAliveCountMax 2
UseDNS no

Subsystem sftp internal-sftp
```

过渡完成后可把：

```ini
PasswordAuthentication yes
```

改为：

```ini
PasswordAuthentication no
AuthenticationMethods publickey
```

对应客户端命令：

```bash
ssh-keygen -t ed25519 -a 100
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@服务器IP
ssh -i ~/.ssh/id_ed25519 alice@服务器IP
```

---

## 六、验证与排错

### 6.1 配置检查

```bash
sshd -t
sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|authorizedkeysfile'
```

`sshd -t` 无输出表示语法正确；`sshd -T` 显示最终生效值，可确认 `Include` 或 `Match` 是否覆盖了你的配置。

### 6.2 服务与端口

```bash
systemctl status sshd
ss -tlnp | grep :22
```

Ubuntu 服务名可能是 `ssh`。若改了端口，检查防火墙：

```bash
firewall-cmd --add-service=ssh --permanent
firewall-cmd --reload

# 改非标准端口时
firewall-cmd --add-port=2222/tcp --permanent
firewall-cmd --reload
```

RHEL 系改端口还要 SELinux：

```bash
semanage port -a -t ssh_port_t -p tcp 2222
```

### 6.3 密钥登录失败排查

客户端加 `-v`：

```bash
ssh -v -i ~/.ssh/id_ed25519 alice@服务器IP
```

重点看是否有 `Offering public key` 和 `Server accepts key`。服务端日志：

```bash
tail -f /var/log/secure          # RHEL 系
tail -f /var/log/auth.log        # Debian/Ubuntu
journalctl -u sshd -f
```

常见原因：

1. `~/.ssh` 权限不是 `700`，`authorized_keys` 不是 `600`。
2. 家目录对组或其他用户可写，`StrictModes yes` 会拒绝密钥。
3. 公钥粘贴不完整，或把私钥误放进 `authorized_keys`。
4. SELinux 上下文不正确，执行 `restorecon -Rv ~/.ssh`。
5. `AllowUsers` 未包含目标用户。
6. `PasswordAuthentication no` 后仍用密码测试，当然失败。
7. 修改端口后防火墙或 SELinux 未放行。

### 6.4 防止把自己锁在外面

- 修改前保留一个已登录 SSH 会话不要退出。
- 先 `sshd -t`，再重启。
- 另开终端测试新连接。
- 确认密钥登录成功后再关闭密码认证。
- 云服务器可保留控制台/VNC 作为兜底。