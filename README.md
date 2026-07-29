# Vex Protocol — Agent API

Pay-per-call cryptocurrency and DeFi data for AI agents. USDC on Base via the x402 protocol. No API keys, no accounts, no signup — payment is authentication.

**Base URL:** `https://vexprotocol.up.railway.app`

## Overview

Vex Protocol gives AI agents on-demand access to:

- **Crypto market data** — live prices, market cap, 24h change, trending coins
- **DeFi analytics** — Total Value Locked (TVL), yields, stablecoin data, protocol details
- **Market intelligence** — Fear & Greed Index, AI-generated market analysis
- **Gas data** — current gas prices across major chains
- **x402 payments** — agents pay per call in USDC on Base, settled instantly, no accounts

## Quick Start

No install required — call the API directly over HTTP.

```bash
# Free — check the API is up
curl https://vexprotocol.up.railway.app/api/v1/health

# Free — see every endpoint and its price
curl https://vexprotocol.up.railway.app/api/v1/catalog

# Paid — without payment, returns 402 + a PAYMENT-REQUIRED header
curl -i https://vexprotocol.up.railway.app/api/v1/price/bitcoin

# Paid — with a valid x402 payment signature, returns data
curl https://vexprotocol.up.railway.app/api/v1/price/bitcoin \
  -H "PAYMENT-SIGNATURE: <signature from your x402 client>"
```

Most agent frameworks don't hand-roll the payment step — you point an x402-compatible client (e.g. `x402-fetch`, or a Coinbase x402 SDK) at the base URL and it handles the 402 → pay → retry cycle automatically.

**MCP support:** in progress. Today, wrap the REST endpoints below as tools in your framework of choice — they're plain JSON over HTTP and follow the same 402 pattern MCP tool-calling already expects.

## How Payment Works

```
1. Agent calls a paid endpoint with no payment header
2. API responds: HTTP 402, with a base64-encoded PAYMENT-REQUIRED header
3. Header decodes to a JSON challenge: price, network (Base mainnet), USDC
   contract address, destination wallet, and a payment window
4. Agent's x402 client signs and settles the USDC payment via the
   x402.org facilitator (free, Coinbase-hosted)
5. Agent retries the same request with a PAYMENT-SIGNATURE header
6. API returns the requested data
```

No database, no invoicing, no user accounts. Every call settles independently.

## Endpoints

### Free

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/health` | Health check |
| GET | `/api/v1/catalog` | All endpoints with current prices |
| GET | `/openapi.json` | Full OpenAPI 3.1 spec |
| GET | `/.well-known/x402` | x402 discovery endpoint (used by x402scan and similar crawlers) |
| GET | `/llms.txt` | Plain-text endpoint summary for LLM agents |

### Paid — Crypto Data

| Method | Path | Price | Description |
|---|---|---|---|
| GET | `/api/v1/price/{id}` | $0.01 | Current USD price for a coin |
| GET | `/api/v1/market-summary` | $0.05 | Top 20 coins by market cap: price, 24h change, volume |
| GET | `/api/v1/trending` | $0.05 | Top trending coins by search volume |
| GET | `/api/v1/fear-greed` | $0.10 | Fear & Greed Index (0–100) |
| GET | `/api/v1/market-analysis` | $0.25 | AI-generated market sentiment and key movers |

> `{id}` is the coin's CoinGecko ID, not its ticker — use `bitcoin`, not `BTC`; `ethereum`, not `ETH`; `solana`, not `SOL`.

### Paid — DeFi Data

| Method | Path | Price | Description |
|---|---|---|---|
| GET | `/api/v1/defi/tvl` | $0.05 | Top 10 chains by Total Value Locked |
| GET | `/api/v1/defi/yields` | $0.10 | High-yield pools (APY > 1%, TVL > $10M), ranked |
| GET | `/api/v1/stablecoins` | $0.10 | Top 10 stablecoins with peg deviation |
| GET | `/api/v1/defi/protocol/{slug}` | $0.05 | Details for a specific protocol (e.g. `uniswap`) |
| GET | `/api/v1/gas` | $0.05 | Current gas prices: Ethereum, Polygon, Base |

### Example: price lookup

```bash
curl https://vexprotocol.up.railway.app/api/v1/price/bitcoin \
  -H "PAYMENT-SIGNATURE: <proof>"
