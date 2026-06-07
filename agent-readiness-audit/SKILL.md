---
name: agent-readiness-audit
description: Use when auditing a website, API, or digital product for how easily AI agents (ChatGPT, Claude, Perplexity, Google AI) can find, understand, and transact with it. Provides the end-to-end audit process, a 6-category 1–5 scoring rubric (scored out of 30), a client-ready report template, and worked examples from real audits. Trigger when asked to "run an agent readiness audit", "score a site for AI agents", "check if agents can find/book/buy on a site", or to produce an audit report.
---

# Agent Readiness Audit

The repeatable process for auditing a website or product's readiness for AI agent interaction. Use it for every audit engagement — free mini-audits and full paid reports alike.

What "agent readiness" means: can AI agents (ChatGPT, Claude, Perplexity, Google's AI, autonomous assistants) **find** the business, **understand** what it offers, and **act** (book/buy/enquire) — without a human driving a browser? Most sites were built for human eyes and fail at least one of these.

## How to run an audit

### Step 1 — Preparation (~15 min)
Gather before touching the site: client URL and main product/service pages; existing API docs (if any); tech stack (Shopify, WordPress, custom, etc.); and **what they want agents to do** (book, buy, enquire, compare). The intended agent action drives which categories matter most.

### Step 2 — Automated checks (~30 min)
- **Schema markup scan** — Google Rich Results Test (search.google.com/test/rich-results) or Schema.org validator (validator.schema.org). Check for Product, Service, Organization, LocalBusiness, FAQ, HowTo, Offer schemas. Note presence vs absence, completeness, accuracy.
- **robots.txt & agent permissions** — check robots.txt for AI user-agent rules; look for an AGENTS.md at the site root; check whether known AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, etc.) are blocked.
- **API / endpoint discovery** — is there a public API? Documented? MCP endpoints? OpenAPI/Swagger spec? Can an agent programmatically search / book / buy / enquire?
- **Structured data quality** — are product/service descriptions machine-readable (not just images or PDFs)? Pricing in structured format? Availability/stock? Hours, locations?

### Step 3 — Agent simulation (~45 min) — the most valuable part
Actually try to use the site the way an agent would.
- **Discovery test** — ask Claude / ChatGPT to find and evaluate the business for a specific task. Can it find accurate info? Get pricing right? Understand the offering? Where does it get confused or hallucinate?
- **Transaction test** — try a core action (book / buy / enquire) via an agent. Can it add to cart or start a booking? Complete checkout without human visual interaction? Are forms agent-fillable (no CAPTCHAs, no complex JS dropdowns)? Is there an API alternative to the UI?
- **Comparison test** — ask an AI to compare the business vs 2–3 competitors. Does it show up? Is the info accurate and complete enough to be recommended? What do competitors do better for machine readability?

### Step 4 — Score each category (~15 min)
Use the rubric below. Score each of the 6 categories 1–5 → total out of 30.

### Step 5 — Write the report (~60 min)
Use `assets/audit-report-template.md`. Structure: (1) executive summary — 3 sentences: what we found, biggest gap, biggest opportunity; (2) scores table; (3) top 3 priority recommendations ranked by impact and effort; (4) detailed findings by category; (5) competitor comparison; (6) recommended next steps with rough timeline and cost.

See `references/worked-examples.md` for three real audits showing the level of specific, evidence-based finding to aim for.

## Scoring rubric (score each category 1–5)

### 1. Structured data (weight: HIGH)
1 Invisible — no schema; info only in prose/images/PDFs. 2 Minimal — basic Organization schema, no Product/Service/Offer. 3 Partial — Product/Service schema but incomplete (missing prices/availability). 4 Good — comprehensive schema on key pages; prices/availability/descriptions structured. 5 Excellent — full coverage, rich snippets working, accurate/current/complete; no scraping needed.

