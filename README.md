# Rewuu

AI customer feedback software that asks follow-up questions. A business shares
one link, and the form asks follow-up questions based on what each customer
writes. The original conversations arrive in the Rewuu inbox.

This repository holds the public connector metadata for Rewuu's remote MCP
server: the Agent Plugins and Cursor plugin manifests, the MCP configuration,
the skill instructions and the logo. It contains no application code. The
hosted service at [rewuu.com](https://rewuu.com) is proprietary.

## Connect

The server is remote Streamable HTTP at `https://rewuu.com/mcp` and uses
OAuth 2.1. Sign in to Rewuu as the business owner and allow the connection.
There is nothing to install and no API key to paste. A connection lasts 90
days; the owner allows it again after that.

### Cursor

Add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rewuu": {
      "url": "https://rewuu.com/mcp"
    }
  }
}
```

Cursor discovers the OAuth metadata from the server. This repository's
`.cursor-plugin/plugin.json` points to `mcp.json`, the skill and the logo.

### Claude Code

```bash
claude mcp add --transport http rewuu https://rewuu.com/mcp
```

Then sign in from `/mcp` inside Claude Code.

### Codex

```bash
codex mcp add rewuu --url https://rewuu.com/mcp
codex mcp login rewuu
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "rewuu": {
      "type": "http",
      "url": "https://rewuu.com/mcp"
    }
  }
}
```

### Other MCP clients

Add `https://rewuu.com/mcp` as a remote Streamable HTTP server, then sign in
to Rewuu as the business owner in the browser and allow the connection.
Setup guides for Claude, ChatGPT, Antigravity, Cursor, VS Code and Codex are
at [rewuu.com/docs/connecting-an-ai-assistant](https://rewuu.com/docs/connecting-an-ai-assistant).

## What the assistant can do

- Make and publish a form, and return its link to share.
- List the business's forms with their links, status and settings.
- Read the original conversations customers had, with every question and the
  customer's answers as written.
- List rule sets and read their rules; add a rule when the owner allows it.
- Send an event that can start a conversation, and return the link when one
  starts.

The assistant cannot change or delete forms, conversations or rules the
business wrote. The MCP connector does not expose the contact details a
customer chose to share beside their answers, and a conversation a customer
withdrew is not returned.

## Files

- `plugin.json` — Agent Plugins 1.0.0 manifest.
- `.claude-plugin/plugin.json` — Claude Code plugin manifest.
- `.cursor-plugin/plugin.json` — Cursor plugin manifest.
- `gemini-extension.json` — Gemini CLI and Antigravity extension manifest.
- `mcp.json` — Agent Plugins MCP configuration.
- `.mcp.json` — project MCP configuration for Claude Code.
- `server.json` — the official MCP Registry entry for `com.rewuu/mcp` 1.0.0.
- `skills/rewuu-feedback/SKILL.md` — skill instructions.
- `assets/logo.png` — the Rewuu mark.
- `assets/logo-400.png` — 400×400 opaque logo for marketplaces.

## Registry and directory

The server is published in the official MCP Registry as `com.rewuu/mcp`
version `1.0.0`; `server.json` is the same metadata. Glama lists the connector
at [glama.ai/mcp/connectors/com.rewuu/mcp](https://glama.ai/mcp/connectors/com.rewuu/mcp).

## Links

- [Rewuu](https://rewuu.com)
- [The MCP connector](https://rewuu.com/integrations/mcp)
- [Connecting an AI assistant](https://rewuu.com/docs/connecting-an-ai-assistant)
- [Rewuu API](https://rewuu.com/docs/api)

## License

The MIT license in this repository covers only its configuration and
documentation files. The hosted Rewuu service at `https://rewuu.com` is
proprietary and is not covered.
