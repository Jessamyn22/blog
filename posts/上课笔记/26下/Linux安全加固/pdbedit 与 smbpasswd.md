---
title: pdbedit 与 smbpasswd
published: 2026-12-14
tags:
  - 上课
category: Linux安全加固
---

Samba 的用户管理和共享配置需要两套工具配合完成：`pdbedit` 负责管理 Samba 自己的用户数据库（SAM database），`smb.conf` 负责定义哪些用户能访问哪些目录、以什么权限访问。两者之间的连接点是**Linux 系统用户**——Samba 不会凭空“创建”一个用户，它只为一个已存在的系统用户启用 SMB 认证能力。

下面以“为团队共享添加用户并控制访问”为主线，把 `pdbedit` 的常用操作嵌入到完整的 `smb.conf` 配置流程中。


## 前提：pdbedit 与 smbpasswd 的关系与选择

`pdbedit` 是 `smbpasswd` 的超集：`smbpasswd` 能做的，`pdbedit` 都能做，而且 `pdbedit` 额外支持**账户策略管理**和**后端导入/导出**。两者都要求对应的 POSIX 用户已经存在，**都不会替你执行 `useradd`**。

选择建议：

- **日常快速设密码**：`smbpasswd -a 用户` 更直接。
- **需要列表、详细审计、禁用/启用、查看或修改策略、迁移后端**：用 `pdbedit`。
- 注意一个细节：`pdbedit -a` **不会调用** `unix password sync` 脚本，只更新 Samba 自己的数据库；如果依赖系统密码同步，`smbpasswd -a` 在这方面更合适。


## pdbedit 常用命令速查

以下命令均需 **root 权限**（或 `sudo`）。

### 添加 Samba 用户

```bash
sudo pdbedit -a -u alice
```

`-a` 要求用 `-u` 指定用户名，随后交互式输入两遍 Samba 密码。**执行前必须已经用 `useradd alice` 创建了系统用户**，否则会报 `Username not found`。

### 列出用户

```bash
# 简洁列表：username:uid:全名
sudo pdbedit -L

# 详细列表：包含 SID、家目录、账户标志、密码时间等
sudo pdbedit -L -v

# 兼容 smbpasswd 格式，并显示密码哈希（谨慎使用）
sudo pdbedit -L -v -w
```

`-L` 适合日常确认“谁在 Samba 数据库里”；`-L -v` 在排查认证问题或审计账户状态时更有用。

### 修改用户属性

```bash
# 修改全名
sudo pdbedit -r -u alice -f "Alice Zhang"

# 修改家目录的网络路径（Windows 侧看到的路径，不是 Linux 本地路径）
sudo pdbedit -r -u alice -h "\\\\fileserver\\alice"
```

`-r` 用于修改已有账户，配合 `-f`、`-h`、`-D`、`-S`、`-p` 等属性选项使用。

### 禁用与启用账户

Samba 的“禁用”不是删除账户，而是设置账户控制标志。禁用标志为 **`D`**，恢复为常规可用状态则清除该标志。

```bash
# 禁用 alice 的 SMB 登录
sudo pdbedit -c "[D]" -u alice

# 重新启用（恢复为常规用户标志 U）
sudo pdbedit -c "[U]" -u alice
```

执行后用 `pdbedit -L -v alice` 查看 `Account Flags` 字段，确认 `D` 是否出现或消失。

### 删除 Samba 用户

```bash
sudo pdbedit -x -u alice
```

**这只会删除 Samba 数据库中的账户，不会删除 Linux 系统用户 `alice`**，也不会动 `alice` 的家目录和共享文件。

### 查看与修改账户策略

`pdbedit` 的独特能力之一是管理**域级账户策略**，例如密码最短长度、密码有效期、锁定阈值等。

```bash
# 查看当前策略
sudo pdbedit -P "min password length"
sudo pdbedit -P "password history"
sudo pdbedit -P "maximum password age"

# 修改策略：min password length 设为 8
sudo pdbedit -P "min password length" -C 8
```

`-P` 查看策略，`-C` 设置策略值。策略是全局性的，会影响该 Samba 服务器上的所有用户。


## 结合 smb.conf 的完整配置流程

沿用之前验证过的 `[demo]` 与 `[team]` 配置，把 `pdbedit` 插入到每个需要“添加用户”的环节。

### 步骤 1：创建系统用户和组

```bash
# 系统用户（Samba 用户必须先有系统账户）
sudo useradd -M -s /sbin/nologin alice
sudo useradd -M -s /sbin/nologin bob
sudo useradd -M -s /sbin/nologin carol

# 组
sudo groupadd smbusers
sudo groupadd teamlead

# 用户加入组
sudo usermod -aG smbusers alice
sudo usermod -aG smbusers bob
sudo usermod -aG smbusers carol
sudo usermod -aG teamlead alice
```

### 步骤 2：用 pdbedit 将系统用户加入 Samba 数据库

```bash
sudo pdbedit -a -u alice
sudo pdbedit -a -u bob
sudo pdbedit -a -u carol
```

