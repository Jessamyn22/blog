---
published: 2026-12-15
title: Webacoo
tags:
  - 上课
category: 渗透测试
---
**Webacoo（Web Backdoor Cookie）复习笔记**

**一句话记忆**：Webacoo 不是漏洞，而是一款**后渗透阶段的隐蔽 Web 后门工具**——它把命令和回显都塞进 **HTTP Cookie 头**里，用 Base64 编码和分隔符包裹，不走 HTML 正文，因此传统基于正文特征的 WAF/IDS 很难直接命中。它只解决“**维持访问**”，不负责“**打进去**”。


### 一、工具档案（考试速查）

| 项目 | 内容 |
|---|---|
| **全称** | **Web Backdoor Cookie** |
| **性质** | **后渗透工具 / Web 后门脚本套件**，**不是**某个 CVE，**不是**漏洞利用程序 |
| **作者** | Anestis Bechtsoudis（@anestisb） |
| **安装 / 位置** | Kali 默认集成；源码 `git clone git://github.com/anestisb/WeBaCoo.git` |
| **通信载体** | **HTTP Cookie 头**（请求侧 Cookie 传命令，响应侧 Set-Cookie 传回显） |
| **核心参数** | `cm`：Base64 编码的 shell 命令；`cn`：服务器回传输出时使用的 Cookie 名称；`cp`：包裹编码输出的分隔符 |
| **两种模式** | **Generation（-g）** ：生成 PHP 后门；**Terminal（-t）** ：连接已植入的后门，获得类终端交互 |
| **默认 Cookie 名** | `M-cookie`（可通过 `-c` 修改） |
| **默认 HTTP 方法** | GET（可通过 `-m` 修改） |
| **可替换 PHP 函数** | `system`（默认，1）、`shell_exec`（2）、`exec`（3）、`passthru`（4）、`popen`（5），通过 `-f` 指定 |
| **设计目标** | 躲避 AV、NIDS、IPS、网络防火墙、应用防火墙的检测 |
| **检测关键词** | 流量侧：`cm`、`cn`、`cp` 三个 Cookie 变量同时出现；静态侧：`$_COOKIE['cm']`、`base64_decode`、`system`、`ob_start`、`setcookie` 组合 |


### 二、原理：为什么“藏在 Cookie 里”就能躲检测

Webacoo 的核心思路不是加密强度，而是**把数据挪到检测设备通常不深度解析的位置**。

正常 Web 后门（如早期一句话木马）通常把命令放在 **POST 正文或 URL 参数**里，回显直接落在 **HTML 响应体**中，WAF 和内容检测设备会对这些位置做正则和语义匹配。Webacoo 反其道而行：

1. **命令走请求 Cookie**：客户端把 `ls` 之类的命令做 Base64 编码，塞进 Cookie `cm` 中；同时携带 `cn`（告诉服务器回显时用什么 Cookie 名）和 `cp`（回显分隔符）。
2. **回显走 Set-Cookie**：服务端 PHP 代码用 `ob_start()` 捕获命令输出，Base64 编码后，用 `cp` 作为头尾分隔符，通过 `setcookie($_COOKIE['cn'], ...)` 放进**响应头的 Set-Cookie** 返回给客户端，而不是输出到 HTML 正文。
3. **结果**：中间设备看到的只是一个“带 Cookie 的普通 HTTP 请求”和“带 Set-Cookie 的普通响应”，**没有明显的命令参数，也没有回显正文**。如果检测规则只盯正文和 URL，流量就会“看起来正常”地穿过。

**关键定性**：Webacoo 的隐蔽性来自**通信位置的选择 + 轻量编码**，不是强加密。它不提供认证口令（不同于 weevely 的密码保护），后门一旦被上传，任何知道 URL 的人都可以连接。因此它更适合在**已经拿到写入权限、且目标 Web 目录可访问**的后渗透场景中使用，而不是作为“打点”工具。


### 三、手动使用流程

**Step 1：生成后门文件**

```bash
webacoo -g -o shell.php
```

默认生成**混淆后的 PHP 后门**。如需指定 PHP 函数或生成原始代码：

```bash
webacoo -g -o shell.php -f 3      # 使用 exec
webacoo -g -o shell_raw.php -r    # 原始代码，不混淆
```

`-r` 生成的原始代码更容易被静态查杀，但便于阅读和理解；默认的混淆代码是为躲避静态特征设计的。

**Step 2：上传后门**

将生成的 `shell.php` 放到目标 Web 可访问目录（如 `/var/www/html/`）。这一步依赖前序漏洞（上传、文件包含、写权限等），Webacoo 自身不提供上传能力。

**Step 3：连接终端**

```bash
webacoo -t -u http://目标IP/shell.php
```

进入交互式伪终端后可直接执行 `whoami`、`id`、`ls` 等命令。退出用 `exit`。

**Step 4：单命令模式（可选）**

```bash
webacoo -t -u http://目标IP/shell.php -e "whoami"
```

适合只跑一条命令、不进入交互终端的场景。


### 四、检测与查杀要点

Webacoo 的检测价值在考试中往往比“怎么用”更常被问到，因为它直接对应“**为什么说它隐蔽**”和“**隐蔽在哪里被识破**”。

**流量侧（最可靠）**

抓包或 NIDS 日志中同时出现三个 Cookie 变量 **`cm`、`cn`、`cp`**，基本可以锁定 Webacoo。其中 `cm` 的值做 Base64 解码后应当是可执行命令，这是强特征。

**静态侧（文件查杀）**

Webacoo 默认生成的混淆代码本质上是 PHP 输出缓冲 + Cookie 处理逻辑，静态检测的关键组合包括：

- `$_COOKIE['cm']` 与 `base64_decode` 连用；
- `ob_start()` / `ob_get_contents()` / `ob_end_clean()` 出现在处理 Cookie 的代码路径中；
- `setcookie($_COOKIE['cn'], ...)` 这种“用用户输入决定 Cookie 名”的写法；
- `system` / `exec` / `shell_exec` / `passthru` / `popen` 之一与上述逻辑共存。

混淆模式会打散代码结构、增加无关函数，但**最终仍要调用这些敏感函数和 Cookie 读取**，所以基于语义的静态引擎（如河马、Shellpub）通常仍能识别。

**缓解**

- 在 WAF 中对**异常 Cookie 名和 Cookie 值中的高熵 Base64 字符串**做规则，不只检测正文；
- Web 目录写权限最小化，阻断后渗透阶段的文件落地；
- 定期做静态扫描，关注“Cookie 读取 + 命令执行 + 输出缓冲”共现的文件。


### 五、考前速记卡片

> **Webacoo = Web Backdoor Cookie，后渗透工具，不是漏洞，不是 CVE。**
>
> - 通信：**Cookie 传命令，Set-Cookie 传回显**，不走 HTML 正文
> - 三个核心参数：**`cm`（Base64 命令）、`cn`（回显 Cookie 名）、`cp`（分隔符）**
> - 两种模式：**`-g` 生成**，**`-t` 连接**
> - 默认函数 `system`，可用 `-f` 换成 `shell_exec` / `exec` / `passthru` / `popen`
> - 无认证口令，后门上传后**知道 URL 即可连接**
> - 流量检测：**`cm`、`cn`、`cp` 同时出现** → 高度可疑
> - 静态特征：`$_COOKIE['cm']` + `base64_decode` + `ob_start` + `setcookie($_COOKIE['cn'], ...)` + 系统函数
> - 定位：**权限维持**工具，不负责初始打点；隐蔽性来自**通信位置**，不是强加密