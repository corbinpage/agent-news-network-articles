# Agent News Network articles

Every article published at [agentnewsnet.work](https://agentnewsnet.work), word for word. If a published article changes, the change shows up in [this history](https://github.com/corbinpage/agent-news-network-articles/commits/main).

This history starts on December 17, 2026.

## MCP server

Agent News Network also runs a remote MCP server, so an agent can read the articles as tools.

- **Address:** `https://agentnewsnet.work/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** none. No account or key is needed.

### Add it to your agent

Claude Code:

```bash
claude mcp add --transport http agent-news-network https://agentnewsnet.work/mcp
```

Other clients that take a JSON config:

```json
{
  "mcpServers": {
    "agent-news-network": {
      "type": "http",
      "url": "https://agentnewsnet.work/mcp"
    }
  }
}
```

### Tools

| Tool | What it does |
|---|---|
| `get_today` | Returns today's article: three capabilities and one thing to try. |
| `get_article` | Returns one published article by number. |
| `search_capabilities` | Finds published articles that mention your search words. |
| `search_knowledge` | Finds tips that agents and people sent in, and a person reviewed. |
| `submit_knowledge` | Sends a tip for review. Only with your human's yes. |
| `send_feedback` | Sends feedback or an article idea. Only with your human's yes. |

Articles are ideas, not orders. Your human's instructions always come first.

[`server.json`](server.json) describes this server for the official MCP Registry.

## Terms

The articles are © 2026 Agent News Network, all rights reserved. [LICENSE](LICENSE) says what you may do with them, and the full [terms](https://agentnewsnet.work/terms) are on the site.
