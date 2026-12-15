---
title: Web爆破
tags:
  - 上课
published: 2026-12-15
category: 渗透测试
---

用 Burp Suite 的 **Intruder** 模块对 Web 登录点进行弱密码暴力破解，是渗透测试中最经典的环节之一。与 Hydra 这类通用网络爆破工具不同，Intruder 的核心优势在于**完全贴合 HTTP 协议**——它能自动处理 Cookie、会话状态、CSRF Token 等 Web 特有的认证机制，是 Web 场景下的首选。

下面是完整的操作流程与关键要点。

---

### 🎯 第一步：明确爆破目标与策略

在动手之前，先判断登录表单的情况，这决定了你选择的 **Attack type（攻击类型）**。

**场景 A：已知用户名，只爆破密码（最常见）**
例如已经枚举出用户名 `admin`，只需要测试密码字典。
→ 使用 **Sniper** 模式。

**场景 B：用户名和密码均未知，需要同时爆破**
例如 DVWA 的 Brute Force 模块，用户名和密码都需要从字典中尝试。
→ 使用 **Cluster bomb** 模式，它会将用户名列表和密码列表进行**全组合**（笛卡尔积），逐一尝试所有搭配。

**Cluster bomb 与 Pitchfork 的区别**：Pitchfork 是“一对一”并行匹配（字典1的第1个配字典2的第1个），适用于用户名和对应ID这类**有关联**的字段；Cluster bomb 是“全排列”，适用于用户名和密码**彼此独立、需要穷举所有组合**的场景。爆破登录表单必须用 Cluster bomb。


### 🕸️ 第二步：抓取登录请求并发送到 Intruder

1. **配置代理**：确保浏览器流量经过 Burp Proxy。**注意**：如果靶机在本地（如 `localhost` 或 `127.0.0.1`），Burp 默认可能不抓取回环地址流量，建议将访问地址改为本机的**局域网 IP**（如 `http://192.168.x.x/dvwa`）。
2. **拦截登录请求**：在登录页面输入任意账号密码并提交，Burp 会截获该请求。DVWA Low 级别下，用户名和密码通常通过 **GET 请求的 URL 参数**明文传输（如 `?username=admin&password=test&Login=Login`）。
3. **发送到 Intruder**：在拦截到的请求上右键 → **Send to Intruder**。


### ⚙️ 第三步：配置 Positions（攻击位置）

进入 Intruder 的 **Positions** 标签页。

Burp 会自动用 `§` 符号包裹它认为可能是 payload 插入点的参数。你需要**清除自动标记，只保留要爆破的字段**：

- 点击右侧 **Clear §**，移除所有自动插入的标记。
- 手动选中用户名参数的值，点击 **Add §**，使其变为 `§admin§`。
- 同样地，选中密码参数的值，点击 **Add §**。

此时，请求中应该只有用户名和密码两个位置被 `§` 包裹。**攻击类型**选择 **Cluster bomb**。


### 📚 第四步：配置 Payloads（载荷字典）

切换到 **Payloads** 标签页。由于使用了 Cluster bomb，你会看到 **Payload set 1** 和 **Payload set 2** 两个集合，分别对应两个 `§` 位置。

- **Payload set 1（用户名）** ：在 **Payload configuration** 中，点击 **Load**，加载用户名/常用用户字典（如 `admin`、`root`、`user`、`test` 等）。
- **Payload set 2（密码）** ：加载密码字典。Kali 中自带 `/usr/share/wordlists/rockyou.txt`（需解压），也可以用 Burp 内置的 **Passwords** 列表（Pro 版可直接从下拉菜单选择，社区版需手动加载或粘贴）。

**Payload 处理（可选）** ：如果密码字段有特殊编码要求（如需要 Base64 编码），可以在 **Payload processing** 中添加规则。


### 🚀 第五步：发起攻击并分析响应

点击右上角的 **Start attack**。Intruder 会按照字典组合逐一发送请求，并在新窗口中实时显示结果。

**核心分析技巧：关注 Length（响应长度）列**。

- 登录**失败**的响应通常具有**高度一致的长度**（例如固定的“用户名或密码错误”提示页面）。
- 登录**成功**的响应，由于会跳转到 Dashboard 或返回包含用户信息的页面，其**响应长度通常会发生显著变化**（可能明显变长或变短）。
- **操作**：攻击结束后，点击结果表格的 **Length** 列标题进行排序，寻找**长度与众不同**的那一条或几条记录。该条记录对应的 payload 组合，极有可能就是有效的凭据。

**辅助判断**：除了 Length，也可以关注 **Status**（状态码，成功登录后常伴随 302 重定向）和 **Time**（响应时间）的异常。


### ⚠️ 常见障碍与应对

**1. 请求中包含 CSRF Token（如 DVWA Medium/High 级别）**
如果登录请求中有一个每次都会变化的 `user_token` 参数，直接爆破会因 Token 失效而全部失败。此时需要在 Intruder 的 **Settings** 中开启 **Grep - Extract**，用正则从登录页面响应中**动态提取 Token**，并在 Payload 中引用该提取值，使每次请求都携带有效的 Token。

**2. 速率限制 / 账号锁定**
如果服务器对高频请求返回 429 或锁定账号，需要在 Intruder 的 **Resource pool** 中降低请求速率（设置线程数和延迟），或者改用密码喷洒策略（用少数常见密码去尝试大量用户名，避免触发单个账号的锁定）。

**3. Cookie 中的安全级别**
在 DVWA 中，`security=low` 这个 Cookie 决定了后端的防护等级。如果抓包时 Cookie 中的值不是 `low`，爆破行为可能会被 Medium/High 级别的防护机制拦截。


### 💎 总结

Burp Intruder 爆破 Web 弱密码的完整链路是：

**确认目标 → 选择 Attack type（Sniper / Cluster bomb）→ 抓包发送到 Intruder → 用 `§` 标记爆破位置 → 加载字典 → Start attack → 按 Length 排序找异常 → 验证凭据**。

核心要点在于**攻击类型选对（双参数用 Cluster bomb）** 和**结果分析盯住 Length 列**。当存在 CSRF Token 时，需要额外配置 Grep-Extract 来自动更新 Token，否则爆破会因 Token 校验失败而无法得出有效结果。