# VexProtocol Agent API

Real-time cryptocurrency market data and DeFi analytics API designed for AI agents. Integrate with any LLM-powered agent framework using MCP (Model Context Protocol) or direct REST API calls.

## Overview

VexProtocol provides AI agents with instant access to:

- **Crypto Market Data**: Current prices, market cap, 24h changes, trending coins
- **DeFi Analytics**: Total Value Locked (TVL), yields, protocol information
- **Market Intelligence**: Fear & Greed Index, technical analysis, market summaries
- **Gas Data**: Real-time gas prices for major blockchains
- **Payment Integration**: x402 protocol for seamless agent-to-API payments

## Quick Start

### Option 1: Using MCP (Recommended for Claude & other MCP-compatible agents)

```bash
# Install MCP Server
npm install @vexprotocol/mcp-server

# Configure in your agent framework (Claude, etc.)
# Add to your MCP configuration:
{
  "mcpServers": {
    "vexprotocol": {
      "command": "node",
      "args": ["./node_modules/@vexprotocol/mcp-server/dist/index.js"],
      "env": {
        "VEXPROTOCOL_API_URL": "https://vexprotocol.up.railway.app"
      }
    }
  }
}
```

### Option 2: REST API (Direct HTTP calls)

```bash
# Get Bitcoin price
curl https://vexprotocol.up.railway.app/api/v1/price/BTC

# This returns a 402 Payment Required if you haven't paid
# Your agent framework should handle x402 payment protocol

# Get market summary
curl https://vexprotocol.up.railway.app/api/v1/market-summary
```

## API Endpoints

All paid endpoints require x402 payment (`$0.05` per call).

### Crypto Data Endpoints

#### `GET /api/v1/price/{symbol}`
Get current price and 24h change for a cryptocurrency.

**Parameters:**
- `symbol` (required): Cryptocurrency symbol (e.g., BTC, ETH, SOL)

**Example:**
```bash
curl https://vexprotocol.up.railway.app/api/v1/price/BTC
```

**Response (after payment):**
```json
{
  "success": true,
  "data": {
    "symbol": "BTC",
    "price": 43215.50,
    "change24h": 2.34,
    "marketCap": 850000000000
  }
}
```

#### `GET /api/v1/market-summary`
Get overall cryptocurrency market statistics.

**Example:**
```bash
curl https://vexprotocol.up.railway.app/api/v1/market-summary
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalMarketCap": 1200000000000,
    "totalVolume24h": 50000000000,
    "btcDominance": 52.5,
    "topGainer": "XYZ",
    "topLoser": "ABC"
  }
}
```

#### `GET /api/v1/trending`
Get currently trending cryptocurrencies.

#### `GET /api/v1/fear-greed`
Get the Crypto Fear & Greed Index (0-100 scale).

#### `GET /api/v1/market-analysis`
Get technical analysis and market insights.

### DeFi Analytics Endpoints

#### `GET /api/v1/defi/tvl`
Get Total Value Locked across DeFi protocols.

#### `GET /api/v1/defi/yields`
Get current yield opportunities.

#### `GET /api/v1/stablecoins`
Get stablecoin data and market information.

#### `GET /api/v1/defi/protocol/{slug}`
Get detailed information about a specific protocol.

**Parameters:**
- `slug` (required): Protocol identifier (e.g., aave, uniswap, lido)

### Utility Endpoints

#### `GET /api/v1/gas`
Get current gas prices for major blockchains.

#### `GET /api/v1/health` (FREE)
Check API health status.

#### `GET /openapi.json` (FREE)
Get the complete OpenAPI specification for the API.

## Payment Model

VexProtocol uses the **x402 Payment Protocol** for seamless agent payments:

- **Price**: $0.05 USD per paid endpoint call
- **Protocol**: x402 (agent-to-API payments)
- **Payment Method**: Agents handle payment through x402-compatible wallets
- **Automatic Retry**: Agents automatically retry after successful payment
- **Free Endpoints**: Health and OpenAPI spec endpoints are always free

### How x402 Works

1. Agent calls a paid endpoint without payment
2. API responds with HTTP 402 (Payment Required)
3. Agent framework detects 402 and initiates x402 payment
4. Payment is processed instantly (USDC on-chain)
5. Agent retries the request with payment proof
6. API returns data and processes payment

### For Agent Developers

```javascript
// Pseudocode: How your agent framework handles this

async function callVexProtocol(endpoint) {
  const response = await fetch(endpoint);
  
  if (response.status === 402) {
    // Payment required - agent framework handles this
    const paymentRequired = response.headers.get('PAYMENT-REQUIRED');
    const paymentProof = await initiateX402Payment(paymentRequired);
    
    // Retry with payment proof
    const result = await fetch(endpoint, {
      headers: { 'Authorization': `Bearer ${paymentProof}` }
    });
    
    return await result.json();
  }
  
  return await response.json();
}
```

