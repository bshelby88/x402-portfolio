# Distribution Runbook — getting the 13 live services indexed

Most listings take 2-5 minutes each. Order is roughly by reach.
All prices below were live-verified from the services' own 402 challenges on 2026-09-10.
Single receive wallet: `0x7861DB4EfC14A1ed5dd8C96c528A3796560F1393`. Network: Base mainnet (`eip155:8453`). Operator: Royal Agentic Enterprises / Bryant Shelby / jadedfocus@gmail.com.

## 1. x402.org/ecosystem (Google Form, ~5 min × 13)

**Form:** https://docs.google.com/forms/d/e/1FAIpQLSc2rlaeH31rZpJ_RFNL7egxi9fYTEUjW9r2kwkhd2pMae2dog/viewform

### BriefSnap x402
- **Name:** BriefSnap x402
- **URL:** https://briefsnap-x402.fly.dev
- **Source:** https://github.com/bshelby88/briefsnap-x402
- **Description:** Document briefing for AI agents. Four paid routes: summarize, extract-actions, eli5, compare-docs. One call turns a long document into a brief with named action items.
- **Pricing:** $1.00 USDC per call

### Lingua x402
- **Name:** Lingua x402
- **URL:** https://lingua-x402.fly.dev
- **Source:** https://github.com/bshelby88/lingua-x402
- **Description:** Context-aware translation with register and tone control. Built for agents that need publication-quality localization without an account or pre-funded API key.
- **Pricing:** $1.00 USDC per call

### Royal-Feel x402
- **Name:** Royal-Feel x402
- **URL:** https://royal-feel-x402.fly.dev
- **Source:** https://github.com/bshelby88/royal-feel-x402
- **Description:** Copy feel-linter: tone, spam-risk, CTA clarity with per-line rewrite suggestions. Batch endpoint lints many variants in one call.
- **Pricing:** $2.00 USDC per call

### Dispute Forge x402
- **Name:** Dispute Forge x402
- **URL:** https://dispute-forge-x402.fly.dev
- **Source:** https://github.com/bshelby88/dispute-forge-x402
- **Description:** Full consumer-debt dispute pack generator (FDCPA/FCRA-grounded): collector + original-creditor letters, CFPB complaints, credit-bureau disputes, evidence inventory.
- **Pricing:** $0.75 USDC per call

### Sentry Forge x402
- **Name:** Sentry Forge x402
- **URL:** https://sentry-forge-x402.fly.dev
- **Source:** https://github.com/bshelby88/sentry-forge-x402
- **Description:** Monitoring-grade dispute pack variant with endpoint-assurance verification checklist. One paid call returns the full evidence-ready pack.
- **Pricing:** $0.50 USDC per call

### TradingAgents x402
- **Name:** TradingAgents x402
- **URL:** https://tradingagents-x402.fly.dev
- **Source:** https://github.com/bshelby88/tradingagents-x402
- **Description:** Multi-agent LLM ticker consensus. Five specialist analysts (fundamentals, sentiment, news, technical) plus bullish-vs-bearish debate, trader synthesis, risk review, portfolio-manager BUY/HOLD/SELL. Powered by TauricResearch/TradingAgents (arXiv:2412.20138).
- **Pricing:** $0.05 USDC per call

### Royal Ruby x402
- **Name:** Royal Ruby x402
- **URL:** https://royal-ruby-x402.fly.dev
- **Source:** https://github.com/bshelby88/royal-ruby-x402
- **Description:** US consumer-rights law citation lookup. FCRA, FDCPA, TILA, state UDAP statutes, debt-collection rules, reporting timelines, statute-of-limitations by state. Information-only.
- **Pricing:** $0.05 USDC per call

### Vault Pro x402
- **Name:** Vault Pro x402
- **URL:** https://vault-pro-x402.fly.dev
- **Source:** https://github.com/bshelby88/vault-pro-x402
- **Description:** Obsidian project + agent scaffolder. Two routes returning complete markdown (frontmatter, Goal, Success criteria, Decomposition table, Hermes coordination notes) fitted to the Vault Pro 70-Templates structure.
- **Pricing:** $0.05 USDC per call

### Contract Eye x402
- **Name:** Contract Eye x402
- **URL:** https://contract-eye-x402.fly.dev
- **Source:** https://github.com/bshelby88/contract-eye-x402
- **Description:** Smart-contract risk scan by address: proxy patterns, ownership, mint/upgrade hooks, approval surfaces. For agents doing on-chain due diligence.
- **Pricing:** $0.05 USDC per call

