---
title: SSH-Keygen
tags:
  - 上课
published: 2026-12-14
category: Linux安全加固
---
# SSH-KeyGen

## 步骤 1：在客户端生成密钥对

在**客户端**（你日常操作的那台机器）上执行，而不是服务器。

```bash
ssh-keygen
```

执行后会依次出现三个交互提示，这正是 `ssh-keygen` 默认行为的核心：

| 提示 | 含义 | 输入建议 |
|---|---|---|
| `Enter file in which to save the key` | 私钥保存路径，默认 `~/.ssh/id_rsa` | **直接回车**使用默认路径。若自定义文件名，后续 `ssh-copy-id` 和 `ssh` 都需要显式指定密钥文件 |
| `Enter passphrase` | 私钥的**密码短语**（passphrase） | **需要输入非空值**。你的实验要求最后登录时“需输入密钥 passphrase”，因此这里不能留空 |
| `Enter same passphrase again` | 再次输入确认 | 与上一步一致 |

**关键理解：**

- **passphrase 保护的是客户端磁盘上的私钥文件本身**。它不参与服务器端的认证校验，服务器只校验“你是否持有对应私钥”。但私钥在磁盘上是加密存储的，每次使用前需要解密，所以登录时会提示输入 passphrase。
- **passphrase 留空意味着任何拿到私钥文件的人都能直接使用**，不需要任何秘密。你的实验明确要求输入 passphrase，因此第一步应设置非空值。
- 生成完成后会得到两个文件：`~/.ssh/id_rsa`（私钥，**绝不外传**）和 `~/.ssh/id_rsa.pub`（公钥，需要分发的就是它）。

如果希望指定现代密钥类型，可以改用 `ssh-keygen -t ed25519`；不加 `-t` 时默认生成 RSA 密钥，同样能满足本实验要求。


## 步骤 2：用 `ssh-copy-id` 分发公钥

```bash
ssh-copy-id student01@<服务器IP>
```

`ssh-copy-id` 做三件事：

1. 登录远程服务器（此时使用 `student01` 的**登录密码**）；
2. 在服务器上 `student01` 的家目录下**自动创建 `~/.ssh` 目录和 `authorized_keys` 文件**（如果它们尚不存在）；
3. 把客户端公钥**追加**到 `~/.ssh/authorized_keys` 中。

如果密钥不是默认文件名，需要显式指定：

```bash
ssh-copy-id -i ~/.ssh/<你的公钥文件>.pub student01@<服务器IP>
```

**注意：** `ssh-copy-id` 虽然会自动创建目录和文件，但**不会总是把权限设到最严格的值**。这就是下一步必须手动检查的原因。


## 步骤 3：检查并修正服务器端权限

以 `student01` 身份登录服务器（此时仍可用密码），或在服务器本地执行：

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

期望结果：

| 路径 | 权限 | 数字表示 |
|---|---|---|
| `~/.ssh` | `drwx------` | **700** |
| `~/.ssh/authorized_keys` | `-rw-------` | **600** |

不符合则修正：

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**还有一个容易漏掉的权限：家目录本身不能对组或其他用户可写。** `sshd` 默认开启 `StrictModes`，如果 `~` 的权限是 `drwxrwxr-x`（组可写），即使 `.ssh` 是 700，密钥认证也可能被拒绝，日志中会出现 `Authentication refused: bad ownership or modes`。检查：

```bash
ls -ld ~
```

如果组或其他用户有写权限，去掉写位：

```bash
chmod g-w,o-w ~
```

RHEL/CentOS 系如果启用了 SELinux，还需修复 SSH 相关上下文：

```bash
restorecon -Rv ~/.ssh
```


## 步骤 4：修改 `sshd_config` 完成密钥认证加固

编辑 **服务器**上的 `/etc/ssh/sshd_config`（需要 `sudo` 或 root）：

```bash
sudo vim /etc/ssh/sshd_config
```

确保以下两项处于指定状态。如果文件中已有被注释的默认行，**修改对应行，不要在文件末尾重复添加**——`sshd_config` 中同一关键字通常首次出现的值生效，重复项可能导致实际生效值与你看到的不一致。

