# Tagshop AI — MCP Server

Generate AI images, videos, voiceovers and avatar videos directly from your AI assistant (Claude, Cursor, Gemini CLI, and more).

## One-click Install

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=tagshop-ai&config=eyJ0YWdzaG9wLWFpIjp7InVybCI6Imh0dHBzOi8vdGFnc2hvcC5haS9tY3AiLCJ0eXBlIjoiaHR0cCJ9fQ==)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-tagshop-team-mcp-68ea0ec4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-tagshop-team-mcp-68ea0ec4)


## Install by Client

### Gemini CLI
```bash
gemini extensions install github.com/Tagshop-Team/mcp
```

### Claude Code
```bash
claude mcp add tagshop-ai --transport http https://tagshop.ai/mcp
```

### Cursor
Go to **Settings → MCP → Add Server** and enter:
```
https://tagshop.ai/mcp
```

Or add manually to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "tagshop-ai": {
      "url": "https://tagshop.ai/mcp",
      "type": "http"
    }
  }
}
```

### Claude Desktop
Add to your `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "tagshop-ai": {
      "url": "https://tagshop.ai/mcp",
      "type": "http"
    }
  }
}
```

### Glama / Other MCP Clients
MCP Server URL: `https://tagshop.ai/mcp`

## Available Tools

| Tool | Description |
|------|-------------|
| `what_can_i_create` | Discover available creation tools |
| `generate_text_to_image` | Generate image from text prompt |
| `generate_image_to_image` | Transform an existing image |
| `generate_text_to_video` | Generate video from text prompt |
| `generate_image_to_video` | Animate a still image |
| `generate_voiceover` | Generate AI voiceover from script |
| `generate_avatar_video` | Generate avatar video with lip-sync |
| `list_models` | Browse models and credit costs |
| `get_credits` | Check credit balance |
| `list_assets` | Browse previously generated assets |
| `upload_image` | Upload a reference image |

## Authentication

This MCP server uses OAuth 2.0. When you connect for the first time, your client will redirect you to [tagshop.ai](https://tagshop.ai) to sign in.

## Links

- [Website](https://tagshop.ai)
- [Documentation](https://tagshop.ai/docs)
- [Sign Up](https://tagshop.ai/app/signup)
