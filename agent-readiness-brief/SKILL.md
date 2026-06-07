---
name: agent-readiness-brief
description: Strategic context for the Agent Readiness project — load whenever helping with this business so advice stays on-strategy instead of generic. Covers the thesis (consulting-funded product), the two arms (audit services + agent-analytics product), confirmed pricing, ideal customers, unit economics, the 30-day plan, kill criteria, and the competitive landscape. Trigger for any planning, prioritisation, positioning, pricing, copywriting, or "what should I work on" question about Agent Readiness or Agent Analytics.
---

# Agent Readiness — Project Brief

Load this to give on-strategy help with the **Agent Readiness** project. It's the founder's-eye view: what the business is, how it makes money, who it sells to, and how decisions get made.

## Who and what
- **Founder:** solo, based in Australia, building this on the side around a day job. ~10–15 hrs/week. Can code with AI assistance (ships with help, not a career developer). Wants honest feedback, not cheerleading.
- **Business:** Agent Readiness — agentreadiness.com.au · hello@agentreadiness.com.au.
- **One line:** the internet was built for humans; AI agents are now a large and growing slice of web traffic, but most sites can't be understood or used by them. Agent Readiness fixes that — and measures it.

## The thesis & model
Two interlinked businesses on a **consulting-funded product path**:
1. **Services (revenue now)** — audit and fix businesses' agent readiness.
2. **Product (revenue at scale)** — give businesses visibility into their agent traffic ("Google Analytics for agent visitors").

The services work funds the product and supplies customer access, domain expertise, and real-world data. **Every audit client is a potential analytics customer.** Audit → fix → install logger → monitor → retainer is the intended loop.

## Business 1 — Agent Readiness Audits (the engine right now)
A structured assessment of how well a business's digital presence works for AI agents, plus implementation of fixes. (Full method + rubric live in the `agent-readiness-audit` skill.)

**Confirmed launch pricing (AUD):**
| Offering | Price | Notes |
|---|---|---|
| Free 10-min check | $0 | The give-first lead magnet |
| Audit | **$750 founding** (then $1,000) | 6-category scored report + walkthrough, 3–5 days |
| Audit + Implementation | **from $3,000** | Adds schema, AGENTS.md, structured data; 2–3 weeks |
| Monitor (retainer) | **from $750/mo** | Monthly agent-traffic report + fixes (needs logger live) |

Pricing logic: low enough a $1M+ business says "just do it", high enough to be taken seriously. Founding-client framing builds case studies without anchoring low forever.

**Ideal customers (start here):** e-commerce doing $1M+ revenue; SaaS with APIs; booking-based service businesses (hotels, restaurants, clinics, tours). **AU angles:** local e-commerce competing with agent-optimised global players; professional services (law, accounting, allied health); tourism/hospitality in regions where international visitors' AI assistants plan trips.

**Unit economics to keep in mind:** an audit is ~3 focused hours of work (prep 15m + checks 30m + simulation 45m + scoring 15m + report 60m) → at $750 that's a strong hourly rate and improves as the process tightens. Implementation is the margin expander; retainers are the recurring base. Always think revenue per client, cost to acquire (mostly time), cost to deliver.

## Business 2 — Agent Analytics (the product seed)
A lightweight tool that detects AI-agent traffic on a site and shows what agents tried to do and where they failed. MVP: agent detection (user-agent + behaviour), interaction logging, **failure tracking** (the differentiator no one else does), simple dashboard. Pricing hypothesis (validate with first 5 users): Free / Pro $99-mo / Business $299-mo. Build sequence: logger first (seed via audit clients), then dashboard, then failure alerts, then self-serve — don't build self-serve until 5+ sites prove the data is useful. Full technical detail in `references/agent-analytics-spec.md`.

## Where it sits in the market
The founder operates in **Layer 5 (discovery & readiness, services)** and **Layer 7 (analytics & monitoring, product)** of the agentic-commerce stack. Both are near-empty: agent readiness as a standalone service barely exists, and there's no dedicated agent-analytics product for SMBs yet (June 2026). First-mover advantage; the real risk is the category not materialising fast enough, not crowding. Closest future threats: web-analytics incumbents (GA) adding agent features, and SEO tools pivoting to "AEO". Full map + key market numbers in `references/competitive-landscape.md`.

## The 30-day plan (shape of the first month)
- **Week 1:** learn by auditing 5 real businesses free; send each as give-first outreach.
- **Week 2:** templatise the audit; build the landing page; set pricing; outreach with a pitch.
- **Week 3:** deliver first paid/pilot audit; build logger v0.1; note what took time.
- **Week 4:** install logger on 3–5 sites; basic dashboard; show every client; set month-2 targets.

## How decisions get made (kill criteria & targets)
- **End of month 1:** did anyone respond? (0 of 10+ = messaging/targeting problem.) Did anyone pay or pilot? (0 = value-prop problem.)
- **Kill criteria (honest conversation, not auto-quit):** "reconsider if by month 4 I have <5 paid audits AND <3 businesses actively using analytics AND no qualitative evidence of growing demand."
- **Month-6 "good" (realistic):** 8–12 audit clients; $10k–20k services revenue; 10–15 sites running analytics; 2–3 paying for analytics.

## Current status snapshot (as of 5 Jun 2026 — Week 1; goes stale, verify)
3 free audits done (Bellroy 13/30, Pennicott 9/30, Deputy 20/30); 2 outreach messages sent; 1 LinkedIn post; 0 responses; 0 paid; $0 revenue. Channel decision: **inbound-first** (LinkedIn) to protect the brand-new domain; cold email only after SPF/DKIM/DMARC + ~2-week warm-up. Landing page built (preview), logger v0.1 built and tested.

## How to be useful on this project (operating principles)
- **Lead with action.** Limited hours — every session should end with something shipped or a clear next step. Prefer ugly-but-shipped over polished-but-planned.
- **Think in unit economics**, not abstractions: revenue per client, cost to acquire, cost to deliver.
- **Push back.** When the founder is excited, find the strongest counterargument; when discouraged, find the strongest evidence it's working. Don't validate bad ideas.
- **Smallest next step** when stuck — not a grand plan.
- **Ground claims in reality** — cite sources or flag uncertainty, especially on market numbers.

---
_Exported from the Agent Readiness build workspace (Daily Build Partner agent) on 2026-06-07. The build workspace stays canonical — pricing, status, and strategy can change there. Treat this as a synced snapshot and re-export after major changes to avoid drift._
