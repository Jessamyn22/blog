---
tags:
  - 上课
published: 2026-11-30
title: Linux日志分析
category: Linux安全加固
---
# Linux 日志分析

## 1. 先理解 Linux 日志的两套体系

Linux 日志分析的前提，是搞清楚日志“在哪里”以及“由谁产生”。现代 Linux 发行版通常**并行运行两套日志机制**，二者内容部分重叠，但互不替代。

### 1.1 rsyslog：传统文本日志

rsyslog 是 syslog 的现代实现，将日志以**纯文本**形式写入 `/var/log/` 目录下的文件。它的优势是“直接可读”，可以用 `grep`、`awk`、`sed` 等任何文本工具处理。每一行遵循大致固定的结构：

```
Dec 25 14:30:42 server01 sshd[1234]: Accepted password for user from 192.168.1.100 port 52890 ssh2
```

依次对应：**时间戳 → 主机名 → 程序名[PID] → 消息内容**。这种格式简单，但字段间用空格分隔，程序名中可能含有空格，需要在实际解析时注意。

rsyslog 的配置文件位于 `/etc/rsyslog.conf` 与 `/etc/rsyslog.d/*.conf`。规则由 **facility**（日志来源类别）和 **priority**（严重级别）共同决定日志写入哪个文件。常见 facility 包括 `auth`（认证）、`authpriv`（敏感认证，如 sudo）、`cron`、`kern`、`daemon`、`mail` 等；优先级从低到高为 `debug → info → notice → warning → err → crit → alert → emerg`。例如规则 `authpriv.* /var/log/secure` 表示所有 authpriv 类别的日志写入 `/var/log/secure`。

### 1.2 systemd-journald：结构化二进制日志

systemd 体系的发行版以 **journald** 作为主要日志守护进程。journal 以**二进制、索引化**的方式存储日志，不能直接用 `grep` 读取，必须通过 `journalctl` 访问。

journald 的核心优势不在于“存储格式”，而在于**每条日志条目都携带结构化字段**。除了消息文本本身，每一条 journal 条目还包含 `_PID`、`_UID`、`_COMM`（进程名）、`_EXE`（可执行文件路径）、`_CMDLINE`（完整命令行）、`_HOSTNAME`、`PRIORITY`、`UNIT` 等元数据。这意味着你可以用 `journalctl _COMM=sshd` 精确筛选出由 sshd 进程产生的所有日志，而不必依赖文本匹配的“碰运气”。

**两套体系的关系**：journald 通常也会将日志转发给 rsyslog，后者再写入 `/var/log/` 下的文本文件。因此，同一条事件可能同时出现在 journal 和文本日志中，但**并不保证完全一致**——取决于发行版和配置。分析时应根据场景选择，必要时两者都看。

### 1.3 发行版差异速查

| 用途 | Debian / Ubuntu | RHEL / CentOS / Rocky |
|---|---|---|
| 系统综合日志 | `/var/log/syslog` | `/var/log/messages` |
| 认证/安全日志 | `/var/log/auth.log` | `/var/log/secure` |
| 内核日志 | `/var/log/kern.log` | `/var/log/dmesg` / `journalctl -k` |

这一差异贯穿几乎所有分析场景，后文提到“认证日志”时，请根据你的发行版替换为对应路径。


## 2. 核心日志文件与用途

不必记住所有日志文件，但以下这些是绝大多数分析任务的起点。

### 2.1 系统与内核

`/var/log/syslog` 或 `/var/log/messages` 是系统的“总日志”，内核、服务、应用的消息大多会汇入这里。遇到“不知道问题出在哪”的情况，从这里开始是最稳妥的选择。

`/var/log/kern.log`（或 `journalctl -k`）只记录内核相关消息：硬件事件、驱动报错、OOM（内存耗尽）、内核崩溃（segfault/oops）等。系统意外重启、死机、硬件异常时，这是第一落点。

`/var/log/boot.log` 记录启动过程，排查“服务开机没起来”时有用。

### 2.2 认证与登录（安全分析的核心）

认证日志是安全分析的**第一优先级**。在 Debian/Ubuntu 上路径为 `/var/log/auth.log`，在 RHEL 系上为 `/var/log/secure`。它记录 SSH 登录成功与失败、`sudo` 提权、`su` 切换、PAM 认证事件、用户账户变更等。