### 2. API & endpoint accessibility (weight: HIGH)
1 None — no API/MCP; agents must use the human UI. 2 Minimal — undocumented endpoints or slow manual key approval. 3 Partial — documented API for some functions, missing key actions (e.g. search but not book/buy). 4 Good — well-documented API/MCP for core functions; straightforward auth; sandbox. 5 Excellent — full API/MCP coverage, great docs, sandbox, clear rate limits, agent-specific tiers.

### 3. Agent permissions & discoverability (weight: MEDIUM)
1 Hostile — blocks AI crawlers; CAPTCHAs on core flows. 2 Passive — doesn't block but no guidance; no AGENTS.md. 3 Aware — robots.txt acknowledges AI agents; some buried/incomplete agent docs. 4 Welcoming — AGENTS.md present; clear guidance on actions, rate limits, auth; agent traffic distinguished from bots. 5 Optimised — dedicated agent onboarding; capability manifest; trust/identity verification; agent-specific analytics.

### 4. Transaction capability (weight: HIGH for commerce/booking)
1 Impossible — no transaction without a human visual UI; complex forms + CAPTCHAs. 2 Difficult — possible via API but undocumented/fragile/pre-arranged. 3 Possible — API supports transactions but with friction (manual approvals, missing payment, incomplete flows). 4 Smooth — full transaction flow via API; payment works; confirmations/receipts machine-readable. 5 Excellent — agent-optimised flow with spend limits, approval tokens, audit trails, auto receipts; supports agent wallet protocols.

### 5. Content machine-readability (weight: MEDIUM)
1 Opaque — key info in images/video/PDF with no text; needs JS rendering. 2 Poor — some text but poorly structured; details buried in prose. 3 Acceptable — HTML with reasonable structure (headings, lists, tables) but no machine-readable summary. 4 Good — well-structured semantic markup; FAQ schema, product descriptions parseable; capability summary exists. 5 Excellent — designed for dual human/agent consumption; capability manifests, structured summaries, machine-readable policies.

### 6. Trust & identity (weight: MEDIUM)
1 None — no way to verify business or agent identity; no machine-readable trust signals. 2 Basic — SSL, basic registration visible, no structured trust data. 3 Moderate — Organization schema with verifiable details; privacy/terms accessible; basic API auth. 4 Good — verified identity in structured data; agent auth supported; clear ToS for agent use; audit trail. 5 Excellent — full agent identity verification (KYA or equivalent); granular permissions; transparent agent policy; trust certificates/attestations.

**Total: __ / 30.** Rough bands: 0–10 invisible to agents; 11–18 partially readable, big gaps; 19–24 solid, targeted fixes; 25–30 genuinely agent-ready (rare today).

## Tools to use during audits
- **Schema:** Google Rich Results Test (search.google.com/test/rich-results); Schema Markup Validator (validator.schema.org).
- **Technical:** browser DevTools (Network/Elements); curl or Postman for API testing; Lighthouse. To see what an AI crawler sees, fetch a page with a crawler user-agent, e.g. `curl -A "GPTBot" https://example.com/product` and compare to the rendered page.
- **Agent simulation:** Claude.ai / ChatGPT (ask them to evaluate or use the business); Perplexity (does the business show up in AI search?). Test prompts: "find me…", "compare…", "book…", "buy…".
- **Competitor benchmarking:** run the same simulation on 2–3 competitors; check their robots.txt, AGENTS.md, public APIs/MCP servers.

## Honesty note (keep reports credible)
You can run schema, robots.txt, AGENTS.md, API discovery, and agent-simulation checks from the outside. You usually **cannot** complete a real paid transaction or see the client's server logs — score Transaction Capability as an outside-in best estimate and flag the assumption. Keep reports honest, not inflated. A specific, verifiable finding ("I fetched your product page as GPTBot and the price came through as a raw `#[sku.price]` placeholder") is far more persuasive than a vague score.

---
_Exported from the Agent Readiness build workspace (Daily Build Partner agent) on 2026-06-07. Canonical version lives there — treat this as a synced snapshot and re-export after major changes to avoid drift._
