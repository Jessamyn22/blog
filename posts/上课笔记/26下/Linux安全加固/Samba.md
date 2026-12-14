---
title: Samba服务
published: 2026-12-14
tags:
  - 上课
category: Linux安全加固
---
# Samba 服务使用文档

Samba 的核心配置全部集中在 `/etc/samba/smb.conf` 一个文件中。理解这个文件的段结构与关键参数的作用，是掌握 Samba 的捷径。下面从安装、配置文件语法开始，逐项拆解 `[global]` 段与共享段中的核心参数，并给出可运行的完整配置实例与排错方法。


## 一、安装与基础操作

不同发行版包名略有差异，但核心组件一致。

**RHEL / Rocky / AlmaLinux**
```bash
dnf -y install samba samba-client samba-common
```

**Ubuntu / Debian**
```bash
apt update && apt install samba samba-common-bin
```

安装后的关键命令：

| 命令 | 作用 |
|---|---|
| `testparm` | 检查 `smb.conf` 语法，**每次修改配置后应先运行** |
| `systemctl enable --now smb nmb` | 启动并设置开机自启（`smb` 提供文件共享，`nmb` 提供 NetBIOS 名称解析） |
| `smbpasswd -a <用户名>` | 将已存在的**系统用户**加入 Samba 密码数据库 |
| `smbclient -L //服务器IP -U 用户名` | 从 Linux 侧列出共享列表，验证服务端是否正常 |

Samba 的认证建立在 Linux 系统用户之上：**必须先有系统用户，再用 `smbpasswd -a` 为其设置独立的 Samba 密码**。仅创建系统用户而不执行 `smbpasswd -a`，该用户无法通过 Samba 认证。


## 二、smb.conf 的文件语法

`smb.conf` 的语法规则简单但需要留意几处细节：

