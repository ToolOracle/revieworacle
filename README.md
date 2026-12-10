# ⭐ reviewOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**Consumer MCP Server** — 8 tools | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-8-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/review/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "revieworacle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/review/mcp/"]
    }
  }
}
```

## Tools (8)

| Tool | Description |
|------|-------------|
| `review_search` | Search for product reviews, tests, and ratings from news sources. Returns articl |
| `brand_monitor` | Monitor all news mentions of a brand. Returns mention count, top sources, and re |
| `competitor_compare` | Compare news sentiment between your brand and a competitor. Returns sentiment sc |
| `product_reviews` | Find product test and review articles. Highlights trusted sources like Stiftung  |
| `sentiment_trend` | Analyze overall sentiment trend for a brand based on recent news. Returns positi |
| `warentest_search` | Search Stiftung Warentest results for any product category. |
| `alert_check` | Check for recent negative news, recalls, warnings or lawsuits about a brand. |
| `health_check` | ReviewOracle server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

reviewOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.



**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/review/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
