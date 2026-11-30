---
title: GCC
published: 2026-09-14
tags:
  - 上课
category: Linux安全加固
---

# 配置yum源

`mkdir /mnt/cdrom`  
`mount /dev/sr0 /mnt/cdrom`  --挂载光盘
`cd /etc/yum.repos.d/` --进入目录
`ls` --查看
`mv * /tmp` --把文件移动到tmp文件夹
`ls` 查看
`vim <name>.repo` --创建yum源目录

```
[centos]
name=centos
baseurl=file:///mnt/cdrom
enabled=1
gpgcheck=0
```


`yum clean all` --清理yum源的缓存文件
`yum makecache`
`yum repolist` --查看是否成功

# 创建用户
![[wps1.jpg]] 
# 配置yum源
![[wps2.jpg]]

![[wps3.jpg]] 

# **传文件检查文件完整性**

  

### 安装gcc
`yum -y install gcc gcc-c++`

![[wps4.jpg]] ![[wps5.jpg]] ![[wps6.jpg]] ![[wps7.jpg]]
`uname -a`
`make linux-x86-64`
编译出unshdow 然后使用unshadow

![[wps8.jpg]] 

二

![[wps9.jpg]] ![[wps10.jpg]]

制作字典

![[wps11.jpg]] 

使用自制字典破解

若遇进程冲突使用

Killall -9 john

  

  

![[wps12.jpg]] ![[wps13.jpg]] ![[wps14.jpg]] ![[wps15.jpg]] ![[wps16.jpg]] ![[wps17.jpg]]