- 文件由 **段** 和 **选项** 构成。段以 `[段名]` 开始，直到下一个段名结束；段内选项格式为 `参数名 = 参数值`。
- `#` 和 `;` 开头的行为注释，整行被忽略。
- 段名和参数名**不区分大小写**；参数值中的字符串保留原样大小写。
- 逻辑值可用 `yes/no`、`true/false`、`1/0`，不区分大小写。
- 只有**第一个等号**有意义；等号前后的空格被忽略。
- 行尾的 `\` 表示续行。

段分为三类：**`[global]`** 是全局设置段，其中定义的参数会作为其他共享段的默认值；**`[homes]`** 和 **`[printers]`** 是特殊段；其余所有 `[名称]` 段都是普通的自定义共享段，段名即客户端看到的共享名。


## 三、[global] 段核心参数逐项详解

`[global]` 决定服务器的整体行为。以下参数按功能分组说明。

### 3.1 身份与网络标识

**`workgroup`**  
指定工作组名称。Windows 默认工作组为 `WORKGROUP`，若客户端与服务器不在同一工作组，Windows 的“网上邻居”可能无法发现服务器。不设置时默认为 `WORKGROUP`。

**`server string`**  
服务器的描述性注释，显示在 Windows 客户端查看共享时的“备注”列。仅作标识用途，不影响功能。

**`netbios name`**  
Samba 服务器在 NetBIOS 网络中使用的名称。不设置时默认取主机名（DNS 名称的第一段）。如果主机名超过 15 个字符或含有不符合 NetBIOS 规范的字符，需要显式指定。

**`interfaces`**  
限定 Samba 只在指定网卡/IP 上监听。例如 `interfaces = 127.0.0.1 192.168.1.100/24` 表示只在内网网卡和回环上提供服务。**如果服务器有多块网卡，而共享只需要暴露在内网，这个参数是必要的安全边界**；若监听所有网卡，可注释掉或写 `0.0.0.0`。配置了 `interfaces` 后，通常需要配合 `bind interfaces only = yes` 才能生效。

### 3.2 访问控制

**`hosts allow`**  
白名单机制，只允许指定 IP 或网段的客户端访问 Samba 服务。格式支持单个 IP、CIDR 网段，多个条目用空格分隔。例如 `hosts allow = 192.168.1.0/24` 仅放行该内网段。未匹配的客户端会被拒绝。与之对应的 `hosts deny` 是黑名单，两者可以配合使用，但**白名单优先于黑名单**。

### 3.3 安全模式与认证

**`security`**  
这是 `[global]` 中最重要的参数之一，决定客户端如何通过认证。

- **`security = user`**：**默认值，也是绝大多数独立文件服务器的正确选择**。客户端必须提供有效的用户名和密码才能访问受保护的共享。
- **`security = share`**：已废弃，现代 Samba 不再推荐。其“无密码共享”的需求应通过 `security = user` 配合 `map to guest` 来实现。
- **`security = ads`**：将 Samba 加入 Active Directory 域，使用域控制器进行认证。仅在需要域集成时使用。

**`map to guest`**  
与 `security = user` 配合使用，控制“认证失败的用户”如何处理。常用值 `Bad User`：当客户端提供的用户名不存在或密码错误时，将其**映射为 guest 账户**，从而允许其访问标记了 `guest ok = yes` 的共享。这是实现“混合环境”（既有需要密码的共享，又有匿名共享）的推荐方式，不需要退回到已废弃的 `security = share`。

**`passdb backend`**  
指定 Samba 用户密码的存储后端。默认 `tdbsam`，将密码存储在 `private/passdb.tdb` 文件中，适用于独立服务器场景，通常不需要修改。

### 3.4 日志

**`log file`**  
指定日志文件路径。使用宏 `%m` 可以实现**每个客户端主机独立日志文件**，例如 `log file = /var/log/samba/log.%m`，排查特定客户端的连接问题时非常有用。

**`max log size`**  
单个日志文件的最大大小，单位 KB。达到上限后自动轮转。设为 `0` 表示不限制；常规排错场景可设为 `1024`（1 MB）。

**`log level`**  
日志详细程度。`1` 为常规信息；排错时可临时提高到 `2` 或 `3`，但高等级会快速产生大量日志，问题定位后应调回 `1`。

### 3.5 其他常用全局参数

**`load printers`**  
是否加载打印机共享。纯文件共享服务器应设为 `no`，避免 Samba 尝试加载打印系统。

**`unix password sync`**  
设为 `yes` 时，Samba 密码变更会同步更新对应的 Linux 系统密码，减少两套密码不一致带来的维护负担。

**`server role`**  
现代 Samba 用此参数替代旧式的部分 `security` 语义。独立文件服务器写 `server role = standalone server` 即可。


## 四、共享段核心参数逐项详解

除 `[global]` 外，每一个 `[自定义名称]` 段定义一个共享资源。段名即客户端访问时看到的名称。

### 4.1 路径与可见性

**`path`**  
**必填参数**，指定共享对应的 Linux 文件系统目录的绝对路径。目录必须事先存在，Samba 不会自动创建。

**`comment`**  
共享的描述信息，显示在客户端浏览共享时的备注列，仅作标识用途。

**`browseable`**  
控制该共享是否出现在客户端的“网上邻居”或共享列表中。设为 `no` 时共享被隐藏，但**知道共享名的用户仍然可以通过 `\\服务器\共享名` 直接访问**，因此它不是访问控制手段，只是可见性开关。

### 4.2 读写控制

**`read only`**  
设为 `yes`（默认）时共享为只读；设为 `no` 时允许写入。注意，**Samba 层的“可写”只是必要条件，不是充分条件**：文件系统权限和 SELinux 仍可能阻止实际写入。

**`writable`** 与 **`writeable`**  
`read only` 的等效别名。`writable = yes` 与 `read only = no` 效果完全相同。

**`write list`**  
在共享整体只读（或可写）的基础上，额外指定**具有写权限的用户或组列表**。例如 `write list = @managers` 表示 managers 组成员可以写入，即使该共享的 `read only = yes`。`@` 前缀表示 Linux 组。这是实现“多数人只读、少数人可写”的常用手段。

### 4.3 访问授权

**`valid users`**  
**最直接的共享级访问控制参数**。只有列出的用户或组才能访问该共享，其他用户即使通过密码认证也会被拒绝。格式为逗号分隔的用户名或 `@组名`，例如 `valid users = testuser,@dev` 允许 `testuser` 用户和 `dev` 组成员访问。

**`guest ok`**  
设为 `yes` 时允许 guest 身份访问该共享，不需要密码。**这是一个高风险参数**：任何能到达服务器的客户端都可以访问该共享内容。仅在确定需要匿名访问的场景下使用，且不应与需要认证的共享混用。

### 4.4 权限继承与新建文件/目录的掩码

Samba 的权限是 **“配置文件授权” + “Linux 文件系统权限”两层管控**，两层的权限必须同时允许，操作才能成功。

**`create mask`**  
客户端通过 Samba 新建**文件**时施加的权限掩码，用八进制表示。例如 `create mask = 0664` 表示新文件权限为 `rw-rw-r--`（实际权限还会受客户端请求的权限和 umask 影响）。

**`directory mask`**  
客户端通过 Samba 新建**目录**时施加的权限掩码。例如 `directory mask = 0775` 表示新目录权限为 `rwxrwxr-x`。

**`force group`**  
强制将共享中新建文件和目录的**所属组**设为指定组。与 `create mask` / `directory mask` 配合，可以实现“同组成员创建的文件互相可读写”的协作目录效果。例如 `force group = @dev` 配合 `create mask = 0660`、`directory mask = 0770`，dev 组内成员创建的文件和目录对同组完全开放，对其他用户不可见。

**`inherit permissions`**  
设为 `yes` 时，共享中新建文件和目录的权限**从父目录继承**，而不是由 `create mask` / `directory mask` 硬性指定。在需要精细控制权限层次的场景中，它比单纯使用掩码更灵活。


## 五、完整配置实例

以下是一个兼顾**认证共享**与**组协作共享**的独立服务器配置，可直接参考修改。

```ini
[global]
    workgroup = WORKGROUP                          # 工作组名；Windows 客户端默认 WORKGROUP，同组才能在"网上邻居"发现本机
    security = user                                # 安全模式；user=客户端须提供有效用户名密码，独立文件服务器的标准选择
    load printers = yes                            # 加载打印机共享
    # hosts allow = 192.168.1.0/24                 # 客户端来源白名单；只放行指定 IP/网段，未匹配的客户端被拒绝，是网络层的安全边界