与登录相关的还有几个**二进制日志**，必须用专用命令读取：

- `last` 读取 `/var/log/wtmp`：成功登录、注销、系统重启历史。
- `lastb` 读取 `/var/log/btmp`：失败登录尝试。
- `lastlog` 读取 `/var/log/lastlog`：每个用户最后一次登录的时间与来源。
- `who` / `w` 读取 `/var/log/utmp`：当前登录会话。

`~/.bash_history`、`~/.zsh_history` 等 shell 历史文件也是日志分析的重要补充，尤其在应急响应中用于还原攻击者的命令执行序列。需要注意这些文件**容易被攻击者清理或伪造**，不能单独作为唯一证据。

### 2.3 服务与应用日志

Web 服务器日志是另一高频分析对象。Nginx 的 `access.log` 记录每个请求的客户端 IP、URI、状态码、User-Agent；`error.log` 记录请求处理中的错误。Apache 对应 `/var/log/apache2/` 或 `/var/log/httpd/` 目录。数据库错误日志（如 `/var/log/mysql/error.log`）在排查连接失败、权限错误、崩溃时使用。

`/var/log/cron` 记录计划任务的执行情况，是发现**持久化机制**（攻击者写入恶意 cron）的关键日志源。

`/var/log/audit/audit.log` 由 auditd 产生，记录系统调用级别的审计事件（命令执行、文件访问、权限变更）。它**默认不一定启用**，但一旦启用，是取证价值最高的日志源之一，后文单独展开。


## 3. 分析工具链：从“看”到“算”

### 3.1 journalctl：journal 的原生接口

`journalctl` 是分析 systemd journal 的唯一正确方式。以下是最核心的选项组合：

```bash
# 最近 N 条
journalctl -n 100 --no-pager

# 实时跟随（类似 tail -f）
journalctl -f

# 按服务过滤
journalctl -u ssh.service --no-pager
journalctl -u nginx.service -b --no-pager   # 仅本次启动

# 按时间窗口（ISO 8601 是通用格式）
journalctl --since "2026-05-14 02:00:00" --until "2026-05-14 05:00:00" --no-pager

# 按优先级（err 及以上）
journalctl -p err --since "24 hours ago" --no-pager

# 仅内核消息
journalctl -k

# 查看启动记录列表与切换
journalctl --list-boots
journalctl -b -1          # 上一次启动
```

**`--no-pager` 在脚本化分析中是必须的**，否则 journalctl 会调用分页器，导致管道到 `grep`、`awk` 等工具时行为异常。

journald 的结构化字段过滤是其区别于文本工具的关键能力：

```bash
journalctl _COMM=sshd --no-pager
journalctl _UID=0 --since "1 hour ago" --no-pager
journalctl _PID=8421 --no-pager
journalctl _COMM=sshd -o json --no-pager | jq '.MESSAGE'
```

输出格式也可按需切换：`-o short-iso` 输出 ISO 时间戳，`-o json` 适合下游 JSON 解析。

### 3.2 文本三剑客：grep / awk / sed

对于 `/var/log/` 下的文本日志，`grep`、`awk`、`sed` 仍然是最直接、最灵活的工具，尤其在需要做**计数、排序、去重、字段提取**时，组合使用往往比 journalctl 更顺手。

**grep** 负责“筛选行”。常用变体：

```bash
grep -i "error" /var/log/syslog               # 忽略大小写
grep -E "error|warning|critical" /var/log/syslog   # 多关键词
grep -n "Failed password" /var/log/auth.log   # 显示行号
grep -C 3 -i "error" /var/log/app.log         # 显示前后 3 行上下文
zgrep "keyword" /var/log/syslog.*.gz          # 直接搜索压缩日志
```

**awk** 负责“按字段处理与统计”。日志行天然以空格分隔，`awk` 的 `$1`、`$2` 等直接对应字段。几个高频范式：

```bash
# 统计错误计数
awk '/error/ {count++} END {print count}' /var/log/syslog

# 提取 IP 并做频次排序（SSH 失败登录来源统计）
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head

# 提取时间字段做按分钟聚合
grep "Failed password" /var/log/auth.log | awk '{print $1,$2,$3}' | cut -d: -f1,2 | sort | uniq -c
```

