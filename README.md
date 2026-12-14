# PyPI Latest Package Version Updates Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://pypi.org/rss/updates.xml` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/pypi-latest-releases
- **Apify Actor ID:** `furkan_orbeyi/pypi-latest-releases`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-pypi-latest-releases": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/pypi-latest-releases"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "dbx-tools-graphiti 0.11.70",
  "link": "https://pypi.org/project/dbx-tools-graphiti/0.11.70/",
  "updated": "Mon, 14 Dec 2026 21:25:26 GMT",
  "summary": "Unified Graphiti REST, MCP, model routing, and PostgreSQL graph runtime",
  "_sourceUrl": "https://pypi.org/rss/updates.xml",
  "_extractedAt": "2026-12-14T21:25:40.538Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~pypi-latest-releases/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