[demo]
    comment = Authenticated Share                  # 共享描述
    path = /srv/samba/demo                         # 共享目录绝对路径；目录必须事先存在，Samba 不会自动创建
    read only = no                                 # 允许写入
    valid users = @smbusers                        # 共享级访问控制；只有 smbusers 组成员能访问，@ 前缀表示 Linux 组
    create mask = 0664                             # 新建文件权限掩码；客户端新建文件为 rw-rw-r--，同组可写，其他只读
    directory mask = 0775                          # 新建目录权限掩码；客户端新建目录为 rwxrwxr-x，同组可写可进入

[team]
    comment = Team Collaboration Share             # 共享描述
    path = /srv/samba/team                         # 共享目录绝对路径；须事先存在并设置好属主和权限
    read only = yes                                # 共享整体只读；所有可访问用户默认只能读，写权限由 write list 单独放开
    valid users = @smbusers                        # 访问控制；smbusers 组成员可访问本共享，其他用户被拒绝
    write list = @teamlead                         # 写白名单；teamlead 组成员例外获得写权限，覆盖 read only=yes
    create mask = 0660                             # 新建文件权限掩码；新建文件为 rw-rw----，仅属主和属组可读写，其他用户无权限
    directory mask = 0770                          # 新建目录权限掩码；新建目录为 rwxrwx---，仅属主和属组可进入
    force group = @smbusers                        # 强制新建文件/目录的属组为 smbusers；配合 0660/0770 实现组内协作，@可省略