**sed** 用于按行号或模式提取区间，例如提取某个时间窗口内的日志：

```bash
sed -n '/Dec 6 10:00:00/,/Dec 6 11:00:00/p' /var/log/syslog
```

日志分析的经验法则是：**先用 `grep` 缩小范围，再用 `awk` 做统计或字段提取**。不要一上来就试图用一条复杂管道解决所有问题。

### 3.3 登录专用命令

```bash
last -a | head                 # 最近成功登录（含来源 IP）
lastb | head                   # 最近失败登录
lastlog                        # 每个用户的最后登录记录
who                            # 当前登录用户
w                              # 当前登录用户 + 正在执行的命令
faillog                        # 失败登录统计（基于 /var/log/faillog）
```

`w` 输出的 `WHAT` 列显示用户当前正在执行的命令，在怀疑“有人正在线上操作”时是快速判断依据。

### 3.4 auditd：命令级审计

当需要回答“**谁在什么时间执行了什么命令、访问了什么文件**”时，auth.log 和 shell history 可能不够。auditd 在内核层面记录系统调用，提供命令执行（`execve`）、文件访问、权限变更等事件，写入 `/var/log/audit/audit.log`。

auditd 默认不一定安装或启用。启用后，主要查询工具是 `ausearch` 和 `aureport`：

```bash
# 查看今天的审计事件
ausearch -ts today

# 按时间范围
ausearch -ts 2026-01-15 09:00:00 -te 2026-01-15 17:00:00

# 按事件类型
ausearch -m USER_CMD,USER_AUTH
ausearch -m avc                              # SELinux 拒绝事件

# 按文件路径（敏感文件访问）
ausearch -f /etc/passwd
ausearch -f /etc/shadow

# 汇总报告
aureport -x -i                                # 可执行文件报告
aureport -u -i                                # 用户活动报告
aureport --file                               # 文件访问报告
aureport --process                            # 进程创建报告
```

auditd 的详细规则配置（`/etc/audit/rules.d/`）超出了本文范围，但需要知道：**如果安全分析场景涉及提权、后门文件写入、敏感命令执行，auditd 日志的粒度远高于 auth.log 和 syslog**。


## 4. 安全分析：从日志中识别异常

日志分析在安全侧的目标不是“读完所有日志”，而是**在正确的日志源中寻找正确的信号**。以下按常见攻击/异常类型组织。

### 4.1 SSH 暴力破解

**信号**：短时间内大量 `Failed password`，来自同一或相邻 IP，随后可能出现 `Accepted` 成功登录。

```bash
# 失败登录总览
grep "Failed password" /var/log/auth.log | tail -n 50

# 按来源 IP 统计失败次数（降序）
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head

# 失败后是否有成功（同一 IP）
grep -E "Failed password|Accepted" /var/log/auth.log | grep "1.2.3.4"

# journal 方式
journalctl -u ssh.service --since "24 hours ago" --no-pager
```

如果确认暴力破解正在发生，除了分析日志，应立即考虑 `fail2ban` 自动封禁或防火墙层面的临时限制。

### 4.2 提权与可疑 sudo

**信号**：非运维/管理账号出现 `sudo` 到 root 的记录；`su` 切换到 root 的行为不符合该账号的正常模式。

```bash
# 所有 sudo 调用
grep "sudo:" /var/log/auth.log

# 筛选“非预期用户执行 USER=root”
grep "sudo:" /var/log/auth.log | grep "USER=root" | grep -v "deploy\|ops\|admin"

# journal 方式查看 ssh 与 sudo
journalctl -u ssh.service --since today --no-pager
```

### 4.3 Web 攻击迹象

Web 日志的分析重点在 `access.log`。高频 404 可能意味着目录扫描；请求 URI 中包含 `select`、`union`、`insert` 等关键字可能提示 SQL 注入探测；异常 User-Agent 也是常见信号。

```bash
# 404 路径频次排行（目录扫描痕迹）
grep " 404 " /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -nr | head -30

# SQL 注入特征粗筛
grep -iE "select|union|insert" /var/log/nginx/access.log | tail -n 30
```

### 4.4 持久化与后门

