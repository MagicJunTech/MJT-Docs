---
description: "安装 ArkClassIsland 插件，并通过幻菌科技智舟通行证账号完成设备授权绑定。"
icon: download
---

# 安装与绑定

## 环境要求

* **操作系统**：Windows 10 / Windows 11（64 位）；
* **ClassIsland**：2.1.x（基于 .NET 8）；
* **账号**：幻菌科技智舟通行证（账号，以下简称“智舟通行证账号”）；
* **网络**：电脑可访问幻菌科技方舟智慧服务（以下简称“方舟智慧服务”）站点，HTTPS 出站可用。

## 安装插件

### 方式一：从插件市场安装（推荐）

{% stepper %}
{% step %}
打开 ClassIsland 的 **设置 → 插件**。
{% endstep %}

{% step %}
进入 **插件市场**，搜索 **ArkClassIsland** 并安装。
{% endstep %}

{% step %}
启用插件并按提示重启 ClassIsland。
{% endstep %}
{% endstepper %}

### 方式二：本地安装

1. 从 [GitHub Releases](https://github.com/dnyyfb/ArkClassIsland/releases) 下载最新的 `ArkClassIsland.cipx`；
2. 打开 ClassIsland 的 **设置 → 插件**，选择 **从本地安装**，选中下载的 `.cipx` 文件；
3. 启用插件并重启 ClassIsland。

{% hint style="warning" %}
如果你从旧版「幻菌科技 ClassIsland 连接器」（2.4.x 及更早）升级，需要先把配置目录 `data/Config/Plugins/MJT.ClassIsland.Connector` 重命名为 `arkclassisland`，再安装新版插件，这样才能保留原设备 ID 与绑定关系。全新安装的用户无需处理。
{% endhint %}

## 首次授权绑定

插件安装并启用后，需要把设备绑定到你的智舟通行证账号，绑定完成后才能在网页端管理。

{% stepper %}
{% step %}
在 ClassIsland 中打开 **设置 → ArkClassIsland**。
{% endstep %}

{% step %}
点击 **授权绑定**，浏览器会自动打开方舟智慧服务的授权页。
{% endstep %}

{% step %}
使用智舟通行证账号登录，并确认授权。
{% endstep %}

{% step %}
回到 ClassIsland。插件会在几秒内自动识别到绑定完成，无需重启。
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**未完成绑定前，设备不会出现在设备列表中，也不会接收任何远程指令。** 如果浏览器没有自动打开，可以复制插件设置页显示的授权链接手动打开。
{% endhint %}

## 解绑与重新绑定

* 在方舟智慧服务的设备页点击 **解绑**，设备会恢复为“未绑定”状态，之后不再向该账号展示；
* 解绑后，ClassIsland 端的插件会在下次心跳（约 5 秒）发现未绑定，并重新要求授权；
* 重新绑定只需再次完成上面的授权步骤。

## 升级插件

* 通过 **插件市场** 直接更新；或
* 退出 ClassIsland 后，用新版 `.cipx` 覆盖安装。

{% hint style="warning" %}
升级前请先**完全退出 ClassIsland**，否则插件 DLL 可能被占用导致替换失败。升级不会影响已完成的设备绑定。
{% endhint %}
