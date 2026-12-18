<div align="center">

# 蒲公英采集软件 · pgy_spider

[![Release](https://img.shields.io/github/v/release/mashukui/pgy_spider?style=flat)](https://github.com/mashukui/pgy_spider/releases) [![最近更新](https://img.shields.io/github/release-date/mashukui/pgy_spider?style=flat)](https://github.com/mashukui/pgy_spider/releases) ![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20macOS-blue?style=flat)

</div>

> 小红书蒲公英 KOL 采集工具 / Xiaohongshu Pugongying KOL crawler GUI，支持按筛选条件采集博主列表、进入博主详情页采集核心商业数据，并导出 CSV 文件。
>
> 支持 Windows/macOS，无需配置 Python 环境；仓库用于软件介绍、版本发布、使用说明和问题反馈，完整源码暂不公开。
>
> [下载最新版](https://github.com/mashukui/pgy_spider/releases) | [使用演示](https://www.bilibili.com/video/BV14J4m1T7tb) | [产品主页](https://mashukui.github.io/pgy_spider/) | [开通使用](https://mgnb.pro/product/pgy)

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

## 目录

- [功能概览](#功能概览)
- [快速开始](#快速开始)
- [支持系统](#支持系统)
- [功能展示](#功能展示)
- [输出字段](#输出字段)
- [技术说明](#技术说明)
- [价格说明](#价格说明)
- [授权规则](#授权规则)
- [更新日志](#更新日志)
- [常见问题](#常见问题)
- [合规声明](#%EF%B8%8F-%E5%90%88%E8%A7%84%E5%A3%B0%E6%98%8E)
- [获取软件](#获取软件)

## 软件简介

`pgy_spider` 是一款面向小红书蒲公英达人筛选、媒介投放和 KOL 数据整理场景的桌面 GUI 工具。软件围绕蒲公英「寻找博主」页面开发，支持按照笔记关键词、笔记类型、粉丝数量、图文报价、搜索页范围等条件筛选博主，并进一步采集博主详情页中的报价、粉丝画像、阅读互动、合作笔记表现等核心字段。

蒲公英是小红书推出的创作者商业合作服务平台，通常需要具备相应权限的企业资质账号才能开通。开通后可在「寻找博主」页面通过筛选条件匹配达人，本工具用于辅助已具备访问权限的用户批量整理公开可见的合作参考数据。

它适合以下场景：

| 场景 | 说明 |
| --- | --- |
| 达人筛选 | 按关键词、笔记类型、粉丝数量、报价区间等条件批量整理候选 KOL |
| 媒介投放 | 对比达人报价、预估阅读单价、互动中位数和合作笔记表现，辅助投放选型 |
| 品牌种草 | 围绕行业、品类、竞品关键词筛选适合合作的小红书博主 |
| 数据归档 | 将蒲公英页面中的达人基础信息、粉丝画像和商业合作数据保存为 CSV |

## 功能概览

| 功能 | 说明 | 输出 |
| --- | --- | --- |
| 博主列表采集 | 根据蒲公英筛选条件采集博主列表数据 | CSV |
| 博主详情采集 | 根据博主 id 进入详情页采集更完整的商业数据 | CSV |
| 条件筛选 | 支持关键词、笔记类型、粉丝数量、图文报价、搜索页范围等条件 | 采集任务 |
| cookie 自动配置 | 内置 cookie 小工具，可自动写入 `cookie.txt` | cookie.txt |
| 自动保存 | 采集过程中按条保存结果，降低中断丢数风险 | CSV |
| 运行日志 | 自动记录运行过程，便于排查问题 | logs 日志文件 |

## 快速开始

1. 打开 [Releases](https://github.com/mashukui/pgy_spider/releases) 下载最新版软件。
2. 解压后运行对应系统的客户端。
3. 使用软件内置的 cookie 小工具完成 cookie 配置。
4. 登录软件账号（还没账号？[日卡 29 元起，支付秒开通](#价格说明)）。
5. 填写笔记关键词、笔记类型、粉丝数量、图文报价和页码范围等采集条件。
6. 点击「开始执行」，等待采集完成。
7. 在软件所在目录查看 CSV 文件和日志文件。

## 支持系统

| 系统 | 支持情况 |
| --- | --- |
| Windows | 支持，下载 Windows 客户端即可运行 |
| macOS | 支持，下载 macOS 客户端即可运行 |

## 功能展示

### 爬取目标

蒲公英平台可用于按条件筛选小红书博主：

![爬取目标](docs/images/readme/pgy_01.png)

### 蒲公英寻找博主页面

进入蒲公英「寻找博主」页面后，可以根据平台提供的筛选条件过滤博主列表。页面上方为筛选条件，下方为筛选结果。

![寻找博主页面](docs/images/readme/pgy_02.png)

### 博主详情页

软件会基于采集到的博主 id，继续进入详情页整理更完整的数据。

![某个博主的详情页](docs/images/readme/pgy_03.png)

### 软件主界面

当前软件已升级至v2.5版：
<img width="822" height="670" alt="v2 5_界面" src="https://github.com/user-attachments/assets/e92cccad-90c9-4601-8aa7-657c14481fde" />


### cookie自动配置

开始采集前，可使用内置的《cookie小工具》自动配置cookie。获取到的cookie值会写入 `cookie.txt`，减少手动复制配置的步骤。

<img alt="ScreenShot_2026-02-04_074716_952" src="https://github.com/user-attachments/assets/9e561fee-564f-48af-ab2c-2f135a319986" />

### 字段与结果数据

软件可采集`34`个核心字段：

![爬取到的字段](docs/images/readme/pgy_04.png)

演示数据可查看腾讯文档中的《蒲公英》sheet页：

[https://docs.qq.com/sheet/DVEFhZlFKR1NXVEdN?tab=suenot](https://docs.qq.com/sheet/DVEFhZlFKR1NXVEdN?tab=suenot)

### 运行日志

采集过程中会生成日志文件，便于出现问题后定位原因。

![log文件](docs/images/readme/pgy_05.png)

## 输出字段

软件会根据蒲公英筛选页和博主详情页整理CSV文件。字段较多，下面先按数据类型展示主要字段范围；需要完整字段时，可展开查看。

### KOL基础信息

- 采集信息：关键词、页码、数据更新至
- 账号信息：小红书昵称、小红书号、小红书链接、地址、机构、账号类型
- 粉丝信息：粉丝数、女性粉丝占比、年龄占比最多的

### 商业报价与合作数据

- 报价信息：图文报价、视频报价、预估阅读单价_图文
- 合作概况：合作笔记数、账号评估
- 日常数据：图文3秒阅读、阅读中位数、互动中位数、阅读来源发现页占比、阅读来源搜索页占比
- 合作数据：合作阅读中位数、合作互动中位数、合作阅读来源发现页占比、合作阅读来源搜索页占比

### 合作笔记阅读数据

- 合作笔记表现：合作笔记1阅读数~合作笔记8阅读数

<details>
<summary>查看完整字段</summary>

关键词、页码、小红书昵称、小红书号、地址、机构、数据更新至、小红书链接、粉丝数、账号类型、图文报价、视频报价、合作笔记数、预估阅读单价_图文、图文3秒阅读、日常_阅读中位数、日常_互动中位数、日常_阅读来源发现页占比、日常_阅读来源搜索页占比、合作_阅读中位数、合作_互动中位数、合作_阅读来源发现页占比、合作_阅读来源搜索页占比、女性粉丝占比、年龄占比最多的、账号评估、合作笔记1阅读数、合作笔记2阅读数、合作笔记3阅读数、合作笔记4阅读数、合作笔记5阅读数、合作笔记6阅读数、合作笔记7阅读数、合作笔记8阅读数

</details>

## 技术说明

软件采用`Python`开发，核心模块包括：

| 模块 | 用途 |
| --- | --- |
| tkinter | GUI软件界面 |
| requests | 接口请求 |
| json | 响应数据解析 |
| pandas | CSV数据保存 |
| logging | 运行日志记录 |

采集程序整合了多个页面接口，用于完成博主列表、日常笔记、合作笔记、粉丝数、阅读单价、合作笔记阅读数、所属机构等数据的整理。为保护个人知识产权、防止恶意盗版，仓库仅展示软件说明和部分骨架结构，暂不公开核心采集代码。

采集过程中会自动保存CSV，并在 `logs` 目录记录运行日志。由于字段来源较多，实际可采集结果会受到账号权限、筛选条件、平台页面返回、网络环境和采集频率等因素影响。

## 价格说明

| 类型 | 使用期限 | 价格 | 适用场景 |
| --- | --- | --- | --- |
| 日卡 | 1 天 | 29 元 | 临时试用、小批量任务 |
| 月卡 | 1 个月 | 149 元 | 短期采集需求 |
| 季卡 | 3 个月 | 349 元 | 中期采集需求 |
| 年卡 | 1 年 | 799 元 | 长期稳定使用 |

开通入口：[https://mgnb.pro/product/pgy](https://mgnb.pro/product/pgy)

## 授权规则

- 软件采用账号密码登录（购买后获得手机号和密码），一机一码，一个账号仅支持一台电脑使用。
- 一台电脑仅允许运行一个软件实例，不支持多开。
- 软件由作者长期维护，后续版本通过 [GitHub Releases](https://github.com/mashukui/pgy_spider/releases) 发布。

## 更新日志

| 版本 | 发布日期 | 更新内容 |
|---|---|---|
| v2.5 | 2026-05-20 | 新增自动配置 cookie 小工具、告警/成功弹窗提醒、自定义采集间隔；优化一机一码机制 |
| v2.3 | 2026-03-24 | 新增 macOS 客户端 |

> 完整更新历史见 [Releases](https://github.com/mashukui/pgy_spider/releases)

## 常见问题

<details>
<summary>换电脑或重装系统后还能用吗？</summary>

可以。授权采用一机一码，一个账号绑定一台电脑；如需更换设备，请联系[公众号「老男孩的平凡之路」](https://github.com/mashukui/mashukui/blob/main/wechat2.png)后台申请解绑，处理后即可在新电脑登录使用。

</details>

<details>
<summary>软件更新需要重新购买吗？</summary>

不需要。授权有效期内，后续版本均通过 [GitHub Releases](https://github.com/mashukui/pgy_spider/releases) 免费更新，下载最新版覆盖安装即可。

</details>

<details>
<summary>是否需要安装Python？</summary>

不需要。软件已打包为桌面客户端，下载对应系统版本后即可运行。

</details>

<details>
<summary>使用前需要什么账号权限？</summary>

需要使用已具备蒲公英访问权限的账号。蒲公英通常需要相应企业资质账号申请开通，软件不会绕过平台权限限制。

</details>

<details>
<summary>cookie是做什么用的？</summary>

cookie用于让软件以当前账号状态访问蒲公英页面数据。请使用自己的账号cookie，并妥善保管相关文件。

</details>

<details>
<summary>采集中断后数据会丢失吗？</summary>

软件会在采集过程中持续保存结果，不是等全部采集结束后才写入文件。即使中途中断，已完成部分的数据通常仍会保留在结果文件中。

</details>

<details>
<summary>结果文件保存在哪里？</summary>

默认保存在软件所在文件夹。CSV文件和日志文件会根据采集任务生成。

</details>

<details>
<summary>支持采集多少数据？</summary>

实际可采集数量会受到账号权限、筛选条件、平台接口返回、网络环境和采集频率等因素影响。建议合理设置搜索页范围和请求节奏。

</details>

<details>
<summary>软件报错怎么办？</summary>

请优先查看 `logs` 目录下的日志文件，并在反馈时提供以下信息：

- 软件版本
- 操作系统
- 使用的筛选条件
- 报错截图
- 对应时间段的日志内容

</details>

## ⚠️ 合规声明

本软件仅供合法合规的数据分析、学习研究和自有业务场景使用。使用者应自行遵守目标平台服务协议、隐私政策以及所在地法律法规。

请勿将本软件用于以下用途：

- 高频、恶意或破坏性请求
- 未经授权采集、传播或售卖个人敏感信息
- 绕过平台权限、风控或访问限制
- 侵犯平台、作者、品牌方或用户合法权益的行为
- 违反法律法规或平台规则的其他行为

因使用者不当使用造成的风险和责任，由使用者自行承担。

## 获取软件

- GitHub Releases：[https://github.com/mashukui/pgy_spider/releases](https://github.com/mashukui/pgy_spider/releases)
- 公众号 `老男孩的平凡之路` 后台回复:`蒲公英`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="https://github.com/user-attachments/assets/911ae242-25e1-4147-8fd9-038384596fe7" />


---
更多采集工具（抖音 / 小红书 / 微博 / 快手 / 油管）：<a href="https://mgnb.pro">马哥数据采集工坊</a>
