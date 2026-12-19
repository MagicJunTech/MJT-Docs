---
description: "安装 ArkClassIsland 插件，并通过幻菌科技智舟通行证账号完成设备授权绑定。"
icon: download
---

# 安装与绑定

## 环境要求

* **操作系统**：Windows 10 / Windows 11（64 位）；
* **ClassIsland**：2.1.x（基于 .NET 8）；
* **账号**：幻菌科技智舟通行证（账号，以下简称“智舟通行证账号”）；
* **网络**：电脑可访问幻菌科技方舟智慧服务（以下简称“方舟智慧服务”）站点，HTTPS 出站可用；
* **远程升级**：需使用 2.6.0.0 及以上版本的插件，且电脑能访问 GitHub Release（或可用镜像）。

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
点击 **打开浏览器完成授权**，浏览器会自动打开方舟智慧服务的授权页。
{% endstep %}

{% step %}
使用智舟通行证账号登录，并确认授权。
{% endstep %}

{% step %}
回到 ClassIsland。插件会在几秒内自动识别到绑定完成（也可点击 **我已授权，检测状态** 手动确认），无需重启。
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**未完成绑定前，设备不会出现在设备列表中，也不会接收任何远程指令。** 如果浏览器没有自动打开，可以重新点击 **打开浏览器完成授权**。
{% endhint %}

## 插件设置页

在 ClassIsland 中打开 **设置 → ArkClassIsland**，页面包含：

* **页头**：插件图标、名称、版本号与副标题；右侧有快捷图标按钮（打开管理后台、GitHub 仓库、使用文档、QQ 群反馈）；
* **公开提示**：插件处于公开测试阶段，可点击「建立 Issue」「发送邮件」「加入 QQ 群」进行反馈；
* **连接状态**：注册状态、最近心跳、最后错误；**管理后台**地址支持一键打开或复制；
* **账号绑定**：显示当前绑定账号，可打开浏览器完成授权、检测绑定状态；
* **设备信息**：设备 ID、电脑名、插件版本、ClassIsland 版本；
* **连接配置**：设备名称、心跳间隔（2–60 秒），支持保存设置、保存并重新注册与发送测试通知。

## 解绑与重新绑定

* 在方舟智慧服务的设备页点击 **解绑**，设备会恢复为“未绑定”状态，之后不再向该账号展示；
* 解绑后，ClassIsland 端的插件会在下次心跳（约 5 秒）发现未绑定，并重新要求授权；
* 重新绑定只需再次完成上面的授权步骤。

## 升级插件

### 网页端远程升级（推荐，需插件 2.6.0.0 及以上）

{% stepper %}
{% step %}
在网页端设备列表或设备详情页查看 **插件版本**。低于 GitHub 最新 Release 时会显示「可升级」。
{% endstep %}

{% step %}
点击 **升级插件**（列表页或详情页），向设备下发「插件更新」指令。
{% endstep %}

{% step %}
设备在下次心跳（约 5 秒）接收指令：插件把方舟插件源登记进 ClassIsland 的「插件源」并刷新插件市场。
{% endstep %}

{% step %}
打开 ClassIsland 的 **设置 → 插件 → 已安装插件**，更新 ArkClassIsland；重启 ClassIsland 后生效。
{% endstep %}
{% endstepper %}

{% hint style="info" %}
升级不影响已完成的设备绑定与连接配置；设备离线时更新指令会排队；同一设备 10 分钟内不会重复下发待执行的更新指令。若 ClassIsland 开启了「插件自动更新」，刷新插件市场后会直接下载新版本包并提示重启。
{% endhint %}

### 手动升级

* 通过 **插件市场** 直接更新；或
* 退出 ClassIsland 后，用新版 `.cipx` 覆盖安装。

{% hint style="warning" %}
手动覆盖安装前请先**完全退出 ClassIsland**，否则插件 DLL 可能被占用导致替换失败。升级不会影响已完成的设备绑定。
{% endhint %}