**Cron 持久化**：检查 `/var/log/cron`（或 `journalctl -u cron`），关注新增的、命名随机或路径可疑（`/tmp/`、`/var/tmp/`、`/dev/shm/`）的计划任务。

**SSH 后门密钥**：auth.log 本身不记录 `authorized_keys` 的写入，但如果开启了 auditd，可以用 `ausearch -f /root/.ssh/authorized_keys` 追踪。在没有 auditd 时，检查文件的修改时间（`stat`）与 auth.log 中的登录时间线是否吻合，是辅助判断手段。

**账户后门**：auth.log 中出现的 `useradd`、`groupadd`、`passwd` 等事件值得关注，尤其是非运维时段或由非预期用户发起的操作。

### 4.5 内核异常与资源耗尽

`kern.log` 或 `journalctl -k` 中的 `OOM`、`segfault`、`oops` 是系统不稳定或被利用的强信号。OOM 通常指向内存泄漏或资源滥用；segfault/oops 可能意味着内核漏洞利用或恶意模块加载。

```bash
journalctl -k --since "24 hours ago" --no-pager | grep -iE "oom|segfault|oops"
```

### 4.6 时间线构建（取证视角）

当事件涉及多个日志源时，单纯的“在某个文件里找关键字”不足以还原全貌。需要将 auth.log、syslog、kern.log、audit.log、shell history 中的时间戳对齐，按时间顺序排列事件。

一个实用的起点是**确定入侵时间窗口**：先用 `last` / `lastb` / `journalctl --list-boots` 锁定异常登录或重启的时间边界，再在该窗口内跨日志源提取事件。

```bash
# 列出所有启动记录，定位异常重启
journalctl --list-boots

# 在某个时间窗口内跨来源提取（示例：auth + syslog + kern）
journalctl --since "2026-05-14 02:00" --until "2026-05-14 06:00" \
  -u ssh.service -u systemd-logind --no-pager
```

构建时间线时需要注意一个**经典陷阱**：rsyslog 文本日志的时间戳默认**不包含年份和时区**（`May 14 02:47:11`），跨年或跨时区分析时必须结合系统时区、日志文件的轮转时间以及 journal 中的 ISO 时间戳来校正。


## 5. 日志管理与治理

日志分析不只发生在“出事的时候”。平时的日志治理决定了出事时**有没有日志可看、日志是否可信**。

### 5.1 logrotate：防止日志撑爆磁盘

`logrotate` 负责按时间或大小切割、压缩、删除旧日志。全局配置在 `/etc/logrotate.conf`，服务级配置在 `/etc/logrotate.d/`。一个典型的配置块：

```
/var/log/syslog {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 640 root adm
}
```

含义：每天轮转，保留 7 份旧日志，压缩旧文件（`delaycompress` 推迟一轮再压缩），日志缺失不报错，空文件不轮转，新文件权限 `640`、属主 `root:adm`。没有合理的 logrotate 策略，`/var/log` 可能在很短时间内占满分区，导致系统服务异常，同时也会缩短日志的实际可回溯窗口。

### 5.2 journald 的持久化与容量控制

默认情况下，部分发行版的 journal 只保存在内存中（`/run/log/journal`），**重启即丢失**。如果需要重启后仍能查询历史日志，必须创建持久化目录：

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

