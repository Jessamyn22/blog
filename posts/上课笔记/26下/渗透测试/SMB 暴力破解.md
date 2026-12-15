---
title: SMB 暴力破解
tags:
  - 上课
published: 2026-12-15
category: 渗透测试
---

**SMB 暴力破解复习笔记**

**一句话记忆**：SMB 爆破的本质是**用字典撞 Windows/Samba 的认证接口**。与 Web 表单爆破不同，SMB 是**无状态、无 CSRF Token、无浏览器同源策略**的纯协议认证——工具直接向 **445/tcp**（或 139/tcp）发认证请求，**成功登录的标志是服务端返回有效的会话建立响应**，而不是 HTTP 302 或页面长度变化。核心风险不在技术难度，而在于**极易触发账号锁定**。


### 一、端口与服务基础

SMB 涉及两个端口，爆破时优先指向 **445/tcp**。

| 端口 | 协议 | 说明 |
|---|---|---|
| **445/tcp** | **SMB over TCP/IP** | 现代 SMB 的直接承载端口，**爆破首选**，成功率高于 139 |
| **139/tcp** | SMB over NetBIOS | 通过 NetBIOS 会话服务承载 SMB，较旧 |
| **UDP/443** | SMB over QUIC | SMB 3.1.1 的另一种传输方式，**TCP 445 关闭时不代表 SMB 不存在** |

爆破前应先确认 445 是否开放，以及目标是否接受 **SMBv1**（部分工具依赖 SMBv1 认证路径）。


### 二、主流工具与命令

#### Hydra（最常用，参数简洁）

Hydra 的 SMB 模块**默认先尝试 445，失败后再回退到 139**，无需手动指定端口。

```bash
# 用户名+密码双字典
hydra -L users.txt -P passwords.txt <IP> -V -f smb

# 单用户 + 密码字典
hydra -l administrator -P /usr/share/wordlists/rockyou.txt -t 16 -vV -o result.txt -f <IP> smb
```

**关键参数**：`-f` 找到第一组有效凭据即停止；`-t` 控制并发（**爆破 SMB 建议从 `-t 1` 或低线程起步**）；`-V` 显示每次尝试；`-o` 输出到文件。

#### Medusa（并行爆破框架）

Medusa 的 SMB 模块名是 **`smbnt`**（不是 `smb`），这是常见的易错点。

```bash
medusa -h <IP> -U users.txt -P passwords.txt -M smbnt
```

`-t` 控制线程，`-O` 输出结果文件，`-v 6` 提高日志详细度。

#### Metasploit：`auxiliary/scanner/smb/smb_login`

MSF 的 SMB 爆破模块是**辅助模块（auxiliary）**，不是 exploit，**不会直接给出 shell**，除非显式开启 `CreateSession`。

```text
use auxiliary/scanner/smb/smb_login
set RHOSTS <IP>
set USER_FILE users.txt
set PASS_FILE passwords.txt
set SMBUser administrator        # 单用户时可选
set SMBPass password             # 单密码时可选
set SMBDomain .                  # 域环境需设置
run
```

**关键选项**：

| 选项 | 作用 |
|---|---|
| **`ABORT_ON_LOCKOUT`** | 检测到账号锁定时**中止**，**强烈建议设为 `true`** |
| **`BRUTEFORCE_SPEED`** | 速度 0–5，**建议调低**以规避锁定和告警 |
| **`STOP_ON_SUCCESS`** | 找到有效凭据即停止 |
| **`CreateSession`** | **仅在需要交互式会话时开启**；纯爆破不设 |
| **`ANONYMOUS_LOGIN`** | 测试**空会话/匿名登录**，爆破前可先试 |
| **`THREADS`** | 并发线程，**默认 1**，爆破 SMB 不宜高 |

#### Nmap：`smb-brute` NSE 脚本

```bash
nmap --script smb-brute -p 445 <IP>
```

该脚本的设计目标之一是**尽量规避账号锁定**：它会先尝试获取有效用户名列表并逐一验证，而不是盲目穷举，**避免对不存在或已锁定的账号反复尝试**。适合在不确定用户名是否存在时作为**低噪声探测**使用。

#### CrackMapExec / NetExec（内网批量场景）

```bash
crackmapexec smb <IP> -u users.txt -p passwords.txt
```

