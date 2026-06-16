# AI PM Tool Evaluation Checklist & Stack-Building Framework

Use this before committing to any AI tool purchase or stack configuration. Each section is independently useful — run the full checklist for a new platform evaluation, or jump to a specific section for a targeted decision.

---

## Part 1: Before You Evaluate Any Tool (5 Questions)

Work through these before looking at vendor demos. They frame your requirements.

- [ ] **1. What is the primary workflow bottleneck?**
  - Spec writing (PRDs, user stories, acceptance criteria)
  - Roadmap planning and stakeholder synthesis
  - User research analysis (transcript processing, thematic clustering)
  - Prototyping and engineering handoffs
  - Competitive analysis and market research
  - _More than one → prioritize the one that burns the most PM hours per week_

- [ ] **2. What data will this tool touch?**
  - Public market data only → free tiers acceptable
  - Internal user research (anonymized) → check data retention policy
  - Proprietary roadmaps, OKRs, or unreleased features → enterprise-grade zero-retention required
  - PII or regulated data → SOC 2 Type II + legal review before any trial

- [ ] **3. What does "integration" actually mean for your team?**
  - Read-only Jira access (pull context)
  - Write access (push stories/epics to backlog)
  - Bi-directional sync (roadmap changes propagate to Jira and back)
  - No integration needed (standalone documentation tool)

- [ ] **4. What is your actual seat count for budgeting?**
  - 1–10 seats: credit/hybrid plans can be cheaper
  - 11–50 seats: run a TCO comparison; hybrid often exceeds flat-seat during peak cycles
  - 50+ seats: negotiate hard; request overage caps; model worst-case credit burn

- [ ] **5. Who will own and maintain this tool?**
  - Solo PM: low-maintenance freemium or direct-pay subscription
  - Team of PMs: someone needs to own prompt libraries and onboarding
  - Enterprise rollout: IT/security review, SSO configuration, training resources required

---

## Part 2: Vendor Evaluation (30-Point Checklist)

### A. Core Capability (6 points)

- [ ] Does the tool produce output in the format your engineering team expects? (Markdown? Jira schema? Confluence?)
- [ ] What is the edit-effort score in practice? Ask the vendor for a live demo on *your* actual content.
- [ ] Does the AI ingest your existing context (legacy Jira tickets, past PRDs, company glossary) or generate from scratch?
- [ ] How does the tool handle technical edge cases — does it flag gaps or silently skip them?
- [ ] Can you define custom templates, constraints, or output schemas?
- [ ] Is the AI output deterministic enough for documentation use, or does it vary significantly between runs?

### B. Integration Depth (5 points)

- [ ] Does Jira integration support bi-directional sync or push-only?
- [ ] Is Confluence native or via webhook/Zapier?
- [ ] Does it ingest from Gong, Zoom, Slack, or Zendesk directly, or require manual export/paste?
- [ ] Are integrations included in your tier, or premium add-ons?
- [ ] What happens to existing data when you disconnect an integration?

### C. Data Security and Compliance (6 points)

- [ ] Is there an explicit **zero-retention data policy** for your tier?
- [ ] Is the platform **SOC 2 Type II** certified?
- [ ] Does the vendor's BAA cover your use of customer PII in transcripts?
- [ ] Is SSO (SAML/OIDC) available and included in your tier?
- [ ] Does the vendor train on customer inputs? (Free tiers almost universally do.)
- [ ] Where is data hosted? (Important for GDPR/data residency requirements.)

### D. Pricing and TCO (6 points)

- [ ] Is billing per-seat (flat) or credit/usage-based?
- [ ] What specific tasks count as "high-compute" and burn credits fastest?
- [ ] Is there a hard monthly spend cap, or can overages grow unconstrained?
- [ ] Is the annual plan discount offered, and what is the commitment period?
- [ ] Are security add-ons (SOC 2, SSO, zero-retention) included or priced separately?
- [ ] What is the off-ramp if you need to cancel or downgrade mid-contract?

### E. Team Adoption and Maintenance (4 points)

- [ ] Is onboarding self-serve or does it require professional services?
- [ ] Does the vendor provide prompt templates or best-practice libraries?
- [ ] Is there a usage analytics dashboard so you can track credit burn and adoption?
- [ ] Does the tool degrade gracefully under rate limits (queue + notify) or fail silently?

### F. Hallucination and Quality Controls (3 points)

- [ ] Can the AI be forced to cite sources from your uploaded documents?
- [ ] Does the platform flag low-confidence outputs rather than presenting them as fact?
- [ ] Is there a version history or audit trail for AI-generated documents?

---

## Part 3: Stack-Building Decision Framework

Use this to configure the right tool combination for your team's size and workflow stage.

