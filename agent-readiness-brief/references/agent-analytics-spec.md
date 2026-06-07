# Agent Analytics — Product Spec
_Technical specification for the agent traffic analytics product (the product arm)._

Gives website owners visibility into how AI agents interact with their site: which agents are visiting, what they're trying to do, where they succeed, and where they fail.

## Overview & architecture
```
[Website] → [Collector Script/Middleware] → [Backend API] → [Dashboard]
```
1. **Collector** — lightweight JS snippet or server-side middleware that captures agent interactions.
2. **Backend** — receives, processes, and stores events; serves the dashboard API.
3. **Dashboard** — web UI showing agent traffic data.

## Phase 1 — Logging script (week 3–4)
Goal: capture agent traffic on client sites. No dashboard yet — just data collection.

**Build:** a JS snippet (like GA) that detects agent vs human traffic; logs events to a simple backend (serverless function + database); captures user agent, requested URL, timestamp, request headers, referrer.

**Agent detection — User-Agent matching (most reliable for now):**
- `GPTBot` (OpenAI crawler), `ChatGPT-User` (ChatGPT browsing)
- `ClaudeBot` / `Claude-Web` (Anthropic)
- `PerplexityBot` (Perplexity)
- `Google-Extended` (Google AI)
- `Bytespider` (ByteDance/TikTok), `CCBot` (Common Crawl), `Amazonbot`, `FacebookBot` (Meta), `cohere-ai` (Cohere)

**Request-pattern analysis (supplementary):** high-speed sequential access; API access without prior UI navigation; structured-data endpoint requests (schema, JSON-LD, API); absence of human signals (no mouse/scroll, no JS rendering).

**Stack (keep simple):** collector = vanilla JS < 5kb; backend = Node.js or Python serverless (Vercel, Cloudflare Workers, or AWS Lambda); database = SQLite or Supabase free tier, move to Postgres later.

**Data schema (v1):**
```
events {
  id: uuid
  site_id: string
  timestamp: datetime
  agent_name: string (detected agent | "human" | "unknown")
  user_agent: string (raw)
  url: string
  method: string (GET/POST/etc)
  status_code: int
  endpoint_type: string (page/api/schema/mcp/robots/agents_md)
  referrer: string
  ip_hash: string (hashed, not raw)
  country: string (from IP geolocation)
  response_time_ms: int
  error: boolean
  error_detail: string
}
sites {
  id: string
  domain: string
  owner_email: string
  created_at: datetime
  plan: string (free/pro/business)
}
```

## Phases 2–4 — Dashboard, failures, self-serve
**Phase 2: Basic dashboard (month 2).** Key views: (1) Overview — agent vs human visits, totals, unique agents, top agents; (2) Agent breakdown; (3) Page/endpoint heatmap; (4) Failure log — errors, bounces, endpoints agents tried but couldn't use; (5) Trends over time. Stack: React + Chart.js or Recharts; host on Vercel/Netlify; auth via Supabase Auth or Clerk. Design: show the most important number first (total agent visits this week); make failures prominent; compare to previous period; keep it dead simple (5 views max).

**Phase 3: Failure tracking and alerts (month 3).** Auto-detect failure patterns (404s, timeouts, repeated bounces). Email alerts: "An AI agent tried to [book/buy/search] and failed — here's what happened." Recommendations: "This agent tried to access structured pricing but found none. Adding Product schema would fix this." This is where analytics meets the audit service — failures become sellable implementation work.

**Phase 4: Self-serve (month 4+).** Signup with email verification; one-click snippet install; Stripe billing; onboarding walkthrough; docs. Don't build until 5+ sites where the data is proving useful.

## Privacy & compliance (critical for the Australian market)
- Don't store raw IP addresses — hash them.
- Privacy policy must cover what data you collect.
- Comply with the Privacy Act (build as if the small-business exemption doesn't apply — it's being narrowed).
- GDPR compliance if any EU traffic (likely with international clients).
- Be transparent: the snippet should be documentable in clients' privacy policies.
- Don't collect personal data from agents' end users — only agent interaction data.

## Competitive positioning, metrics & open questions
**What exists today:** GA shows bot traffic but doesn't distinguish AI agents from spam bots; Cloudflare shows bot categories, not agent-specific analytics; some SEO tools (Ahrefs, Semrush) starting to track AI crawler access; no dedicated agent-analytics product for SMBs yet.

**Advantage:** purpose-built; failure tracking (no one else does this); direct connection to implementation services (audit → fix → monitor loop); Australian-first.

**Risk & mitigation:** GA adds an "AI agent" segment (likely 12–18 months); Cloudflare ships agent analytics; a well-funded startup enters. Mitigate by moving fast, going deep on failure analysis, building sticky service relationships, and considering vertical specialisation.

**Business metrics to track:** sites with snippet installed (target 10 by end of month 2); daily active dashboard users (3+ by end of month 3); agent events/day; client retention (still looking after 30 days?); free audit → paid analytics conversion (30%+); analytics revenue.

**Open questions (answered by building, not planning):** Do businesses care about agent traffic today, or is it too early? Is the JS snippet enough or is server-side needed? What's the most compelling "aha moment"? Focus on e-commerce (traffic = revenue) or SaaS (traffic = leads)? What price triggers "just put it on the card"?

---
_Exported from the Agent Readiness build workspace on 2026-06-07. Canonical version lives there; re-export after spec changes._
