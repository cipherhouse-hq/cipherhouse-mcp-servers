# n8n Creator Hub Submission Package — CipherHouse Apify Templates

**Creator Brand:** CipherHouse (`https://apify.com/cipherhouse`)  
**Submission Portal:** https://n8n.io/creators  
**Brand Separation:** 100% CipherHouse crypto/DeFi infrastructure (zero QuietStack Labs overlap).  
**Security Audit:** Zero hardcoded API tokens, chat IDs, or webhook URLs in either JSON file.

---

## Template 1: Multichain Token Honeypot & Slippage Pre-Trade Gate (Apify -> Telegram / Slack)

- **File:** `token-honeypot-pretrade-gate.json`
- **Apify Actor:** `dDhcaFTzwmXzZidCI` (`cipherhouse/multichain-token-security-audit`)
- **Apify Store URL:** https://apify.com/cipherhouse/multichain-token-security-audit
- **Recommended Category:** `IT Ops` / `Crypto & Finance` / `Security`
- **Tags:** `Apify`, `Crypto`, `DeFi`, `Security`, `Base`, `Solana`, `Telegram`, `Slack`

### Short Summary (n8n Listing Card)
Automatically audit Base, Ethereum, Arbitrum, BSC, Polygon, Optimism, Avalanche, and Solana SPL/Token-2022 tokens for honeypots, swap taxes, freeze authorities, and AMM slippage before trading — with instant Telegram & Slack block alerts and a strict `$0.05` Apify spending cap.

### Full Description (Paste into n8n Creator Hub)
Protect trading bots, treasury automation, and DeFi desks from rug pulls, hidden sell taxes, Solana Token-2022 permanent-delegate traps, and thin-LP slippage.

This workflow accepts a webhook or manual list of token contracts/mints, runs the zero-API-key **CipherHouse Multichain Token Security Auditor** (`dDhcaFTzwmXzZidCI`) via `@apify/n8n-nodes-apify`, and enforces a fail-closed pre-trade gate:
- **BLOCK / CAUTION (`preTradeAction !== "ALLOW"` or `riskScore >= 50` or `isHoneypotOrFrozen === true`):** Fires immediate alerts to **Telegram** and **Slack** with risk score, taxes, LP depth, safe max-trade USD, and exact flags.
- **PASS (`ALLOW`):** Outputs a clean JSON execution payload for your downstream router or webhook caller.
- **Fail-Closed Error Branch:** If the Apify run fails or times out, sends a Telegram warning so no swap executes blindly.

### Cost & Prerequisites
- Install community node: `@apify/n8n-nodes-apify`
- Credentials: Apify API Token (works on Apify's free $5/mo tier — `$0.005` start + `$0.01`/token; `maxTotalChargeUsd` capped at `$0.05` per run), Telegram Bot API, Slack Bot Token.

---

## Template 2: Hyperliquid Funding Carry & Base Stock Spread Alert (Apify -> Telegram / Discord)

- **File:** `hyperliquid-funding-stock-spread-alert.json`
- **Apify Actor:** `av7CNm5P4MbvoI5zi` (`cipherhouse/hyperliquid-funding-and-stock-spread`)
- **Apify Store URL:** https://apify.com/cipherhouse/hyperliquid-funding-and-stock-spread
- **Recommended Category:** `Finance` / `Crypto & DeFi` / `Monitoring`
- **Tags:** `Apify`, `Crypto`, `Hyperliquid`, `Base`, `Trading Alerts`, `Telegram`, `Discord`

### Short Summary (n8n Listing Card)
Monitor 235+ Hyperliquid perpetual funding carry markets and 24/7 Base B20 tokenized stock DEX-vs-Chainlink NAV depeg spreads every 15 minutes — delivering zero-noise Telegram & Discord digests with a strict `$0.10` Apify spending cap.

### Full Description (Paste into n8n Creator Hub)
Stay ahead of extreme Hyperliquid perpetual funding carry regimes and after-hours Base Coinbase B20 tokenized stock depegs (with automatic ERC-8056 multiplier normalization and PoolGuard slippage limits).

Every 15 minutes (or on manual run), this workflow executes **CipherHouse Hyperliquid Funding & Base Stock Spread Monitor** (`av7CNm5P4MbvoI5zi`) via `@apify/n8n-nodes-apify`:
- Fetches top Hyperliquid perps with `|Funding APR| >= 25%` and `24h Volume >= $500K`.
- Fetches active Base B20 tokenized stock alerts (depegs, stale secondary pools, ERC-8056 non-1x multipliers, slippage traps) at your configured order size (`$10,000` default, `<= 50 bps` slippage guard).
- Formats a single concise Markdown digest and posts to **Telegram** and **Discord** only when actionable signals exist (zero-noise filter).
- Includes error-branch alerting to Telegram if an Apify run fails.

### Cost & Prerequisites
- Install community node: `@apify/n8n-nodes-apify`
- Credentials: Apify API Token (zero exchange API keys needed — `$0.005` start + `$0.002`/Hyperliquid perp + `$0.01`/Base stock; `maxTotalChargeUsd` capped at `$0.10`/run), Telegram Bot API, Discord Webhook URL.

---

## Pre-Submission Verification Checklist
- [x] Valid n8n v1 workflow JSON schema (`nodes`, `connections`, `settings`, `meta`, `tags`)
- [x] Official `@apify/n8n-nodes-apify.apify` node with exact Actor IDs (`dDhcaFTzwmXzZidCI`, `av7CNm5P4MbvoI5zi`)
- [x] Clean canvas Sticky Notes (3 per template: Setup Guide, Cost/Spending Cap, Gate & Error Handling)
- [x] Explicit `maxTotalChargeUsd` cap configured (`0.05` and `0.10`)
- [x] Dedicated `onError: "continueErrorOutput"` error handling wired to Telegram alert
- [x] Zero hardcoded secrets, API keys, chat IDs, or real webhook URLs
- [ ] Upload both JSONs & canvas screenshots to https://n8n.io/creators (can be handled via `growth-marketer` distribution or owner creator signup)