## Integration Examples

### Using Claude with MCP

```json
{
  "name": "claude-3-5-sonnet",
  "settings": {
    "mcpServers": {
      "vexprotocol": {
        "command": "npx",
        "args": ["@vexprotocol/mcp-server"]
      }
    }
  }
}
```

Then use in Claude:

```
I need to check Bitcoin's current price and market sentiment.
```

Claude will automatically:
1. Call `get_crypto_price` tool with symbol "BTC"
2. Receive 402 Payment Required
3. Process x402 payment
4. Retry and get the price data
5. Call `get_fear_greed_index` for sentiment
6. Synthesize the information for you

### Using OpenAI Function Calling

```python
import requests
import json

def call_vexprotocol(endpoint, symbol=None):
    url = f"https://vexprotocol.up.railway.app{endpoint}"
    
    if symbol:
        url = url.replace("{symbol}", symbol)
    
    response = requests.get(url)
    
    if response.status_code == 402:
        # Handle x402 payment
        payment_header = response.headers.get('PAYMENT-REQUIRED')
        # Your agent framework processes payment here
        payment_proof = process_x402_payment(payment_header)
        
        # Retry with payment
        response = requests.get(
            url,
            headers={'Authorization': f'Bearer {payment_proof}'}
        )
    
    return response.json()

# Get Bitcoin price
btc_data = call_vexprotocol("/api/v1/price/BTC")
print(btc_data)
```

### Using Vercel AI SDK

```typescript
import { openai } from "@ai-sdk/openai";
import { tool } from "ai";
import { z } from "zod";

const tools = {
  getCryptoPrice: tool({
    description: "Get current cryptocurrency price",
    parameters: z.object({
      symbol: z.string().describe("Crypto symbol (BTC, ETH, etc)"),
    }),
    execute: async ({ symbol }) => {
      const response = await fetch(
        `https://vexprotocol.up.railway.app/api/v1/price/${symbol}`
      );
      
      if (response.status === 402) {
        // Handle x402 payment through your framework
        throw new Error("Payment required - x402");
      }
      
      return response.json();
    },
  }),
};
```

## OpenAPI Specification

The complete OpenAPI spec is available at:

```
https://vexprotocol.up.railway.app/openapi.json
```

This includes:
- Full endpoint documentation
- Parameter definitions
- Response schemas
- Payment information (x402 metadata)
- Example requests

## Authentication

VexProtocol uses **x402 Payment Protocol** for authentication:

- No API keys required
- No accounts or sign-ups
- Pay per call, only for paid endpoints
- Instant payments via blockchain

## Monitoring & Status

- **API Status**: https://vexprotocol.up.railway.app/api/v1/health
- **Uptime**: 99.9% SLA
- **Response Time**: < 200ms average

## Support

- **Documentation**: [GitHub Wiki](https://github.com/Uuuuu77/vexprotocol-agent-api/wiki)
- **Issues**: [GitHub Issues](https://github.com/Uuuuu77/vexprotocol-agent-api/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Uuuuu77/vexprotocol-agent-api/discussions)

## Rate Limiting

Current rate limits (per agent session):
- **Free endpoints**: 100 requests/minute
- **Paid endpoints**: 10 requests/minute (after payment)

Contact support for higher limits.

## Pricing

| Endpoint | Price | Use Case |
|----------|-------|----------|
| `/api/v1/price/{symbol}` | $0.05 | Single crypto price lookup |
| `/api/v1/market-summary` | $0.05 | Overall market state |
| `/api/v1/trending` | $0.05 | Discover trending tokens |
| `/api/v1/fear-greed` | $0.05 | Market sentiment |
| `/api/v1/market-analysis` | $0.05 | Technical analysis |
| `/api/v1/defi/tvl` | $0.05 | DeFi metrics |
| `/api/v1/defi/yields` | $0.05 | Yield opportunities |
| `/api/v1/stablecoins` | $0.05 | Stablecoin data |
| `/api/v1/defi/protocol/{slug}` | $0.05 | Protocol details |
| `/api/v1/gas` | $0.05 | Gas price data |
| `/api/v1/health` | FREE | API status |
| `/openapi.json` | FREE | Spec download |

## License

MIT - VexProtocol © 2024

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

## Roadmap

- [ ] WebSocket endpoints for real-time price feeds
- [ ] Bulk pricing endpoints (multiple symbols at once)
- [ ] Historical data endpoints
- [ ] Custom alerts and notifications
- [ ] Agent SDK for popular frameworks (LangChain, CrewAI, etc)

---

**Built with ❤️ for AI agents**

For agent developers who want to build financial intelligence into their AI systems.