### SupraPack x402
- **Name:** SupraPack x402
- **URL:** https://suprapack-x402.fly.dev
- **Source:** https://github.com/bshelby88/suprapack-x402
- **Description:** Claude skill discovery over a 531-skill curated bundle. Returns matching skills with full markdown, quality score, categories, source repo. Filters: min_quality, categories, limit.
- **Pricing:** $0.03 USDC per call

### NFT-Alpha x402
- **Name:** NFT-Alpha x402
- **URL:** https://nft-alpha-x402.fly.dev
- **Source:** https://github.com/bshelby88/nft-alpha-x402
- **Description:** NFT collection signal: floor momentum, holder-concentration proxies, marketplace activity. One USDC-minimum call per collection.
- **Pricing:** $0.02 USDC per call

### Nano Banana x402
- **Name:** Nano Banana x402
- **URL:** https://nanobanana-x402.fly.dev
- **Source:** https://github.com/bshelby88/nanobanana-x402
- **Description:** Paid Gemini image generation (gemini-3.1-flash-image-preview). Generate from prompt or edit existing image. Returns base64 PNG, 10 aspect ratios.
- **Pricing:** $0.01 USDC per call

### Power Pack x402
- **Name:** Power Pack x402
- **URL:** https://power-pack-x402.fly.dev
- **Source:** https://github.com/bshelby88/power-pack-x402
- **Description:** Outreach email scorer (Claude Haiku 4.5). Scores subject + body, predicted open rate, spam risk, tone, personalization, CTA. Returns top-3 improvements + rewritten subject.
- **Pricing:** $0.01 USDC per call

## 2. PRs already filed (track for merge)

- xpaysh/awesome-x402 → https://github.com/xpaysh/awesome-x402/pull/381
- michielpost/x402-dev → https://github.com/michielpost/x402-dev/pull/26

## 3. Daily reliability

GitHub Actions cron `x402 daily Bazaar self-ping` (in `bshelby88/tradingagents-x402`) verifies endpoints are mainnet-correct daily and reports drift. (Originally 7 endpoints; expand the job list to 13 — tracked in Fleet queue.)

## 4. Twitter / X launch thread (schedule via Blotato)

> **Tweet 1** (lead):
> Shipped 13 paid x402 APIs. All on Base mainnet, real USDC, agent-discoverable via the x402 Bazaar. No accounts, no API keys, no human in the loop.
>
> Portfolio → https://bshelby88.github.io/x402-portfolio/
>
> Thread 👇
>
> **Tweet 2:**
> BriefSnap → $1.00. Summarize / extract-actions / eli5 / compare-docs. One call turns any document into a brief with action items.
> https://briefsnap-x402.fly.dev
>
> **Tweet 3:**
> Royal-Feel → $2.00. Copy feel-linter: tone, spam-risk, CTA clarity, per-line rewrites. Batch endpoint for variants.
> https://royal-feel-x402.fly.dev
>
> **Tweet 4:**
> Dispute Forge → $0.75. Full consumer-debt dispute pack (FDCPA/FCRA): letters, CFPB complaints, bureau disputes, evidence inventory.
> https://dispute-forge-x402.fly.dev
>
> **Tweet 5:**
> Sentry Forge → $0.50. Monitoring-grade dispute pack with verification checklist.
> https://sentry-forge-x402.fly.dev
>
> **Tweet 6:**
> TradingAgents → $0.05. Five analyst agents + debate + risk review + portfolio-manager BUY/HOLD/SELL.
> https://tradingagents-x402.fly.dev
>
> **Tweet 7:**
> Royal Ruby → $0.05. US consumer-rights law citations (FCRA/FDCPA/TILA/state UDAP). Contract Eye → $0.05. Smart-contract risk scan by address.
> https://royal-ruby-x402.fly.dev · https://contract-eye-x402.fly.dev
>
> **Tweet 8:**
> Vault Pro → $0.05. Obsidian scaffolder. SupraPack → $0.03. 531-skill discovery. NFT-Alpha → $0.02. Nano Banana → $0.01. Power Pack → $0.01.
>
> **Tweet 9** (close):
> Everything ships from one wallet (0x7861…1393), one architecture (`@x402/express` + CDP facilitator), one repo per service. Sources: https://github.com/bshelby88
>
> If you build agents, try one. Settles in ~2 seconds.
