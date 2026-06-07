# Agent Readiness Skills

Three importable **Agent Skills** (the `SKILL.md` standard) for the **Agent Readiness** project — a consulting-funded product business: agent-readiness audits now, an agent-analytics product at scale. Each subfolder is a self-contained skill you can import into Odysseus, Claude, or any tool that reads the standard.

## The skills

| Folder | What it does | When the AI should load it |
|---|---|---|
| `agent-readiness-audit/` | Run an audit end to end: process, 6-category 1–5 rubric (out of 30), report template, worked examples. | Auditing a site/product for AI-agent accessibility. |
| `agent-readiness-outreach/` | Give-first outreach: cold email, LinkedIn DM, referral, post-audit upsell, LinkedIn content — with Australian Spam Act rules and a compliant signature. | Drafting outreach or LinkedIn content to land audit clients. |
| `agent-readiness-brief/` | Strategic context primer: thesis, confirmed pricing, ICP, unit economics, 30-day plan, kill criteria, competitive map, product spec. | Any day-to-day question about the project, so advice stays on-strategy. |

Each skill is a folder with a required `SKILL.md` (YAML frontmatter: `name` + `description`) plus optional `references/` (docs the model reads on demand) and `assets/` (fillable templates).

## How to import

**Into Odysseus** — point its "Import skill from GitHub / skills.sh" at this repo (or at a single subfolder). Each subfolder containing a `SKILL.md` is one importable skill. If Odysseus reads a local skills directory instead, drop the three subfolders in there.

**Publish to GitHub first (if needed):**
```bash
cd agent-readiness-skills
git init
git add .
git commit -m "Agent Readiness skills v1"
git branch -M main
git remote add origin https://github.com/<your-username>/agent-readiness-skills.git
git push -u origin main
```
Then import the repo URL (or a specific subfolder path) in Odysseus or publish to skills.sh.

## Important — single source of truth
These are **exported snapshots** from the Agent Readiness build workspace (the "Daily Build Partner" agent). That workspace stays canonical. If you change strategy, pricing, the rubric, or the templates, update them **there** and re-export — otherwise you'll end up with two drifting versions. Every `SKILL.md` carries its export date in the footer so you can tell how fresh a copy is.

_Exported 2026-06-07. Pricing and status current as of that date._
