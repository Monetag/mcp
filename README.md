# Monetag MCP Connector

The Monetag MCP Connector lets you work with your Monetag publisher account through a third-party AI assistant application of your choice (e.g. Claude, ChatGPT, Cursor).

The Connector is a hosted (remote) MCP server:

```
https://mcp.monetag.com
```

There is nothing to download or install: add this URL to your AI client and sign in with your Monetag account.

> The downloadable `.mcpb` bundle previously distributed from this repository is discontinued. If you installed it, remove it from your AI client and connect to the URL above instead.

## What it does

Once connected, your AI assistant can, upon your instructions:

- list your sites and zones
- create sites and zones
- retrieve statistics

Actions performed through the Connector take immediate effect on your live publisher account. Review what your AI assistant is about to do before you approve it.

## Requirements

- A Monetag publisher account;
- An MCP-compatible AI client that supports remote MCP servers with OAuth (e.g. Claude, ChatGPT, Claude Code, Cursor).

## Setup

1. Add `https://mcp.monetag.com` to your AI client as a remote MCP server (see the examples below).
2. When the client opens the Monetag sign-in page, log in to your Monetag account and approve the access request.

No API token has to be created or stored in a configuration file: the client obtains access through OAuth after you sign in. Without your approval, the Connector has no access to any account.

### Claude (claude.ai and Claude Desktop)

1. Open **Settings → Connectors**.
2. Click **Add custom connector**.
3. Enter the name `Monetag` and the URL `https://mcp.monetag.com`.
4. Click **Connect** and sign in to your Monetag account.

### Claude Code

```sh
claude mcp add --transport http monetag https://mcp.monetag.com
```

Then run `/mcp` inside Claude Code and authenticate the `monetag` server.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "monetag": {
      "url": "https://mcp.monetag.com"
    }
  }
}
```

Then open **Settings → MCP** and log in to the `monetag` server.

### Other clients

Any client that supports the Streamable HTTP transport with OAuth 2.0 authorization works the same way: point it at `https://mcp.monetag.com` and complete the sign-in when prompted.
