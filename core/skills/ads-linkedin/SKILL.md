---
name: ads-linkedin
description: "LinkedIn Ads deep analysis for B2B advertising. Evaluates 25 checks across technical setup, audience targeting, creative quality, lead gen forms, and bidding strategy. Includes Thought Leader Ads, ABM, and predictive audiences. Use when user says LinkedIn Ads, B2B ads, sponsored content, lead gen forms, InMail, or LinkedIn campaign."
---

# Ads linkedin

## Purpose
Provide a portable, platform-neutral paid advertising workflow that preserves the original audit criteria, scoring logic, evidence standards, and output quality without assuming a specific host runtime.

## When to use
Use this workflow when the user intent matches the metadata description above. For multi-platform work, collect context first and then route to the relevant platform or functional workflow.

## Required inputs
- Industry/business type, monthly ad spend, primary goal, and active platforms.
- Platform export, screenshots, or pasted metrics with at least the recommended lookback window.
- Target CPA/ROAS, conversion definitions, and known account constraints.

## Workflow
Follow the preserved workflow and criteria below. When parallel execution is useful, use adapter-managed specialist roles with isolated context and aggregate their validated findings.

### Preserved workflow and criteria

### Process

1. Collect LinkedIn Ads data (Campaign Manager export, Insight Tag status)
2. Read `core/skills/ads/references/linkedin-audit.md` for full 25-check audit
3. Read `core/skills/ads/references/benchmarks.md` for LinkedIn-specific benchmarks
4. Read `core/skills/ads/references/scoring-system.md` for weighted scoring
5. Evaluate all applicable checks as PASS, WARNING, or FAIL
6. Calculate LinkedIn Ads Health Score (0-100)
7. Generate findings report with action plan

### What to Analyze

#### Technical Setup (25% weight)
- Insight Tag installed and firing on all pages (L01)
- Conversions API (CAPI) active, launched 2025 (L02)
- Conversion events configured for full funnel
- Revenue attribution tracking enabled

#### Audience Targeting (25% weight)
- Job title targeting uses specific titles, not just functions (L03)
- Company size filtering matches ICP (L04)
- Seniority level appropriate for offer (L05)
- Matched Audiences active: retargeting + contact lists (L06)
- ABM company lists uploaded (up to 300,000 companies) (L07)
- Audience expansion OFF for precision campaigns, ON for scale (L08)
- Predictive audiences tested, replaced Lookalikes Feb 2024 (L09)

#### Creative Quality (20% weight)
- Thought Leader Ads active, â‰¥30% budget allocation for B2B (L10)
- Ad format diversity: â‰¥2 formats tested (L11)
- Video ads tested (L12)
- Creative refresh every 4-6 weeks (L13)

#### Lead Gen & Performance (15% weight)
- Lead Gen Form â‰¤5 fields (13% CVR benchmark) (L14)
- Lead Gen Form synced to CRM in real-time (L15)
- Campaign objective matches funnel stage (L18)
- A/B testing active: creative or audience (L19)
- Message ad frequency â‰¤1 per 30-45 days (L20)

#### Bidding & Budget (15% weight)
- Bid strategy: CPS for Messages, Max Delivery for Content (L16)
- Daily budget â‰¥$50 for Sponsored Content (L17)
- CTR â‰¥0.44% for Sponsored Content (L21)
- CPC within benchmark: $5-7 average, senior $6.40+ (L22)
- Lead-to-opportunity rate tracked, not just CPL (L23)
- Attribution: 30-day click / 7-day view configured (L24)
- Demographics report reviewed monthly (L25)

### Thought Leader Ads (TLA) Assessment

Thought Leader Ads use employee/executive personal posts as sponsored content:
- CPC typically $2.29-$4.14 vs $13.23 for standard Sponsored Content
- CTR typically 2-3x higher than corporate-branded ads
- Best for: B2B thought leadership, brand awareness, engagement

Evaluate:
- Are TLAs being used? (If not, HIGH priority recommendation)
- Are they getting â‰¥30% of total LinkedIn budget?
- Are the right employees selected (industry credibility, active posters)?
- Is post content authentic and valuable (not salesy)?

### ABM Strategy Assessment

For B2B Enterprise accounts:
- Company list uploaded and segmented by tier (Tier 1, 2, 3)
- Custom content per tier (personalized messaging)
- Account penetration tracking (contacts reached per target account)
- Integration with CRM/ABM platform (Demandbase, 6sense, etc.)

### LinkedIn Context

| Setting | Value |
|---------|-------|
| Minimum audience size | 500 (for ads to run) |
| Lead Gen Form CVR benchmark | 13% |
| TLA CPC range | $2.29-$4.14 |
| Standard SC CPC | $13.23 average |
| Hierarchy rename | Oct 2025 (Campaign Group â†’ Campaign â†’ Ad) |
| Predictive Audiences | Replaced Lookalikes Feb 2024 |

### Key Thresholds

| Metric | Pass | Warning | Fail |
|--------|------|---------|------|
| CTR (Sponsored Content) | â‰¥0.44% | 0.30-0.44% | <0.30% |
| CPC (average) | â‰¤$7.00 | $7-10 | >$10.00 |
| Lead Gen CVR | â‰¥10% | 5-10% | <5% |
| Message frequency | â‰¤1/30 days | 1/15-30 days | >1/15 days |
| TLA budget share | â‰¥30% | 15-30% | <15% |

### Output

#### LinkedIn Ads Health Score

```
LinkedIn Ads Health Score: XX/100 (Grade: X)

Technical Setup:   XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (25%)
Audience:          XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆ  (25%)
Creative:          XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘  (20%)
Lead Gen:          XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘â–‘â–‘  (15%)
Budget & Bidding:  XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (15%)
```

#### Deliverables
- `LINKEDIN-ADS-REPORT.md`: Full 25-check findings with pass/warning/fail
- TLA adoption roadmap (if not using)
- ABM strategy recommendations (for B2B)
- Lead Gen Form optimization priorities
- Quick Wins sorted by impact


## Evidence requirements
- Tie every finding to account data, exports, screenshots, pasted metrics, landing page evidence, or clearly named assumptions.
- Mark missing data as `Not provided` or `N/A`; do not convert missing evidence into a fail unless the checklist explicitly requires the item.
- Use PASS, WARNING, FAIL, or N/A for checklist items and keep the severity labels Critical, High, Medium, and Low.
- Preserve the weighted scoring algorithm and grade thresholds from `core/skills/ads/references/scoring-system.md`.
- Do not recommend destructive account changes without sufficient lookback data and a stated confidence level.

## Output artifacts
- Markdown report named for the workflow and platform.
- Findings table with evidence, severity, recommendation, and expected impact.
- Quick wins and action plan when applicable.
- Score JSON conforming to `core/schemas/audit-score.schema.json` for audit workflows when machine-readable output is requested.

## References
- `core/skills/ads/references/scoring-system.md`
- `core/skills/ads/references/benchmarks.md`

## Scripts
- None required. Use adapter-native file reading and analysis tools unless a referenced workflow calls for a script.

## Failure modes
- If required context is missing, ask only for the minimum additional data needed to avoid generic recommendations.
- If platform exports are unavailable, proceed from screenshots or manual data and lower confidence where evidence is incomplete.
- If adapter-managed specialist roles are unavailable, run the same checks inline and sequentially.
- If a referenced file or script is unavailable, continue with the known criteria and flag the missing dependency as a TODO rather than inventing replacement logic.




