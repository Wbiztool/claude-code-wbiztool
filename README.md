# WbizTool for Claude Code

Lets Claude Code send WhatsApp and Telegram messages from your own number, read and answer your WbizTool inbox (Unibox) chats and manage reminders, through the WbizTool MCP server at `https://mcp.wbiztool.com/mcp`. Every send and inbox reply is previewed first and goes out only after your yes.

## Install

```
/plugin marketplace add wbiztool/claude-code-wbiztool
/plugin install wbiztool@wbiztool-plugins
```

Then run `/mcp`, choose **wbiztool** and sign in to WbizTool in your browser. You choose there what Claude may do (read only, send messages, inbox, which numbers). Disconnect at any time on https://wbiztool.com/ai-assistants/.

You need a WbizTool account with a connected number. AI assistants need a paid plan; inbox tools need the Unibox add-on.

## Only message people who expect it

WhatsApp bans numbers that send unsolicited or bulk messages. Read each preview before you confirm.

Docs: https://wbiztool.com/docs/mcp/
