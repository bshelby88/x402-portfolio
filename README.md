# Royal Agentic — x402 Portfolio

Thirteen production-live x402 paid HTTP APIs. All running on **Base mainnet** (`eip155:8453`) with the Coinbase CDP facilitator, real USDC settlement, and Bazaar discovery extensions. Single receive wallet: `0x7861DB4EfC14A1ed5dd8C96c528A3796560F1393`.

Every endpoint below was live-verified (HTTP 402 challenge observed) on 2026-09-10.

| Service | Endpoint | Price | What it does |
|---|---|---|---|
| [BriefSnap x402](https://briefsnap-x402.fly.dev) | `POST /api/summarize` \| `/api/extract-actions` \| `/api/eli5` \| `/api/compare-docs` | **$1.00** | Document briefing — summaries, action extraction, ELI5 rewrites, document comparison. |
| [Lingua x402](https://lingua-x402.fly.dev) | `POST /api/translate` | **$1.00** | Context-aware translation with register/tone control. |
| [Royal-Feel x402](https://royal-feel-x402.fly.dev) | `POST /api/lint-copy` \| `/api/batch-lint` | **$2.00** | Copy feel-linter: tone, spam-risk, CTA clarity + per-line rewrite suggestions. Batch endpoint for many variants. |
| [Dispute Forge x402](https://dispute-forge-x402.fly.dev) | `POST /api/dispute-pack` | **$0.75** | Full consumer-debt dispute pack (FDCPA/FCRA-grounded): collector + creditor letters, CFPB complaints, bureau disputes, evidence inventory. |
| [Sentry Forge x402](https://sentry-forge-x402.fly.dev) | `POST /api/dispute-pack` | **$0.50** | Monitoring-grade dispute pack variant — endpoint-assurance flavored, with verification checklist. |
| [TradingAgents x402](https://tradingagents-x402.fly.dev) | `POST /api/analyze-ticker` | **$0.05** | Multi-agent LLM ticker consensus — five specialist analysts + bullish/bearish debate + trader synthesis + risk review + portfolio-manager BUY/HOLD/SELL. |
| [Royal Ruby x402](https://royal-ruby-x402.fly.dev) | `POST /api/law-lookup` | **$0.05** | US consumer-rights law citation lookup (FCRA, FDCPA, TILA, state UDAP, reporting timelines). Information-only. |
| [Vault Pro x402](https://vault-pro-x402.fly.dev) | `POST /api/scaffold-project` \| `/api/scaffold-agent` | **$0.05** | Obsidian project + agent scaffolder — full markdown fitted to the Vault Pro 70-Templates structure. |
| [Contract Eye x402](https://contract-eye-x402.fly.dev) | `POST /api/analyze-contract` | **$0.05** | Smart-contract risk scan by address: proxy patterns, ownership, mint/upgrade hooks, approval surfaces. |
| [SupraPack x402](https://suprapack-x402.fly.dev) | `POST /api/find-skill` \| `/api/get-skill` | **$0.03** | Claude skill discovery over a 531-skill curated bundle. Returns matching skills with full markdown + quality score. |
| [NFT-Alpha x402](https://nft-alpha-x402.fly.dev) | `POST /api/nft-signal` | **$0.02** | NFT collection signal: floor momentum, holder concentration proxies, marketplace activity. |
| [Nano Banana x402](https://nanobanana-x402.fly.dev) | `POST /api/generate-image` \| `/api/edit-image` | **$0.01** | Paid Gemini image generation (`gemini-3.1-flash-image-preview`). Base64 PNG, 10 aspect ratios. |
| [Power Pack x402](https://power-pack-x402.fly.dev) | `POST /api/score-email` | **$0.01** | Outreach email scorer — subject/body quality, predicted open rate, spam risk, tone, CTA. Top-3 improvements + rewritten subject. |

## Try one (paid call)

x402 servers require a signed payment header. Easiest with a wallet-equipped client like [`x402-proxy`](https://github.com/cascade-protocol/x402-proxy):

```bash
npx x402-proxy https://suprapack-x402.fly.dev/api/find-skill \
  --body '{"query":"stripe webhook","limit":3}'
```

Or the official Python SDK:

```python
from x402 import x402Client
from x402.mechanisms.evm.exact import ExactEvmScheme

client = x402Client()
client.register("eip155:*", ExactEvmScheme(signer=my_signer))

resp = client.post(
    "https://power-pack-x402.fly.dev/api/score-email",
    json={"subject": "Quick question about your API rollout", "body": "Hey {{firstName}}, ..."},
)
```

## Discovery

Each endpoint emits a full **Bazaar discovery extension** in its 402 response, including:
- canonical `accepts` block (`scheme`, `network`, `amount`, `asset`, `payTo`)
- `extensions.bazaar.info` with input/output schemas and a worked example
- machine-readable JSON Schema for the request body

Agents browsing the [x402 Bazaar](https://www.x402.org/) (or registries like [x402scan](https://x402scan.com/)) auto-discover these endpoints by capability — no manual onboarding required.

To see a 402 challenge yourself:

```bash
curl -i -X POST https://royal-ruby-x402.fly.dev/api/law-lookup \
  -H 'content-type: application/json' \
  -d '{"query":"FCRA dispute"}'
```

The `x-payment-required` header is base64-encoded JSON. Decode it:

```bash
curl -s -D - -o /dev/null -X POST https://royal-ruby-x402.fly.dev/api/law-lookup \
  -H 'content-type: application/json' -d '{"query":"FCRA dispute"}' \
  | awk -F': ' '/^x-payment-required/ {print $2}' | tr -d '\r' | base64 -d
```

## Source

All service repos are public under https://github.com/bshelby88.

Contact: jadedfocus@gmail.com