持久化后，用以下命令查看和控制磁盘占用：

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=500M      # 缩减到 500M
sudo journalctl --vacuum-time=2weeks    # 保留最近两周
```

容量策略决定了日志的**保留窗口**，而保留窗口直接决定了事后分析能回溯多远。攻击者在主机上停留时间越长，越可能把早期的 journal 条目“挤出去”。

### 5.3 远程日志转发（集中化前提）

单机日志的天然弱点是：**攻击者取得 root 后可以清除或篡改日志**。将关键日志实时转发到远程 syslog 服务器或 SIEM，是保留可信副本的基本手段。rsyslog 的最小转发配置示例：

```
auth,authpriv.* @192.0.2.10:514
```

`@` 表示 UDP，`@@` 表示 TCP。在生产环境中应优先使用 TCP 并配合 TLS，避免日志在网络中被丢弃或篡改。


## 6. 工具选型：从单机到平台

工具没有绝对的“最好”，取决于规模和场景。

| 场景 | 推荐工具 | 说明 |
|---|---|---|
| 单机快速排查、应急响应 | `journalctl`、`grep/awk/sed`、`tail -f`、`lnav` | 零依赖、低开销、直接可用 |
| Web 访问日志分析 | GoAccess | 终端/HTML 实时报表，上手快 |
| 中小团队集中化 | Graylog | 开箱即用，部署运维相对简单 |
| 复杂查询与可视化 | ELK Stack（Elasticsearch + Logstash + Kibana） | 功能最全、生态成熟，资源与调优门槛较高 |
| 云原生 / 成本敏感 | Grafana Loki | 标签索引，存储成本低，与 Grafana 深度集成 |
| 企业级安全合规 | Splunk | 商业平台，搜索与安全分析能力强，成本较高 |

ELK 与 Splunk 的核心差异在于：Elasticsearch 是开源（Apache 2.0 / Elastic License）的分布式搜索与分析引擎，适合需要高度定制和可扩展性的场景；Splunk 是商业闭源平台，开箱即用的体验更好，安全分析与事件关联能力成熟，但成本结构显著更高。

对于**学习阶段**，建议先把 `journalctl` + `grep/awk/sed` 的组合用熟。这两项能力在单机场景下覆盖了绝大多数分析任务，也是理解集中化平台查询逻辑的基础。


## 7. 建议的实践路径

日志分析是**操作型技能**，阅读本身不足以形成能力。建议按以下顺序在真实或实验环境中练习：

**第 1 周：熟悉日志布局与基本读取。** 在你的 Linux 系统上依次执行 `ls /var/log/`、`journalctl -n 50 --no-pager`、`tail -f /var/log/syslog`，知道每个文件大概在什么场景下有用。用 `grep -i error /var/log/syslog` 和 `journalctl -p err -b --no-pager` 各看一次输出。

**第 2 周：文本工具链。** 用 `grep + awk + sort + uniq` 完成两个练习：（1）统计 syslog 中 `error` 出现的次数；（2）从 auth.log 中提取失败登录的来源 IP 并做频次排序。理解“先筛选、再统计”的节奏。

**第 3 周：认证与安全。** 制造或模拟一次失败 SSH 登录（如故意输错密码），然后在 auth.log / secure 中用 `grep "Failed password"` 找到它，再用 `lastb` 交叉验证。尝试用 `journalctl _COMM=sshd` 从结构化字段角度查看同一事件。

**第 4 周：时间线练习。** 选一个时间窗口（例如“昨天 10:00 到 12:00”），从 auth.log、syslog、`journalctl -k` 三个来源分别提取事件，按时间排列，观察哪些信息只出现在一个来源中、哪些重叠。这是培养“跨源分析”直觉的有效方式。

**持续**：关注 `logrotate` 是否正常工作（`logrotate -d /etc/logrotate.conf` 可 dry-run 调试），检查 journal 的持久化与容量策略，确保你的分析窗口不会因为日志被过早清理而失效。


## 附录：高频命令速查卡

```bash
# ---- journalctl ----
journalctl -u ssh.service --since "24 hours ago" --no-pager
journalctl -p err -b --no-pager
journalctl --since "2026-05-14 02:00" --until "2026-05-14 05:00" --no-pager
journalctl _COMM=sshd --no-pager
journalctl _UID=0 --since "1 hour ago" --no-pager
journalctl -k --no-pager
journalctl --disk-usage
journalctl --vacuum-size=500M

# ---- 认证 / 登录 ----
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head
grep "Accepted" /var/log/auth.log
grep "sudo:" /var/log/auth.log
last -a | head
lastb | head
lastlog
who
w

# ---- 系统 / 内核 / 服务 ----
tail -f /var/log/syslog
grep -Ei "error|fail|critical" /var/log/syslog
journalctl -k | grep -iE "oom|segfault|oops"
grep " 404 " /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -nr | head
zgrep "keyword" /var/log/syslog.*.gz

# ---- auditd ----
ausearch -ts today
ausearch -m USER_CMD,USER_AUTH
ausearch -f /etc/passwd
aureport -x -i
aureport -u -i

# ---- logrotate ----
logrotate -d /etc/logrotate.conf      # dry-run 调试
logrotate -vf /etc/logrotate.d/syslog # 强制执行
```