适合**内网横向**场景：一次认证成功后，同一凭据可快速复用到其他主机。CrackMapExec 的 SMB 爆破**同样会迅速产生大量失败认证**，触发 SIEM 或锁定规则。

#### Fscan（内网综合扫描，一键化）

Fscan 内置 **SMB 服务爆破**能力，适合在**已获得内网入口、需要快速覆盖多主机**时使用，但噪声和锁定风险更高，需谨慎控制。


### 三、结果判断：SMB 爆破“成功”长什么样

SMB 没有 HTTP 那种“页面长度变化”的直观信号。不同工具的**成功指示**如下：

- **Hydra**：输出中标注 `[445][smb] host: <IP> login: <user> password: <pass>`，即表示该组合有效。
- **Medusa**：输出 `ACCOUNT FOUND: [smbnt] Host: <IP> User: <user> Password: <pass> [SUCCESS]`。
- **MSF `smb_login`**：输出中标注 **`[+] <IP>:445 - <user>:<pass> - Success`**；若 `CreateSession=true`，成功后会尝试建立交互式会话。
- **Nmap `smb-brute`**：在脚本输出中列出发现的 `username:password` 对。

**辅助验证**：拿到凭据后，可用 `crackmapexec smb <IP> -u <user> -p <pass>` 确认，返回 **`[+]`** 即有效。如果返回 `[-]` 或 `STATUS_LOGON_FAILURE`，则凭据无效或账号已被锁定。


### 四、防御与检测（考试高频）

**账号锁定是 SMB 爆破最大的“天然防线”**，也是攻击者最需要规避的障碍。

**检测侧**：

- **Windows 安全日志**：关注 **Event ID 4625**（登录失败），**LogonType = 3** 对应**网络登录（SMB）** 。短时间内来自**同一源 IP、使用不同用户名/密码对**的大量 4625，是 SMB 爆破的强特征。
- **Samba 日志**：`/var/log/samba/log.smbd` 中异常的 `SESSION SETUP` 失败记录可用于审计。
- **网络层**：对 445 端口的**高频、短间隔认证请求**做阈值告警。

**防御侧**：

- **账号锁定策略**：设置合理的锁定阈值，使暴力尝试在到达有效密码前就触发锁定。
- **强密码 + 密码喷洒检测**：监控“**一个密码尝试多个用户名**”的喷洒模式，这与“一个用户试多个密码”的暴力模式在日志上形态不同。
- **网络隔离**：SMB 不应暴露在不可信网络；内部也应按最小权限限制 445 的访问源。
- **禁用 SMBv1**：减少旧认证路径的可利用面；启用 **SMB signing** 可增加中继攻击门槛，但不能阻止爆破本身。
- **空会话/匿名登录关闭**：爆破前攻击者常先测试空会话，关闭匿名访问可减少信息泄露。


### 五、考前速记卡片

> **SMB 爆破 = 用字典撞 445/tcp 的认证接口。无 CSRF、无页面长度信号，成功标志是服务端返回有效会话建立。**
>
> - 端口：**445 优先**，139 回退；**UDP/443 的 SMB over QUIC 不能忽略**
> - **Hydra**：`hydra -L users.txt -P passwords.txt <IP> -f smb`，**默认先 445 后 139**
> - **Medusa**：模块名 **`smbnt`**（不是 `smb`），易错
> - **MSF**：`auxiliary/scanner/smb/smb_login`，**是辅助模块，不自动给 shell**；`ABORT_ON_LOCKOUT=true` + 低 `BRUTEFORCE_SPEED` 防锁定
> - **Nmap**：`--script smb-brute -p 445`，设计上规避锁定，适合低噪声探测
> - 成功标志：Hydra `login:... password:...`；MSF `[+] ... Success`；Medusa `ACCOUNT FOUND`
> - **最大风险**：**账号锁定**；检测看 **Windows 4625 + LogonType=3 + 单源 IP 多用户名/密码对**
> - 防御：**锁定策略 + 强密码 + 限制 445 暴露 + 关空会话 + 禁 SMBv1**
> - 易错：SMB 爆破**不是**“找到一个 302 跳转”这么简单；**MSF `smb_login` 默认不建立会话**，`CreateSession` 才开启；**Medusa 的 SMB 模块是 `smbnt`**。