```

对应需要预先准备的操作：

```bash
# 1. 创建系统用户（Samba 用户必须基于系统用户）
useradd -M -s /sbin/nologin alice
useradd -M -s /sbin/nologin bob

# 2. 设置 Samba 密码
smbpasswd -a alice
smbpasswd -a bob

# 3. 创建 Linux 组并将用户加入
groupadd smbusers
groupadd teamlead
usermod -aG smbusers alice
usermod -aG smbusers bob
usermod -aG teamlead alice

# 4. 创建共享目录并设置文件系统权限
mkdir -p /srv/samba/demo /srv/samba/team
chown root:smbusers /srv/samba/demo
chmod 2775 /srv/samba/demo          # setgid 保证新建文件继承 smbusers 组
chown root:smbusers /srv/samba/team
chmod 2770 /srv/samba/team

# 5. 检查语法并重启服务
testparm
systemctl restart smb nmb
```

上述配置的行为：`[demo]` 允许 `smbusers` 组所有成员读写；`[team]` 整体只读，但 `teamlead` 组（alice）拥有写权限，`force group` 保证新建文件属于 `smbusers` 组，便于协作。


## 六、验证与常见问题排查

### 6.1 先做语法检查

每次修改 `/etc/samba/smb.conf` 后，**先运行 `testparm`**。输出 `Loaded services file OK.` 才说明语法无误。语法错误会导致 `smbd` 启动失败，日志中会提示具体行号。

### 6.2 防火墙与端口

Samba 依赖 **TCP 445**（SMB over TCP）和 **TCP 139**（NetBIOS session service），名称解析还可能用到 **UDP 137/138**。

- firewalld：`firewall-cmd --add-service=samba --permanent && firewall-cmd --reload`
- ufw：`ufw allow samba`

如果服务端本地能访问共享，但远程客户端超时，**优先检查防火墙是否放行了 Samba 相关端口**。

### 6.3 权限的双层排查

当客户端“能连上但无法写入”时，按顺序检查：

1. **smb.conf 层**：`read only` 是否为 `no`？当前用户是否在 `write list` 或 `valid users` 中？
2. **Linux 文件系统层**：`ls -ld /共享路径` 查看目标用户/组对目录是否具有写权限（`w`）和执行权限（`x`，进入目录所必需）。
3. **SELinux**（RHEL 系）：若未关闭 SELinux，需要为共享目录添加 Samba 上下文：`chcon -t samba_share_t /共享路径`。SELinux 拒绝通常表现为“权限被拒绝”，但文件系统权限看起来完全正确。

### 6.4 客户端协议兼容性

Windows 10 1709 之后，**SMB2/SMB3 的 guest 访问默认可能被禁用**，匿名共享在 Windows 客户端上可能无法打开，即使 Samba 端配置正确。对于认证共享，Windows 11 近期版本也在收紧 SMB 安全策略。若 Windows 客户端出现协议层面的连接失败，可在 `[global]` 中显式设定协议范围：

```ini
server min protocol = SMB2_02
server max protocol = SMB3_11
client min protocol = SMB2_02
client max protocol = SMB3_11
```

然后在客户端侧确认防火墙和 `nslookup` 名称解析正常。

### 6.5 日志定位

`log file = /var/log/samba/log.%m` 会为每个客户端生成独立日志。实时观察某个客户端的问题：

```bash
tail -f /var/log/samba/log.<客户端主机名或IP>
```

同时查看 `smbd` 和 `nmbd` 的服务状态：`systemctl status smbd nmbd`，确认两个服务均处于 `active (running)`。