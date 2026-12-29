<p align="center"><img src="assets/icon.png" alt="聚店 AI 客服" width="78"></p>

<h1 align="center">聚店 AI 客服</h1>

<p align="center"><b>一个 Windows 工作台，查看多家店铺有没有在接待、哪些对话需要人工跟进。</b></p>

<p align="center">抖店 · 拼多多 · 快手小店 · 微信小店 · 淘宝千牛 · 闲鱼</p>

<p align="center">
  <a href="http://8.134.177.47:8328/download/Judian-AI-Setup.exe"><b>下载 Windows 安装包</b></a> ·
  <a href="docs/QUICKSTART.md">首次配置</a> ·
  <a href="CHANGELOG.md">1.3.8 更新说明</a> ·
  <a href="https://github.com/a907261404-cpu/judian-kefu/issues/new/choose">反馈问题</a> ·
  <a href="http://8.134.177.47:8328/">官网</a>
</p>

## 接班时先看消息监听

早班接手时，先打开 **主页 → 实时状态 → 客服账号概览**。即使平台账号还显示在线，也要看聚店有没有在监听消息。下图使用演示数据。

![聚店 1.3.8 客服账号概览，展示监听状态、待回复、最近发送和独立 AI 开关](assets/overview-138.png)

| 看见什么 | 建议操作 |
| --- | --- |
| 在线、监听中，AI 暂无请求 | 先用测试买家发一条咨询，再看回复动态。没有新咨询时，这一行也可能正常。 |
| 待检测、监听待确认 | 进入店铺工作台，检查平台是否需要重新登录，再回主页刷新。 |
| 有待回复 | 先确认 AI 接待开关和人工接管状态，再判断是否需要手动回复。 |
| 有待核对 | 到平台聊天窗口核对实际发送记录，避免给同一位买家重复发消息。 |

同店多个客服共用一份待回复和待核对统计。每位客服的 AI 接待开关单独控制。

## 第一次使用

1. **安装并连接一家店。** [下载 Windows 客户端](http://8.134.177.47:8328/download/Judian-AI-Setup.exe)，用邮箱注册，在店铺工作台登录平台账号。
2. **配置自己的 AI 服务。** 在「AI 设置」中填写服务商提供的 API 地址、模型名称和密钥。模型调用费用按服务商规则结算。
3. **写好店铺规则，先试聊。** 从尺码、发货和售后三类问题开始。用[接待验收清单](docs/QUICKSTART.md)确认人工能接手、AI 能按时恢复，再逐店开启。

安装包约 207 MB。下载链接跟随官网更新。安装 1.3.8 时可按[校验说明](CHANGELOG.md)核对文件。聚店是闭源商业软件，本仓库提供产品文档、使用示例和问题反馈。

## 人工介入后，AI 什么时候继续回复？

例如，客服在 10:00 回复，店铺设置为 3 分钟后恢复。客服又在 10:02 补了一句，恢复时间就顺延到 10:05。开启「自动恢复时补发未处理消息」后，期间买家新提的问题会重新排队，客服已经回答的部分会跳过。

[配置与测试步骤](docs/QUICKSTART.md) · [完整功能清单](docs/FEATURES.md) · [各平台限制](docs/PLATFORMS.md) · [常见问题](docs/FAQ.md)

## 常用功能

- **售前咨询**　结合店铺规则、商品资料和常见问题回复，按配置发送图片和视频。
- **订单跟进**　支持的平台可查询订单、物流和写入备注。具体能力见[平台说明](docs/PLATFORMS.md)。
- **售后交接**　配置转接名单和通知渠道，把需要人工判断的售后问题交给客服。

<details><summary>查看工作台、配置向导和套餐界面</summary>

![店铺工作台](assets/screenshot-workbench.png)
![配置向导](assets/screenshot-guide.png)
![套餐与店铺额度](assets/screenshot-plans.png)

</details>

## 试用与反馈

注册可试用 7 天。GitHub 用户试用结束后可联系开发者申请额外 30 天。可复现的有效问题、被采纳的功能建议也可申请 30 天，具体规则见[常见问题](docs/FAQ.md)。

- [报告问题](https://github.com/a907261404-cpu/judian-kefu/issues/new?template=bug_report.yml)或[提交建议](https://github.com/a907261404-cpu/judian-kefu/issues/new?template=feature_request.yml)。公开反馈请隐去邮箱、店名、买家资料、订单号和密钥。
- 试用、技术支持或推广合作请联系开发者 QQ **907261404**，备注「聚店」。账号信息请通过私聊核对。

## 数据与使用范围

店铺配置和会话保存在本机。启用模型服务时，生成答复所需的内容会发送到你配置的服务商。聚店云端处理登录、授权和运行统计，统计包括客户端版本、店铺在线数量、请求和异常次数。启用通知时，请留意所选渠道接收的内容。

[许可说明](LICENSE.md) · [参与反馈](CONTRIBUTING.md)