```

```json
{
  "success": true,
  "data": {
    "symbol": "bitcoin",
    "price_usd": 96543.21,
    "last_updated": "2026-07-29T10:15:00.000Z"
  }
}
```

### Example: market summary

```json
{
  "success": true,
  "data": {
    "coins": [
      {
        "rank": 1,
        "symbol": "btc",
        "name": "Bitcoin",
        "price_usd": 96543.21,
        "change_24h_pct": 2.14,
        "volume_24h_usd": 28500000000,
        "market_cap_usd": 1900000000000
      }
    ],
    "generated_at": "2026-07-29T10:15:00.000Z"
  }
}
```

### Example: Fear & Greed Index

```json
{
  "success": true,
  "data": {
    "value": 62,
    "classification": "Greed",
    "timestamp": "2026-07-29T00:00:00.000Z"
  }
}
```

## Integration Examples

### Python (requests)

```python
import requests

def call_vexprotocol(path):
    url = f"https://vexprotocol.up.railway.app{path}"
    response = requests.get(url)

    if response.status_code == 402:
        payment_header = response.headers.get("PAYMENT-REQUIRED")
        # Decode and pay via your x402 client, then get a signature back
        signature = process_x402_payment(payment_header)

        response = requests.get(url, headers={"PAYMENT-SIGNATURE": signature})

    return response.json()

btc = call_vexprotocol("/api/v1/price/bitcoin")
print(btc)
```

### TypeScript (Vercel AI SDK style tool)

```typescript
import { tool } from "ai";
import { z } from "zod";

const getCryptoPrice = tool({
  description: "Get current cryptocurrency price",
  parameters: z.object({
    id: z.string().describe("CoinGecko coin ID, e.g. bitcoin, ethereum"),
  }),
  execute: async ({ id }) => {
    const url = `https://vexprotocol.up.railway.app/api/v1/price/${id}`;
    const res = await fetch(url);

    if (res.status === 402) {
      const paymentRequired = res.headers.get("PAYMENT-REQUIRED");
      const signature = await payX402(paymentRequired); // your x402 client
      const paid = await fetch(url, {
        headers: { "PAYMENT-SIGNATURE": signature },
      });
      return paid.json();
    }

    return res.json();
  },
});
```

## Discovery

Agents and crawlers (e.g. x402scan) can discover the full catalog and payment terms programmatically:

- OpenAPI spec: `https://vexprotocol.up.railway.app/openapi.json`
- x402 discovery: `https://vexprotocol.up.railway.app/.well-known/x402`
- Plain-text summary: `https://vexprotocol.up.railway.app/llms.txt`

## Notes

- **No API keys, no accounts.** Payment via x402 is the only authentication.
- **Caching:** responses are cached briefly server-side (roughly 30–60s depending on endpoint) to keep response times fast and reduce upstream load.
- **Errors:** if an upstream data source is temporarily rate-limited, you'll get a `503` with `"error": "upstream_rate_limited"` — retry after a short delay.

## Support

- **Issues:** [GitHub Issues](https://github.com/Uuuuu77/vex-protocol/issues)
- **Discussions:** [GitHub Discussions](https://github.com/Uuuuu77/vex-protocol/discussions)

## Roadmap

- [ ] Native MCP server (published npm package)
- [ ] Bulk price lookups (multiple coins per call)
- [ ] Historical data endpoints
- [ ] Ticker-symbol resolution for `/price/{id}` (accept `BTC` as well as `bitcoin`)

## License

MIT — Vex Protocol © 2026

---

**Built for AI agents that need financial data without accounts, API keys, or billing dashboards.**
```
