# 198008 — Free Crypto Trading & Optimization Tools

[![Live site](https://img.shields.io/badge/live-198008.xyz-2ea44f)](https://198008.xyz)
[![API](https://img.shields.io/badge/API-api.198008.xyz-blue)](https://api.198008.xyz/openapi.json)
[![Solver price](https://img.shields.io/badge/solver-%240.01%20USDC%2Fcall-orange)](https://198008.xyz/optimizer/)
[![Signup](https://img.shields.io/badge/signup-none-lightgrey)](https://198008.xyz)

Free, no-signup tools built from running a real grid-trading bot, plus a
pay-per-call optimization API that AI agents and developers can use without
creating an account or managing an API key.

**Live site: https://198008.xyz**

## Free tools

| Tool | What it does |
|---|---|
| [Grid Trading Calculator](https://198008.xyz/grid-calculator/) | Per-grid profit after fees, margin occupied, worst-case stop-loss, and break-even grid spacing |
| [Funding Rate Monitor](https://198008.xyz/funding-rates/) | Live perpetual funding rates for major pairs (BTC, ETH, DOGE, SOL and more) from public exchange APIs |
| [Packing & Route Optimizer](https://198008.xyz/optimizer/) | In-browser 2D bin-packing demo (MaxRects heuristic) — the same solver engine as the API below |
| [Guides](https://198008.xyz/guides/) | [Grid parameters](https://198008.xyz/guides/grid-trading-guide/) · [Funding rates](https://198008.xyz/guides/funding-rate-guide/) · [MaxRects bin packing](https://198008.xyz/guides/bin-packing-guide/) · [Grid vs DCA](https://198008.xyz/guides/grid-vs-dca/) |

## Solver API for agents and developers

The packing/route engine is available as a pay-per-call API:
**$0.01 USDC per call via the x402 protocol on Base —
no signup, no API key.** An unpaid request returns HTTP `402` with the payment
terms; an x402-capable client signs a USDC payment authorization, retries, and
gets the result. The payer needs no gas token — settlement is handled for them.

| Endpoint | Description | Price |
|---|---|---|
| `POST https://api.198008.xyz/solve/pack` | 2D bin packing (MaxRects): bin size + item list → placements & utilization | $0.01 USDC |
| `POST https://api.198008.xyz/solve/route` | Route planning (TSP nearest-neighbor + 2-opt): points → optimized visiting order & total distance | $0.01 USDC |
| `GET https://api.198008.xyz/healthz` | Health check | Free |
| `GET https://api.198008.xyz/openapi.json` | OpenAPI 3.0 specification | Free |

### Try the free endpoints

```bash
curl https://api.198008.xyz/healthz
curl https://api.198008.xyz/openapi.json
```

### See the payment terms (returns HTTP 402)

```bash
curl -i -X POST https://api.198008.xyz/solve/pack \
  -H 'Content-Type: application/json' \
  -d '{"bin":{"w":100,"h":100},"items":[{"w":40,"h":30},{"w":25,"h":25},{"w":60,"h":20}]}'
```

The `402` response carries the x402 payment requirements (amount, network,
asset, pay-to address). Any x402 client library can then sign the payment and
retry the same request automatically — that retry returns `200` with the
placements and bin utilization.

### Route example

```bash
curl -i -X POST https://api.198008.xyz/solve/route \
  -H 'Content-Type: application/json' \
  -d '{"points":[[0,0],[10,4],[3,9],[12,12],[5,2]]}'
```

Returns the optimized visiting order and total distance after payment.

### Notes and limits

- Both solvers are **heuristics**: MaxRects packing and nearest-neighbor + 2-opt
  routing are fast and usually near-optimal for small/medium inputs, but they do
  not guarantee a provably optimal solution.
- This is a small independent service, offered as-is with no SLA. Check
  `/healthz` before wiring it into anything critical, and cache results where
  you can — identical inputs give identical outputs.
- Price is per call, not per item/point, within reasonable input sizes.

## Why this exists

Grid bots live or die on three numbers most people skip: fee drag per round
trip, margin locked by all open grids, and the loss if price breaks out of the
range. The calculator shows all three before you place an order. The solver API
exists because the same packing/routing code turned out to be useful to other
agents, and x402 makes charging a cent per call practical without accounts.

## Disclaimer

Tools and guides are for education only and are **not financial advice**.
Grid trading with leverage can lose more than the per-grid profits suggest;
run your own numbers and size positions accordingly.
