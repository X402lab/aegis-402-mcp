# AEGIS-402 — Base DeFi Risk & Security MCP Server (x402)

**AEGIS-402** is a self-hosted **Model Context Protocol (MCP)** and **HTTP 402 (x402)** data server settling in **USDC on Base (`eip155:8453`)**.

[![M8ven Score](https://m8ven.ai/badge/mcp/x402lab-aegis-402-mcp-2dt8u7?v=822bdcf3d49a006d3d150bbc8c534085)](https://m8ven.ai/mcp/x402lab-aegis-402-mcp-2dt8u7?s=readme)
Built for autonomous AI agents, trading bots, and DeFi workflows that need real-time risk data with **zero API keys, zero accounts, and instant per-call USDC micropayments**.

- **Official MCP Registry:** `com.trisferico.x402/aegis-402`
- **MCP Endpoint (Streamable HTTP):** `https://x402.trisferico.com/mcp`
- **LLM / Agent Discovery:** `https://x402.trisferico.com/llms.txt`
- **x402 Manifest:** `https://x402.trisferico.com/.well-known/x402.json`
- **Network & Asset:** Base (`eip155:8453`) · USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)

> Discovery (`/llms.txt`, `/.well-known/x402.json`) and MCP `tools/list` are **free**. Paid endpoints settle per call ($0.005–$0.015 USDC) via HTTP 402.

---

## Available Endpoints

| Endpoint | Purpose | Payment |
| :--- | :--- | :--- |
| `GET /v1/base-risk` | Live Base L2 DeFi liquidation risk queues (Aave V3, Morpho Blue, Moonwell) | x402 USDC (Base) |
| `GET /v1/preflight-veto` | Pre-execution transaction & token risk veto check before signing | x402 USDC (Base) |
| `GET /v1/token-audit` | ERC-20 contract & anti-honeypot security signals (Base / Polygon) | x402 USDC (Base) |
| `GET /v1/web-to-md` | Clean URL-to-Markdown extraction for autonomous agents | x402 USDC (Base) |

---

## Connect via MCP (Streamable HTTP)

Add AEGIS-402 to any MCP-compatible client (Claude Desktop, Cursor, Windsurf, custom agent frameworks):

```json
{
  "mcpServers": {
    "aegis-402": {
      "type": "streamable-http",
      "url": "https://x402.trisferico.com/mcp"
    }
  }
}
```

---

## Quick Test (x402 HTTP 402 Flow)

```bash
# 1. Free discovery
curl -s https://x402.trisferico.com/llms.txt

# 2. Request a paid route (returns HTTP 402 with Base USDC payment requirements)
curl -i https://x402.trisferico.com/v1/base-risk
```

Any x402-compatible agent wallet (`@x402/fetch`, Coinbase AgentKit, or EIP-3009 signer) automatically handles the `402 Payment Required` challenge, signs the USDC authorization on Base, and receives the JSON payload in a single round-trip.

---

## License

MIT