```ini
PubkeyAuthentication yes          # 启用公钥认证，这是密钥登录的总开关
PasswordAuthentication no         # 禁用口令（密码）认证
```

如果所在发行版（如部分 Debian/Ubuntu）的 `sshd_config` 开头有 `Include /etc/ssh/sshd_config.d/*.conf`，并且 drop-in 文件中已设置了这两项，**主文件后面的修改可能不生效**。用最终生效配置确认：

```bash
sudo sshd -T | grep -E 'pubkeyauthentication|passwordauthentication'
```

期望输出：

```text
pubkeyauthentication yes
passwordauthentication no
```

**在本实验场景下**，你已经在步骤 3 确认了密钥可用，因此直接改这两项是合理的。但在生产环境中，正确顺序永远是：**先在另一个终端验证密钥能登录，再关闭密码认证**，并且不要关闭当前已连接的会话。


## 步骤 5：重启 sshd 服务

```bash
sudo systemctl restart sshd
```

Ubuntu/Debian 上服务名可能是 `ssh`：

```bash
sudo systemctl restart ssh
```

重启后当前已建立的会话通常不会断开，但新连接会按新配置处理。


## 步骤 6：在客户端用密钥登录，验证效果

从客户端发起全新连接：

```bash
ssh student01@<服务器IP>
```

**预期看到的行为：**

1. 服务器**不再提示输入 `student01` 的登录密码**。
2. 客户端会提示输入 `Enter passphrase for key '/home/<客户端用户>/.ssh/id_rsa':`，这是解密**客户端本地私钥**所需的 passphrase，与服务器上的账户密码无关。
3. 输入正确的 passphrase 后，登录成功。

**验证“口令认证确实已关闭”：** 可以尝试显式强制使用密码认证：

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password student01@<服务器IP>
```

如果配置生效，服务器应拒绝密码认证，无法登录。


### 如果登录失败

客户端加 `-v` 观察握手：

```bash
ssh -v student01@<服务器IP>
```

重点看是否出现 `Offering public key` 以及服务器是否接受。服务端排查日志：

```bash
sudo tail -f /var/log/secure      # RHEL / CentOS
sudo tail -f /var/log/auth.log    # Debian / Ubuntu
```

常见原因按优先级排列：

1. **服务器端权限不对**：`.ssh` 不是 700、`authorized_keys` 不是 600，或家目录组可写。`sshd` 会直接拒绝密钥，即使公钥内容完全正确。
2. **`PasswordAuthentication no` 已生效，但密钥本身无法通过**，导致完全无法登录。这通常发生在步骤 4 之前没有在独立会话中验证密钥可用性。
3. **SELinux 上下文错误**（RHEL 系）：`restorecon -Rv ~/.ssh`。
4. **客户端私钥权限过宽**：私钥文件如果是组或其他用户可读，客户端会报 `UNPROTECTED PRIVATE KEY FILE!` 并拒绝使用，修正为 `chmod 600 ~/.ssh/id_rsa`。
5. **公钥内容不完整**：`authorized_keys` 中一行必须是一条完整公钥；被折行或截断都会失效。


### 附：`ssh-keygen` 在本实验中的核心角色再梳理

| 环节 | `ssh-keygen` 做了什么 | 为什么重要 |
|---|---|---|
| **步骤 1** | 生成一对数学上关联的密钥：私钥留在客户端，公钥可公开 | 私钥是“你是谁”的唯一证明；公钥是服务器用来验证你的依据 |
| **passphrase** | 用密码短语加密客户端磁盘上的私钥文件 | 私钥文件即使被复制，不知道 passphrase 也无法使用；这是步骤 6 中“需输入 passphrase”的来源 |
| **步骤 2 分发** | 分发的始终是 `.pub` 文件，不是私钥 | 把私钥复制到服务器是错误做法；服务器只需要公钥 |
| **步骤 6 登录** | 客户端用私钥对服务器发来的挑战进行签名；服务器用 `authorized_keys` 中的公钥验证签名 | 私钥**从不离开客户端**，passphrase 只在本地解密私钥时使用 |