---
name: complementary-plugins
description: List and install plugins that complement site-skill-builder: browser-data-capture, unofficial-mcp-builder. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `site-skill-builder` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `browser-data-capture` | `danielrosehill` | Streamline programmatic data ingestion against sites and apps that don't ship a documented API — capture network traffic (HAR, mitmproxy, or live tab… | https://github.com/danielrosehill/Claude-Browser-Data-Capture-Plugin |
| `unofficial-mcp-builder` | `danielrosehill` | Author and maintain unofficial MCP servers for third-party APIs that don't ship one | https://github.com/danielrosehill/Unofficial-MCP-Builder-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install browser-data-capture@danielrosehill
   claude plugins install unofficial-mcp-builder@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- browser-data-capture maps an undocumented API, unofficial-mcp-builder builds an MCP server from it, site-skill-builder builds skills for sites with no API.
