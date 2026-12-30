# Libo MCP · Chinese astrology in your AI client
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-askkumptenchen-libo-mcp-f8c4a20d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-askkumptenchen-libo-mcp-f8c4a20d)


[简体中文](README.zh-CN.md) · [Connection guide](https://libokang.com/mcp/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.libokang%2Fmcp/versions/latest)

Cast a BaZi (Four Pillars) chart, check the local solar time at a birthplace, or reopen a chart you saved in Libo. You can ask a follow-up in the same conversation and find the reading again in the Libo app.

**Try this first**

> Cast a BaZi chart for a woman born in Singapore on May 12, 1990 at 10 am local time. Show the four pillars in a table. Just calculate the chart, please.

For a reading, try asking how two approaches compare, then follow up on a specific point.

> Compare the career themes in my BaZi and Zi Wei Dou Shu charts. Where do the two interpretations differ?

## Connect

| Setting | Value |
| --- | --- |
| Remote server | `https://libo.libokang.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE (S256) |
| Registry name | `com.libokang/mcp` |

In a client that supports remote MCP and OAuth, add the server URL. Sign in to Libo in the browser, review the requested permissions and return to your client. No local service or personal API key is required. This repository contains connection examples and public metadata. Libo hosts the service.

[mcp.tc](https://mcp.tc/i/libo) has quick links for Cursor, VS Code and Claude. You can also find Libo on [Claude Code Agents](https://www.claudecodeagents.com/mcp/libo) and [Glama](https://glama.ai/mcp/connectors/com.libokang/mcp). To explore other tools for AI clients, browse [ToolIndex](https://toolindex.org/) and [MCP Server Directory](https://www.mcpserver.directory/).

**Claude Code**

```sh
claude mcp add --transport http libo https://libo.libokang.com/mcp
```

**Cursor** · Merge this entry into `.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "libo": { "url": "https://libo.libokang.com/mcp" }
  }
}
```

**VS Code** · Merge this entry into `.vscode/mcp.json`.

```json
{
  "servers": {
    "libo": { "type": "http", "url": "https://libo.libokang.com/mcp" }
  }
}
```

## What you can do

| Tool | Example use |
| --- | --- |
| `resolve_location_time` | Look up a birthplace or convert local clock time to true solar time. |
| `paipan_bazi` | Calculate the four pillars and explore luck cycles. |
| `paipan_ziwei` | Cast a Zi Wei Dou Shu chart from birth details. |
| `paipan_qimen` | Cast a Qi Men Dun Jia chart for a time and place. |
| `paipan_liuyao` | Build a six-line hexagram using a supported casting method. |
| `paipan_other` | Explore additional methods such as Da Liu Ren and Mei Hua Yi Shu. |
| `libo_archive` | Find saved charts, reopen them and manage their notes. |
| `libo_my_bazi` | Check or change the chart linked to your profile. |
| `libo_reading` | Ask Libo for an interpretation. Reuse the returned `sessionId` for follow-ups. |
| `libo_history` | Revisit past questions and readings. |
| `libo_account` | Check remaining quota and membership. |

Chart calculations are free after sign-in and subject to rate limits. Ask Libo readings use your existing Libo quota and may use points. You can check your balance before asking for a reading. When offered a choice of charts or a profile change, review the options before confirming. You can skip linking a chart to your profile.

## Help

An unauthenticated request may return HTTP 401. Start the sign-in flow from your MCP client. If the browser does not open, check that your client supports OAuth for remote servers.

Use sample birth details for public examples. Keep personal data, session links, tokens and chart records out of public issues. For account support, contact [hello@libokang.com](mailto:hello@libokang.com).

[English](https://libokang.com/mcp/) · [简体中文](https://libokang.com/zh-hans/mcp/) · [繁體中文](https://libokang.com/zh-hant/mcp/) · [Machine-readable guide](https://libokang.com/mcp/llms.txt)