### Minimum Viable PM AI Stack (Solo PM or Small Team)

```
Layer 1: Core LLM
  → ChatGPT Plus ($20/month) or Claude Pro ($20/month)
  → Use for: writing, analysis, competitive research, roadmap narrative
  → Rule: Never input proprietary data on free tiers

Layer 2: Prototyping
  → v0 by Vercel (free tier for basic UI) or Bolt
  → Use for: validating UI concepts before writing a full PRD
  → Upgrade trigger: need full-stack logic or state management → switch to Lovable

Layer 3: Documentation
  → ChatGPT with structured PRD prompt templates (see CHEATSHEET.md)
  → Upgrade trigger: edit-effort exceeds 30% consistently → evaluate specialized PM AI tool
```

### Mid-Market Stack (5–50 seat team)

```
Layer 1: Core LLM
  → ChatGPT Enterprise or Claude for Work (team plan)
  → Required: zero-retention policy, team workspace, shared prompt library

Layer 2: Roadmap + Planning
  → Productboard (AI feedback synthesis) or Aha! (AI release planning)
  → Required: Jira bi-directional sync
  → Evaluate on: speed of feedback clustering from Gong/Zendesk

Layer 3: PRD Generation
  → Atlassian Rovo (if already on Jira/Confluence) or specialized PRD tool
  → Test: run the same brief through the tool and measure edit-effort

Layer 4: Prototyping
  → Lovable or v0 (team plan)
  → When to use: replace PRDs for complex UI interactions; use PRDs only for backend/compliance

Layer 5: User Research
  → Dovetail or Grain for transcript storage + thematic clustering
  → Rule: AI handles macro themes; human PMs handle live discovery sessions
```

### Enterprise Stack (50+ seats)

```
Layer 1: Core LLM
  → Enterprise contract with zero-retention, SOC 2 Type II, SSO
  → Negotiate: bundled credit pools + flat-seat hybrid + 15% overage cap clause

Layer 2: Roadmap + Planning
  → Productboard Enterprise or Aha! Enterprise
  → Required: dedicated server environment, custom credit allowances, SSO

Layer 3: PRD + Documentation
  → Atlassian Rovo or integrated Jira AI
  → Evaluate: does it ingest your full historical Jira backlog for context?

Layer 4: Prototyping
  → Lovable (full-stack) on a team plan
  → Process: validate with prototype → then write backend/compliance spec only

Layer 5: User Research
  → Enterprise-tier Dovetail or Grain
  → Rule: AI for clustering 500+ transcripts; ban synthetic users for PMF validation

Layer 6: FinOps
  → Internal credit burn tracking dashboard (most enterprise platforms provide this)
  → Set automated alerts at 70% and 90% of monthly credit pool
```

---

## Part 4: Red Flags During Vendor Demos

Stop the evaluation (or proceed with extreme caution) if:

- [ ] Vendor cannot confirm a written zero-retention data policy for your tier
- [ ] Integration demo uses only their own test data, not your actual Jira/Confluence environment
- [ ] There is no hard overage cap — billing is fully unconstrained
- [ ] Edit-effort on their live demo (using your brief) still requires 30%+ rewriting
- [ ] Synthetic user features are positioned as a replacement for real user interviews
- [ ] "AI PM agent" claims to run discovery end-to-end autonomously
- [ ] Security certifications are "in progress" or "coming soon"

---

## Part 5: Post-Purchase 90-Day Adoption Checklist

After signing a contract, use these milestones to validate ROI before renewal:

**Day 1–30: Baseline**
- [ ] Measure current average PRD time-to-draft (your benchmark)
- [ ] Measure current edit-effort percentage on first AI outputs
- [ ] Set up integrations and confirm bi-directional Jira sync is working
- [ ] Establish prompt library with 3–5 standardized templates your team will reuse

**Day 31–60: Optimize**
- [ ] Review credit burn report — identify which workflows consume the most tokens
- [ ] Adjust prompt templates based on real edit-effort data (target: below 20%)
- [ ] Run first AI-assisted planning cycle and measure time saved vs. prior quarter
- [ ] Confirm no proprietary data has been input through unapproved tiers or personal accounts

**Day 61–90: Evaluate ROI**
- [ ] Compare admin hours saved vs. subscription cost (target: 3:1 ROI minimum)
- [ ] Assess whether the tool has reduced sprint planning cycle length
- [ ] Identify which team members are high adopters vs. non-adopters (and why)
- [ ] Build renewal case or flag for cancellation based on 90-day data

---

*Source research: [productleadersdayindia.org](https://productleadersdayindia.org/) — June 2026*
*Submit corrections or additions: open a GitHub issue or PR*
