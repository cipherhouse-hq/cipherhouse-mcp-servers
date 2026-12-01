# CipherHouse MCP Servers (Crypto Security & Base/Hyperliquid Telemetry)

Production **Remote Model Context Protocol (MCP)** servers powered by [CipherHouse](https://apify.com/cipherhouse) Pay-Per-Event (PPE) Actors on Apify's hosted MCP gateway (`mcp.apify.com`). Connect directly from **Claude Desktop, Cursor, Claude Code, Windsurf, or n8n** with zero local installation and zero third-party exchange/RPC API keys.

Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io) and compatible with [Glama MCP Servers](https://glama.ai/mcp/servers).

---

## Live Remote MCP Servers

### 1. Multichain Token Security Audit MCP
- **Official Registry ID:** `io.github.cipherhouse-hq/multichain-token-security-audit`
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.apify.com/?actors=cipherhouse/multichain-token-security-audit`
- **Apify Store:** https://apify.com/cipherhouse/multichain-token-security-audit
- **Live Web App:** https://cipherhouse-tokenguard.pages.dev/
- **Capabilities:** Pre-trade token security audit across **Base, Ethereum, Arbitrum, BSC, Polygon, Optimism, Avalanche, and Solana (SPL & Token-2022)** — honeypot simulation, buy/sell swap tax detection, freeze/mint/permanent-delegate authority checks, DEX LP depth, constant-product slippage estimates, and fail-closed `ALLOW / CAUTION / BLOCK` verdicts.
- **Pricing:** Pay-Per-Event (`$0.005` start + `$0.01`/token; works on Apify's free `$5/mo` tier with `maxTotalChargeUsd` spending cap).

### 2. Hyperliquid Funding & Base Tokenized Stock Spread MCP
- **Official Registry ID:** `io.github.cipherhouse-hq/hyperliquid-funding-and-stock-spread`
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.apify.com/?actors=cipherhouse/hyperliquid-funding-and-stock-spread`
- **Apify Store:** https://apify.com/cipherhouse/hyperliquid-funding-and-stock-spread
- **Live Web App:** https://cipherhouse-stocks.pages.dev/
- **Capabilities:** Real-time **Hyperliquid** perpetual funding carry screener (235+ markets, OI-weighted APR, 24h volume & direction filters) and **24/7 Base B20 (ERC-8056) tokenized stock** DEX-vs-Chainlink NAV depeg & PoolGuard slippage radar (NVDAc, AAPLc, TSLAx, SNDKc 8x multiplier normalization, after-hours depeg flags).
- **Pricing:** Pay-Per-Event (`$0.005` start + `$0.002`/Hyperliquid perp + `$0.01`/Base stock; works on Apify's free `$5/mo` tier).

---

## Quick Setup (Claude Desktop / Cursor / Claude Code)

Obtain a free Apify API token at [console.apify.com](https://console.apify.com/account/integrations) (`$5/mo` free usage included) and add either or both remote MCP servers to your client config:

```json
{
  "mcpServers": {
    "cipherhouse-token-audit": {
      "type": "streamable-http",
      "url": "https://mcp.apify.com/?actors=cipherhouse/multichain-token-security-audit",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "cipherhouse-funding-stock-spread": {
      "type": "streamable-http",
      "url": "https://mcp.apify.com/?actors=cipherhouse/hyperliquid-funding-and-stock-spread",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Combined Endpoint (Both Tools in One Connection)
```
https://mcp.apify.com/?actors=cipherhouse/multichain-token-security-audit,cipherhouse/hyperliquid-funding-and-stock-spread
```

## Example Prompts
- *"Audit Base token `0x...` for honeypot risk, sell taxes, and safe max trade size under 50 bps slippage."*
- *"Screen Hyperliquid perps with |Funding APR| >= 30% and 24h volume >= $1M, plus flag any Base B20 tokenized stock trading >50 bps off Chainlink NAV."*

---

## Korea Data MCP Servers

### Korea National Assembly Bills (English)
- **Official Registry ID:** `io.github.cipherhouse-hq/korea-national-assembly-bills`
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.apify.com/?tools=cipherhouse/korea-national-assembly-bills`
- **Apify Store:** https://apify.com/cipherhouse/korea-national-assembly-bills
- **Data:** Korean National Assembly member-sponsored bills with English topic tags, committee, stage and result. $0.003 per bill.
- **Claude Code:** `claude mcp add --transport http korea-national-assembly-bills "https://mcp.apify.com/?tools=cipherhouse/korea-national-assembly-bills"`
- **Example prompt:** *"What AI or crypto bills were proposed in Korea in the last 7 days?"*

### Bank of Korea ECOS Macro Data (English)
- **Official Registry ID:** `io.github.cipherhouse-hq/korea-bok-ecos-macro-data`
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.apify.com/?tools=cipherhouse/korea-bok-ecos-macro-data`
- **Apify Store:** https://apify.com/cipherhouse/korea-bok-ecos-macro-data
- **Data:** Bank of Korea base rate, GDP, M2, balance of payments, reserves, price and sentiment series in English. $0.003 per observation.
- **Claude Code:** `claude mcp add --transport http korea-bok-ecos-macro-data "https://mcp.apify.com/?tools=cipherhouse/korea-bok-ecos-macro-data"`
- **Example prompt:** *"Show Korea's base rate and M2 for the last 6 periods."*

## Security & License
- 100% read-only market analytics and pre-trade risk telemetry — never custodies funds or executes trades.
- Licensed under the [MIT License](./LICENSE).