# AI PM Tools: One-Page Cheatsheet (June 2026)

> Dense reference for active PMs. Print-friendly. No fluff.

---

## Tool Category Map

| Category | Best Paid Option | Best Free Option | Cap-Out Point for Free |
|---|---|---|---|
| Core LLM / writing | ChatGPT Enterprise, Claude Pro | ChatGPT Free, Claude.ai free | Context window size; no zero-retention policy |
| PRD / spec writing | Atlassian Rovo, Productboard | ChatGPT (generic prompts) | ~40% edit effort; no Jira sync |
| AI prototyping | Lovable (full-stack), v0 (UI) | Bolt (free tier) | Rate limits during intensive sessions |
| Roadmap planning | Productboard, Aha!, ProductPlan | Notion AI (basic) | No Gong/Zendesk intake; no Jira bi-di sync |
| User research synthesis | Dovetail (AI layer), Grain | Otter.ai free | Short recording limits; no thematic clustering |

---

## Pricing Quick Reference

### Annual TCO by Team Size

| Seats | Per-Seat (annual) | Credit Hybrid (annual) | Winner at this size |
|---|---|---|---|
| 10 | $3,600–$6,000 | $2,400–$4,800 | Hybrid (cheaper at low usage) |
| 50 | $18,000–$30,000 | $22,000–$45,000 | Per-seat (hybrid spikes during planning) |
| 200 | $72,000–$120,000 | $95,000–$190,000 | Per-seat (hybrid overages dangerous at scale) |

### Token Burn by Task Type

| Task | Credit Consumption |
|---|---|
| Edit a user story title | Negligible |
| Check roadmap dependency | Negligible |
| Generate a 2-page PRD from a brief | Moderate |
| Semantic clustering across 100 transcripts | High |
| Full discovery synthesis from Gong pipeline | Very High (potential mid-month pool exhaustion) |

### Hidden Cost Checklist

- [ ] SOC 2 Type II add-on → can double baseline subscription
- [ ] Zero-retention data privacy tier → typically premium-only
- [ ] SSO / SAML configuration → often enterprise tier only
- [ ] API overage fees → negotiate a hard 15% cap clause
- [ ] Onboarding / professional services → waiveable on multi-year deals

---

## Prototyping Tool Picker

```
Do you need complex state management, forms, or data viz?
  YES → Lovable (full-stack logic engine)
  NO  → Does pixel-perfect React UI matter most?
         YES → v0 by Vercel
         NO  → Need to run + test in the browser?
                YES → Bolt
                NO  → Any of the three will work; start with v0
```

---

## PRD Edit-Effort Benchmarks

| Input Quality | Tool Type | Expected Edit Effort |
|---|---|---|
| Structured brief + personas + constraints | Specialized AI PM tool | ~15% polishing |
| Structured brief + personas + constraints | Generic LLM (ChatGPT) | ~40% rewriting |
| Vague open-ended prompt | Any tool | 60–80% rewriting; start over |

---

## ChatGPT Prompt Templates

### PRD Generation (copy-paste template)
```
ROLE: Senior Product Manager at a [B2B SaaS / B2C / marketplace] company
PRODUCT: [One paragraph: what the product does, who uses it, core value prop]
CONSTRAINTS: [Technical limits, platform boundaries, compliance requirements]
TARGET PERSONA: [Name, role, primary job-to-be-done, top 2 frustrations]
TASK: Generate a PRD section for [Feature Name] including:
  - Feature overview (3 sentences)
  - User stories (happy path + 3 edge cases)
  - Acceptance criteria in Given-When-Then format
  - Out-of-scope items
FORMAT: Markdown. Cite any assumption you make about technical behaviour.
If you are unsure, write [ASSUMPTION] and flag it for human review.
```

### Competitor Analysis (safe for public data only)
```
DATA: [Paste competitor's app store reviews / marketing copy / release notes]
TASK: Analyze the above and output:
  1. Top 5 feature complaints (with frequency estimate)
  2. Top 3 praised capabilities
  3. Positioning gaps vs a product that [your differentiation]
  4. Counter-messaging narratives for each gap
FORMAT: Markdown table for items 1-3, bullet list for item 4.
DO NOT extrapolate beyond the provided data. If insufficient, say so.
```

### Roadmap Narrative from Stakeholder Chaos
```
DATA: [Paste cleaned Slack threads / Zendesk tickets / Gong snippets]
TASK:
  1. Cluster these requests into 5 strategic themes.
  2. For each theme, write:
     a. One-sentence "How might we..." framing
     b. An OKR-aligned initiative title
     c. Estimated user impact (high / medium / low) with reasoning
CONSTRAINT: Only use the provided data. Label any inference as [INFERRED].
```

### Hallucination Prevention Modifier
> Add to the end of any prompt:
```
If you cannot answer from the source data provided, respond with:
"Insufficient data — I would need [X] to answer this accurately."
Do not invent APIs, features, or user behaviours not present in the input.
```

---

## Free vs. Paid: Decision Rules

**Use free tiers for:**
- Public competitor research (app stores, marketing pages, filings)
- Brainstorming and early-stage ideation
- Formatting raw notes into structured outlines

**Upgrade to paid immediately when:**
- You need to input any proprietary roadmap, PII, or internal metrics
- You need Jira/Confluence bi-directional sync
- You need large context windows (long transcripts, multi-document PRDs)
- You have 3+ seats using the tool regularly

**InfoSec rule:** Free consumer LLM tiers log your inputs for model training. Any proprietary company data in a free-tier prompt is a corporate policy violation in most enterprises.

---

## Discovery Workflow: AI vs. Human Guardrails

| Use AI | Use Real Humans |
|---|---|
| Thematic clustering across 500+ transcripts | Validating net-new product concepts |
| Sentiment analysis on competitor reviews | Observing unscripted workflow friction |
| Initial feature request categorization | Capturing emotional reactions to prototypes |
| Summarizing support ticket patterns | Exploring unspoken pain points in live interviews |

**Synthetic users:** Use for early ideation only. Agreement bias makes them unreliable for validating core product-market fit assumptions.

---

## Roadmap Planning Time-Savers

- NLP clustering of Gong/Zendesk/Slack → reduces quarterly planning overhead **up to 40%**
- Bi-directional Jira sync in Productboard and Aha! → eliminates manual backlog updates when epics change
- AI prioritization scoring → flags over-allocated teams and missing cross-project dependencies before sprints start

---

## Negotiation Cheat Codes

1. Never accept standard per-seat list price at 50+ seats
2. Request bundled flat-rate tiers + bulk-discounted credit pool
3. Negotiate a hard **15% overage cap** — prevents unexpected usage spikes from doubling your invoice
4. Ask for onboarding fee waiver on 2+ year commitments
5. Annual plan discount: ask for **20–30%** off list (typically granted for 2-year+ commitments)

---

*Source: [productleadersdayindia.org](https://productleadersdayindia.org/) — June 2026. Submit corrections via GitHub issue.*