为每个用户设置独立的 **Samba 密码**，与系统登录密码无关。完成后确认：

```bash
sudo pdbedit -L -v
```

应能看到 alice、bob、carol 三条记录，`Account Flags` 包含 `U`（常规用户）。

### 步骤 3：准备共享目录的文件系统权限

```bash
sudo mkdir -p /srv/samba/demo /srv/samba/team

# demo：smbusers 组可读写
sudo chown root:smbusers /srv/samba/demo
sudo chmod 2775 /srv/samba/demo

# team：smbusers 组可进入读取，teamlead 组可写
sudo chown root:smbusers /srv/samba/team
sudo chmod 2770 /srv/samba/team
```

`2775` 和 `2770` 中的首位 `2` 是 **setgid 位**，保证在该目录中新建的文件和子目录自动继承 `smbusers` 组，这对后续 `force group` 的协作逻辑至关重要。

### 步骤 4：smb.conf 中的共享定义

```ini
[demo]
    comment = Authenticated Share
    path = /srv/samba/demo
    read only = no
    valid users = @smbusers
    create mask = 0664
    directory mask = 0775

[team]
    comment = Team Collaboration Share
    path = /srv/samba/team
    read only = yes
    valid users = @smbusers
    write list = @teamlead
    create mask = 0660
    directory mask = 0770
    force group = smbusers
```

**`valid users` 与 `pdbedit` 的关系**：`pdbedit` 决定“谁拥有 Samba 凭据”，`valid users` 决定“谁被允许进入这个共享”。一个用户即使已通过 `pdbedit -a` 加入 Samba 数据库，如果不在 `@smbusers` 中，访问 `[demo]` 和 `[team]` 仍会被拒绝。两者的交集才是实际可访问的集合。

**`[team]` 的权限逻辑**：`read only = yes` 使 smbusers 组整体只读；`write list = @teamlead` 为 teamlead 组打开写权限。alice 同时在 `smbusers` 和 `teamlead` 中，因此对 `[team]` 可读可写；bob 和 carol 只在 `smbusers` 中，对 `[team]` 只读。

### 步骤 5：检查并重启

```bash
sudo testparm
sudo systemctl restart smb nmb
```

### 步骤 6：验证

从客户端：

```bash
# 列出共享
smbclient -L //服务器IP -U alice

# 以 alice 连接 demo，应可写入
smbclient //服务器IP/demo -U alice
smb: \> put /etc/hostname test.txt

# 以 bob 连接 team，应只读
smbclient //服务器IP/team -U bob
smb: \> put /etc/hostname test2.txt    # 应被拒绝

# 以 alice 连接 team，应可写
smbclient //服务器IP/team -U alice
smb: \> put /etc/hostname lead.txt     # 应成功
```

如果 alice 在 `[team]` 中写入成功，检查生成的文件属组：

```bash
ls -l /srv/samba/team/lead.txt
```

应显示属组为 `smbusers`，而不是 alice 的个人主组，这验证了 `force group` 与目录 setgid 位共同起了作用。


## 用 pdbedit 做运行时管控

配置完成后，`pdbedit` 还可以在不改动 `smb.conf` 的前提下调整账户状态。

**临时禁用某个用户的 SMB 访问**（例如 carol 暂时不需要使用共享，但保留账户和文件）：

```bash
sudo pdbedit -c "[D]" -u carol
```

carol 之后尝试登录 SMB 会被拒绝，但系统账户和 Samba 记录仍在。恢复时：

```bash
sudo pdbedit -c "[U]" -u carol
```

**查看某个用户的详细状态**：

```bash
sudo pdbedit -L -v carol
```

关注 `Account Flags` 是否含 `D`，以及密码最后设置时间等字段，用于判断账户是否被意外禁用或密码是否过期。


## 常见问题与排查要点

**`pdbedit -a` 报 “Username not found”**  
系统用户不存在。先 `useradd`，再 `pdbedit -a`。两者顺序不可颠倒。

**`pdbedit -L` 能看到用户，但客户端认证失败**  
Samba 密码与系统密码是两套密码。`pdbedit -a` 时设置的密码才是 SMB 登录密码。如果怀疑密码不一致，用 `smbpasswd 用户名`（不加 `-a`）重置 Samba 密码。

**用户已被 `pdbedit -a` 加入，但访问共享被拒绝**  
检查 `smb.conf` 中对应共享的 `valid users` 是否包含该用户或其所属组。`pdbedit` 只管认证资格，`valid users` 管共享级授权，两者必须同时满足。

**`pdbedit -x` 删除了 Samba 用户，但系统用户还在**  
这是预期行为。`pdbedit -x` 只清理 Samba 数据库记录，系统用户和文件权限不受影响。若需要彻底移除，再单独执行 `userdel`（注意家目录和共享数据）。

**修改策略后不生效**  
`pdbedit -P` 修改的是账户策略，部分策略（如密码有效期）只对**策略变更后新设置的密码**或下一次密码变更周期起作用，不会追溯已有密码。用 `pdbedit -L -v` 查看 `Password must change` 等字段确认实际状态。