# FounderSales

8 Claude skills for solo B2B founders who need to sell without becoming salespeople.

Each command covers one step of the outbound workflow. No CRM, no API keys, no setup. Just Claude.

---

## The problem

You're a builder. Every hour spent on cold outreach is an hour less on your product. Every hour on your product is an hour without pipeline. FounderSales compresses the prospecting work into 10-second commands.

---

## The 8 commands

| Command | What it does | Output |
|---|---|---|
| `/fs-icp` | Define your B2B ICP | `icp-[product].md` |
| `/fs-find` | Source 20-50 qualified leads on Reddit, X, LinkedIn, IH, PH | `leads-[channel]-[date].md` |
| `/fs-qualify` | Score a lead on 10 points | `qualif-[lead].md` |
| `/fs-outreach` | Write 3 personalized message variants | Ready to send |
| `/fs-sequence` | Plan 4 follow-ups over 14 days | Sequence J+3/7/14 |
| `/fs-prep` | Prepare a discovery call with MEDDIC questions | 30-min agenda |
| `/fs-debrief` | Debrief a call and score MEDDIC | Next steps |
| `/fs-offer` | Generate a post-call commercial proposal | `offer-[lead].md` |

---

## Workflow

```
/fs-icp
    |
/fs-find ──────────── 20-50 scored leads
    |
/fs-qualify ─────────── score 0-10
    |
    └─ score >= 7 ?
         |
    /fs-outreach ──── message ready
         |
    /fs-sequence ──── 3 follow-ups planned
         |
    /fs-prep ──────── call agenda + MEDDIC questions
         |
    /fs-debrief ───── structured recap + next step
         |
    /fs-offer ─────── commercial proposal
```

Enter or exit at any step.

---

## Install

1. Download the 8 `.skill` files from [Releases](../../releases)
2. In Claude.ai : Settings > Skills > Install a skill
3. Install each `.skill` file one by one
4. Done. No config, no API keys, no credentials

**Compatible :** Claude.ai, Claude Code, Agent Claude SDK, OpenClaw/Hermes via dynamic skill registry

---

## Optional integrations

FounderSales auto-detects two companion skills and adapts:

**`reddit-mmn`** : if present, `/fs-find` on Reddit delegates to it for advanced 9-signal scoring. If absent, falls back to generic 5-signal scoring.

**`brevo-outreach`** : if present, `/fs-outreach` and `/fs-sequence` offer direct Brevo send with dedup logging. If absent, messages are produced for manual copy-paste.

---

## Frameworks

**Lead scoring :** 5-signal grid on 10 (explicit pain, intent, recency, pro context, credibility). Action threshold : score >= 7.

**Call qualification :** Simplified MEDDIC for early stage (Metrics, Economic buyer, Decision criteria, Decision process, Identify pain, Champion).

**Messages :** Josh Braun and Morgan Ingram patterns (Problem-first, Curiosity gap, Permission-based, Gift first, Referral).

---

## What FounderSales is NOT

- Not a CRM (no contact storage, no pipeline view)
- Not an email sender (unless `brevo-outreach` is present)
- Not a scraper (no automated crawling)
- Not for inbound (no SEO, ads, content funnels)
- Not for sales teams (no multi-user, no dashboards)

FounderSales = B2B outbound prospecting for solo founders. That's it.

---

## VibeCraft ecosystem

FounderSales covers outbound sales. Companion packs for the rest of the GTM stack:

| Pack | Skills | Focus |
|---|---|---|
| [MarketingPilot](https://github.com/MehdiBatExpert/MarketingPilot) | 10 skills | Copy, conversion, launch, retention |
| GrowthPilot *(coming soon)* | 5 skills | Competitive intel, community, lead magnets |

---

## License

Commercial — [Gumroad](https://mehdibuilds.gumroad.com) · 79 EUR one-shot

---

Built by [Mehdi Derradji](https://x.com/MehdiBuilds) · VibeCraft · Normandie, France
