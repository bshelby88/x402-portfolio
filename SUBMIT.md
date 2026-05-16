# Distribution Runbook — getting the 7 services indexed

Most of the listings below take 2-5 minutes each. Order is roughly by reach.

## 1. x402.org/ecosystem (Google Form, ~5 min × 7)

Submit each service separately to the official ecosystem form:

**Form:** https://docs.google.com/forms/d/e/1FAIpQLSc2rlaeH31rZpJ_RFNL7egxi9fYTEUjW9r2kwkhd2pMae2dog/viewform

Use the field values below for each service. Single-wallet attribution: `0x9e6A0CE78Bb2915d0758cc6A1cE8eA77f1B71770`. Network: `Base mainnet` (`eip155:8453`). Operator: `Royal Agentic Enterprises` / `Bryant Shelby` / `jadedfocus@gmail.com`.

### TradingAgents x402

- **Name:** TradingAgents x402
- **URL:** https://tradingagents-x402.fly.dev
- **Source:** https://github.com/bshelby88/tradingagents-x402
- **Description:** Multi-agent LLM ticker consensus. Five specialist analysts (fundamentals, sentiment, news, technical) plus bullish-vs-bearish researcher debate, trader synthesis, risk-management review, and portfolio-manager final BUY/HOLD/SELL decision. Powered by TauricResearch/TradingAgents (arXiv:2412.20138). Pay $1.00 USDC, get a full multi-agent rec with confidence and per-agent reports.
- **Pricing:** $1.00 USDC per call

### Sentry Forge x402

- **Name:** Sentry Forge x402
- **URL:** https://sentry-forge-x402.fly.dev
- **Source:** https://github.com/bshelby88/sentry-forge-x402
- **Description:** Consumer-debt dispute pack generator. One paid call returns an 8-file pack: collector dispute letter, original-creditor dispute letter, CFPB complaints (collector + creditor), credit-bureau disputes, court-records search guide, action checklist, evidence inventory. FDCPA/FCRA-grounded; validated against real cases.
- **Pricing:** $0.50 USDC per call

### Royal Ruby x402

- **Name:** Royal Ruby x402
- **URL:** https://royal-ruby-x402.fly.dev
- **Source:** https://github.com/bshelby88/royal-ruby-x402
- **Description:** US consumer-rights law citation lookup. Returns citations + plain-English summaries of FCRA, FDCPA, TILA, state UDAP statutes, debt-collection rules, credit-reporting timelines, statute-of-limitations by state. Information-only — not legal advice. Useful for paralegals, journalists, dispute-letter bots.
- **Pricing:** $0.05 USDC per call

### Vault Pro x402

- **Name:** Vault Pro x402
- **URL:** https://vault-pro-x402.fly.dev
- **Source:** https://github.com/bshelby88/vault-pro-x402
- **Description:** Obsidian project + agent scaffolder. Two routes (scaffold-project, scaffold-agent), each returning complete markdown (frontmatter + Goal + Success criteria + Decomposition table + Hermes coordination notes) fitted to the Vault Pro 70-Templates structure.
- **Pricing:** $0.05 USDC per call

### Nano Banana x402

- **Name:** Nano Banana x402
- **URL:** https://nanobanana-x402.fly.dev
- **Source:** https://github.com/bshelby88/nanobanana-x402
- **Description:** Paid Gemini image generation. Wraps gemini-3.1-flash-image-preview with x402 micropayments. Two routes: generate-from-prompt and edit-existing-image. Returns base64 PNG. Supports 10 aspect ratios.
- **Pricing:** $0.02 USDC per call

### Power Pack x402

- **Name:** Power Pack x402
- **URL:** https://power-pack-x402.fly.dev
- **Source:** https://github.com/bshelby88/power-pack-x402
- **Description:** Outreach email scorer (Claude Haiku 4.5). Scores subject + body quality, predicted open rate, spam risk, tone, length, personalization, CTA clarity. Returns top-3 specific improvements + rewritten subject. Useful for sales/marketing/recruiting AI agents that need QA before sending.
- **Pricing:** $0.01 USDC per call

