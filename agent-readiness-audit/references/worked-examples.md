# Worked examples — real audits

Three real Week 1 audits (June 2026). They show the level of **specific, evidence-based** finding the audit should produce. Each pairs a score with one concrete thing an agent actually sees — that specificity is what makes outreach land and reports credible.

---

## Bellroy — 13 / 30 (e-commerce, wallets/bags)
**Method:** fetched the Slim Sleeve product page twice — once as Googlebot, once as OpenAI's GPTBot.

**Key finding:** Google gets the full picture (Bellroy prerenders product data specifically for Googlebot). GPTBot gets an empty shell — the price comes through as a literal `#[sku.price]` placeholder, with no structured data at all. So when a shopper asks ChatGPT or Claude to compare or price a Bellroy wallet, the AI has nothing to read, while Google's AI sees everything.

**Why it scores low:** strong for human/Google SEO, but the AI-crawler path is broken. Structured data effectively invisible to non-Google agents.

**Positive hook (always find one):** already ahead of rivals like Secrid — and this is a small extension of what they already do for Google, not a rebuild.

---

## Pennicott Wilderness Journeys — 9 / 30 (tourism / bookings, Tasmania)
**Method:** asked an AI travel assistant to "book a Bruny Island day cruise for two next month."

**Key finding:** the AI couldn't surface a date or a price — availability sits behind a browser-only widget with no structured data for the AI to read. The core transaction (book a tour) is impossible for an agent.

**Why it scores low:** transaction capability and structured data both near the floor; the booking journey assumes a human in a browser.

**Positive hook:** competitors checked too — none are AI-bookable either. The whole Tasmanian tour category is wide open; whoever becomes the one an AI can book captures demand the others miss. (First-mover framing, not fear.)

---

## Deputy — 20 / 30 (B2B SaaS, workforce management)
**Method:** tested how an AI evaluates B2B software — "ask ChatGPT for a tool" is becoming a real discovery channel.

**Key finding:** pricing is genuinely machine-readable — plan tiers are in structured data an AI can parse directly, ahead of When I Work and Tanda. The gap is the **API**: it exists (a "Deputy API" footer link) but is absent from structured data, and the `/api-doc` path is disallowed in robots.txt. So when someone asks an AI "can Deputy automate scheduling via API?", it sees the prices but has to guess about the API. They've built the integration story; agents just can't read it.

**Why it scores higher:** structured pricing lifts it well above the others; the gap is discoverability of an asset they already have.

**Positive hook:** the fix is small relative to the value — surface the API in structured data and open the docs path.

---

## What these have in common (the pattern to copy)
1. **One sharp, verifiable finding** per audit — something you can show, not just assert.
2. **A "good news first" angle** — lead with what they're doing right or an open-category opportunity, then the gap.
3. **The gap framed as a quick win**, not a failing grade. The goal is a conversation, not a scolding.
4. **Evidence an agent can't argue with** — raw source, a disallowed path, a failed booking step, a placeholder where a price should be.
