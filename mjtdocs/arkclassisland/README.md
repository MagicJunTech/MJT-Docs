---
description: "ArkClassIsland 是接入幻菌科技方舟智慧服务的 ClassIsland 插件，可在网页端远程管理教室电脑的通知、截图、课表、设置与电源。"
icon: plug
---

# ArkClassIsland

ArkClassIsland 是 [ClassIsland](https://classisland.tech/) 的第三方插件。它接入 **幻菌科技方舟智慧服务**（以下简称“方舟智慧服务”），让你可以在网页端远程管理运行 ClassIsland 的教室电脑：发送强调通知、手动截取屏幕、临时换课、查看硬件与性能、修改 ClassIsland 设置、显示文字组件，以及重启 / 关机等电源操作。

使用前你需要：

* 一个 **幻菌科技智舟通行证（账号）**（以下简称“智舟通行证账号”）；
* 一台运行 ClassIsland 2.1.x 的 Windows 电脑；
* 电脑能够访问方舟智慧服务站点。

{% hint style="info" %}
ArkClassIsland 是开源软件（GPL-3.0），代码托管于 [GitHub](https://github.com/dnyyfb/ArkClassIsland)。本插件需配合方舟智慧服务使用，单独安装插件无法使用远程功能。
{% endhint %}

## 功能一览

| 功能 | 说明 |
| --- | --- |
| 设备状态 | 在线 / 离线、最近心跳、CPU 与内存概览 |
| 强调通知 | 下发标题、正文、显示时长，可选语音朗读 |
| 屏幕截图 | **仅在手动点击时**截取当前屏幕，不自动截图 |
| 临时换课 | 两节课对调、单课替换、清除今日临时层，可选永久写回原课表 |
| 硬件信息 | 按需采集 CPU、内存、磁盘、操作系统等配置 |
| 性能监控 | 周期性上报 CPU、内存、磁盘与网络指标 |
| ClassIsland 设置 | 与 ClassIsland 本地设置同款分类，远程修改并恢复默认 |
| 文字组件 | 在 ClassIsland 主界面显示一段可随时修改的文字 |
| 指令记录 | 查看最近下发的指令与执行结果 |
| 电源控制 | 重启 ClassIsland、重启电脑、关闭电脑 |

## 文档导航

* [安装与绑定](install.md)
* [网页端使用](usage.md)
* [常见问题](faq.md)
* [隐私政策](privacy.md)
