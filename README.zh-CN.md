# Libo 康立波国学 MCP
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-askkumptenchen-libo-mcp-f8c4a20d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-askkumptenchen-libo-mcp-f8c4a20d)


[English](README.md) · [接入说明](https://libokang.com/zh-hans/mcp/) · [繁體中文](https://libokang.com/zh-hant/mcp/)

在常用的 AI 客户端里排八字、紫微斗数、奇门遁甲和六爻，也能打开 Libo 里存过的盘，接着上次的解读追问。

## 先试一次排盘

> 请给一位 1990 年 5 月 12 日上午 10 点出生在新加坡的女性排八字。把四柱列成表格，只排盘。

如果想了解两种方法的差异，可以继续问。

> 请把我的八字和紫微斗数放在一起看。关于工作方向，两张盘各自强调了什么？

## 连接方法

1. 在支持远程 MCP 和 OAuth 的客户端里添加服务器，地址填 `https://libo.libokang.com/mcp`。
2. 选择 Streamable HTTP，在浏览器中登录 Libo，核对要授权的权限。
3. 返回客户端，发出上面的示例问题。无需安装本地服务或粘贴密钥。

Claude Code 用户可以直接运行以下命令。

```sh
claude mcp add --transport http libo https://libo.libokang.com/mcp
```

[查看 Cursor、VS Code 配置及全部 11 个工具](README.md#connect)

## 排盘和测算怎么计费

登录后排盘免费，有调用频次限制。问立波解读与 App 和网页版共用额度，可能消耗积分。你可以先问“我的测算额度还剩多少？”再决定是否继续。

问立波支持接着同一次会话追问。遇到“我的八字”绑定提示，可以核对出生时间后确认，也可以跳过。请勿在公开讨论区贴出个人生辰、命盘档案、登录链接或令牌。

[官网](https://libokang.com/zh-hans/mcp/) · [联系 Libo](mailto:hello@libokang.com)
