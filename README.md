# ClarityOne Publishing MCP Server

[![mcptry](https://mcptry.com/badge/org.clarityone/clarityone-publishing)](https://mcptry.com/servers/org.clarityone/clarityone-publishing)
[![M8ven Score](https://m8ven.ai/badge/mcp/benhassine-clarityone-clarityone-mcp-server-dc7yke?v=da499b4864921b4c6dc858066880ad94)](https://m8ven.ai/mcp/benhassine-clarityone-clarityone-mcp-server-dc7yke?s=readme)

Remote Model Context Protocol (MCP) server for **[ClarityOne Publishing](https://www.clarityone.org)**, providing read-only access to illustrated primary-source scripture translations, nondual classics, Free Books, original-script passages, and direct bookstore links.

## Remote Endpoint

- **Streamable HTTP URL:** `https://www.clarityone.org/mcp`
- **Authentication:** None required (public read-only endpoint)
- **Registry ID:** `org.clarityone/clarityone-publishing`
- **Discovery Files:**
  - `https://www.clarityone.org/llms.txt`
  - `https://www.clarityone.org/.well-known/agents.json`
  - `https://www.clarityone.org/.well-known/ucp`

## Available Tools (8 Read-Only Tools)

| Tool | Purpose |
|---|---|
| `search_books` | Find published editions by title, subject, language, or format |
| `get_book` | Read the public book record for a named edition |
| `list_free_books` | List Free Books and verified downloads |
| `read_free_book_excerpt` | Read a public excerpt or essay |
| `read_look_inside` | Read published sample chapter details and Look Inside PDF link |
| `get_primary_source` | Find a primary-source passage in its original script alongside English translation |
| `get_buy_options` | Find public edition pages, available formats, and current prices |
| `get_agent_purchase_spec` | Read SKU, verified pricing, and discovery metadata for a paid edition |

## Quick Connect

Add the remote Streamable HTTP endpoint to any MCP-compatible client:

```json
{
  "mcpServers": {
    "clarityone-publishing": {
      "url": "https://www.clarityone.org/mcp"
    }
  }
}
```

## About ClarityOne Publishing

ClarityOne Publishing is an independent publishing house in Belgium publishing illustrated primary-source editions of ancient scriptures, nondual classics, history, and contemplative writings directly from their original languages, alongside free editions for hospitals, hospices, prisons, schools, and shelters.

- Website: https://www.clarityone.org
- Contact: hello@clarityone.org