### SupraPack x402

- **Name:** SupraPack x402
- **URL:** https://suprapack-x402.fly.dev
- **Source:** https://github.com/bshelby88/suprapack-x402
- **Description:** Claude skill discovery over a 531-skill curated bundle. Keyword search returns top matching skills with full markdown content, quality score, categories, source repo. Optional filters: min_quality, categories array, limit. Useful for AI agents that need to discover and load specialized skills on-demand without bundling the full 15 MB skill library.
- **Pricing:** $0.01 USDC per call

## 2. PRs already filed (track for merge)

- xpaysh/awesome-x402 → https://github.com/xpaysh/awesome-x402/pull/381
- michielpost/x402-dev → https://github.com/michielpost/x402-dev/pull/26

## 3. Daily reliability

GitHub Actions cron `x402 daily Bazaar self-ping` (in `bshelby88/tradingagents-x402`) runs at 09:37 UTC, verifies all 7 endpoints are mainnet-correct, and emails on drift.

## 4. Twitter / X launch thread (draft below)

Post manually or schedule via Blotato. Pinned tweet candidate.

> **Tweet 1** (lead):
> Shipped 7 paid x402 APIs in one week. All on Base mainnet, real USDC, agent-discoverable via the x402 Bazaar. No accounts, no API keys, no human in the loop.
>
> Portfolio → https://bshelby88.github.io/x402-portfolio/
>
> Thread 👇
>
> **Tweet 2:**
> TradingAgents x402 → $1.00 USDC per ticker. Multi-agent LLM consensus (fundamentals + sentiment + news + technical + debate + risk + portfolio manager). Powered by TauricResearch/TradingAgents.
> https://tradingagents-x402.fly.dev
>
> **Tweet 3:**
> Sentry Forge x402 → $0.50 USDC per call. Generates an 8-file consumer-debt dispute pack (FDCPA/FCRA collector letters, CFPB complaints, bureau disputes, action checklist, evidence inventory).
> https://sentry-forge-x402.fly.dev
>
> **Tweet 4:**
> Royal Ruby x402 → $0.05 USDC per call. US consumer-rights law citations (FCRA, FDCPA, TILA, state UDAP, debt-collection). Information-only, not legal advice. For paralegals and dispute-letter bots.
> https://royal-ruby-x402.fly.dev
>
> **Tweet 5:**
> Vault Pro x402 → $0.05 USDC per call. Obsidian project + agent scaffolder. Returns full markdown templates with frontmatter, decomposition tables, and Hermes coordination notes.
> https://vault-pro-x402.fly.dev
>
> **Tweet 6:**
> Nano Banana x402 → $0.02 USDC per call. Paid Gemini image generation (generate or edit). gemini-3.1-flash-image-preview, 10 aspect ratios.
> https://nanobanana-x402.fly.dev
>
> **Tweet 7:**
> Power Pack x402 → $0.01 USDC per call. Outreach email scorer (Claude Haiku 4.5). Scores subject/body/open rate/spam/CTA, returns concrete fixes + rewritten subject.
> https://power-pack-x402.fly.dev
>
> **Tweet 8:**
> SupraPack x402 → $0.01 USDC per call. Claude skill discovery over 531 curated skills. No LLM cost = 99.9% gross margin. Built for agents that need to load specialized skills on demand.
> https://suprapack-x402.fly.dev
>
> **Tweet 9** (close):
> Everything ships from one wallet (0x9e6A...71770), one architecture (`@x402/express` + CDP facilitator), one repo per service. Sources: https://github.com/bshelby88
>
> If you build agents, try one. Settles in ~2 seconds.

## 5. Community posts (optional)

- Coinbase Discord — `#x402` channel (use Tweet 1 as anchor)
- A2A / x402 Foundation Telegram
- Reddit `/r/x402` (only if it exists — check first, posting to a non-existent sub fails silently)
