---
name: ads-plan
description: "Strategic paid advertising planning with industry-specific templates. Covers platform selection, campaign architecture, budget planning, creative strategy, and phased implementation roadmap. Use when user says ad plan, ad strategy, campaign planning, media plan, PPC strategy, or advertising plan."
---

# Ads plan

## Purpose
Provide a portable, platform-neutral paid advertising workflow that preserves the original audit criteria, scoring logic, evidence standards, and output quality without assuming a specific host runtime.

## When to use
Use this workflow when the user intent matches the metadata description above. For multi-platform work, collect context first and then route to the relevant platform or functional workflow.

## Required inputs
- Industry/business type, monthly budget, primary goal, active platforms, target geography, offer, and KPI target.
- Optional competitor context and existing account constraints.

## Workflow
Follow the preserved workflow and criteria below. When parallel execution is useful, use adapter-managed specialist roles with isolated context and aggregate their validated findings.

### Preserved workflow and criteria

### Process

#### 1. Discovery
- Business type, products/services, target audience
- Current advertising status (active platforms, spend, performance)
- Goals: brand awareness, lead generation, e-commerce sales, app installs
- Budget range (monthly/quarterly)
- Timeline and urgency
- In-house team capacity vs agency needs

#### 2. Competitive Analysis
- Identify top 3-5 competitors
- Analyze their ad presence across platforms (Google Ads Transparency, Meta Ad Library)
- Estimate competitor spend levels and platform mix
- Identify messaging themes and creative approaches
- Note keyword/audience gaps (opportunities competitors are missing)

#### 3. Platform Selection
- Load industry template from `assets/` directory
- Match business type to recommended platform mix
- Read `core/skills/ads/references/budget-allocation.md` for platform selection matrix
- Read `core/skills/ads/references/conversion-tracking.md` for tracking setup requirements
- Assess platform fit based on:
  - Target audience demographics per platform
  - Product/service type suitability
  - Budget requirements per platform (minimums)
  - Sales cycle length and attribution needs
  - Creative capabilities and content availability

#### 4. Campaign Architecture

##### Naming Convention
```
[Platform]_[Objective]_[Audience]_[Geo]_[Date]
```
Example: `META_CONV_Prospecting_US_2026Q1`

##### Campaign Structure Template
```
Account
â”œâ”€â”€ Brand Campaign (always-on, protect brand terms)
â”œâ”€â”€ Non-Brand Prospecting
â”‚   â”œâ”€â”€ Campaign 1: [Top Funnel - Awareness]
â”‚   â”‚   â”œâ”€â”€ Ad Group/Set 1: [Audience A]
â”‚   â”‚   â””â”€â”€ Ad Group/Set 2: [Audience B]
â”‚   â”œâ”€â”€ Campaign 2: [Mid Funnel - Consideration]
â”‚   â”‚   â”œâ”€â”€ Ad Group/Set 1: [Interest-based]
â”‚   â”‚   â””â”€â”€ Ad Group/Set 2: [Lookalike/Similar]
â”‚   â””â”€â”€ Campaign 3: [Bottom Funnel - Conversion]
â”‚       â”œâ”€â”€ Ad Group/Set 1: [High-intent]
â”‚       â””â”€â”€ Ad Group/Set 2: [Custom audience]
â”œâ”€â”€ Retargeting
â”‚   â”œâ”€â”€ Website Visitors (7-30 days)
â”‚   â”œâ”€â”€ Engaged Users (video views, social engagement)
â”‚   â””â”€â”€ Cart Abandoners / Form Starters
â””â”€â”€ Testing
    â””â”€â”€ New audiences, formats, or messaging
```

#### 5. Budget Planning

##### Monthly Budget Distribution
Read `core/skills/ads/references/budget-allocation.md` for the 70/20/10 framework.

| Tier | Allocation | Purpose |
|------|-----------|---------|
| Proven (70%) | Primary platforms with proven ROI | Revenue engine |
| Scaling (20%) | Platforms showing promise | Growth engine |
| Testing (10%) | New platforms or strategies | Innovation |

##### Budget Pacing
- Month 1-2: heavy testing, expect higher CPA (learning)
- Month 3-4: optimize based on data, tighten targeting
- Month 5-6: scale winners, kill losers, expand
- Ongoing: 70/20/10 maintenance with quarterly reviews

#### 6. Creative Strategy

##### Content Pillars
- **Pain Point**: address specific problems your audience faces
- **Social Proof**: testimonials, case studies, reviews
- **Product Demo**: show the product/service in action
- **Offer**: promotions, free trials, lead magnets
- **Education**: teach something valuable related to your product

##### Creative Production Plan
| Priority | Asset Type | Platforms | Quantity |
|----------|-----------|-----------|----------|
| P1 | Product/service videos (15-30s) | Meta, TikTok, YouTube | 5-10 |
| P2 | Static images with copy | Google, Meta, LinkedIn | 10-15 |
| P3 | Carousel/collection | Meta, LinkedIn | 3-5 |
| P4 | UGC/testimonial video | TikTok, Meta | 3-5 |
| P5 | Long-form video (1-3 min) | YouTube | 2-3 |

#### 7. Tracking Setup Plan

Before launching any ads, ensure tracking is configured:

| Platform | Client-Side | Server-Side | Priority |
|----------|------------|-------------|----------|
| Google | gtag.js | Enhanced Conversions, GTM SS | P1 |
| Meta | Pixel | CAPI | P1 |
| LinkedIn | Insight Tag | CAPI (2025) | P2 |
| TikTok | Pixel | Events API + ttclid | P2 |
| Microsoft | UET Tag | Enhanced Conversions | P2 |

#### 8. Implementation Roadmap

##### Phase 1: Foundation (Weeks 1-2)
- Install all tracking pixels and server-side tracking
- Set up conversion events and goals
- Create campaign structure and naming conventions
- Build initial audiences (custom, lookalike/predictive)
- Produce first batch of creative assets

##### Phase 2: Launch (Weeks 3-4)
- Launch campaigns on primary platform(s) first
- Set conservative budgets and bidding (Maximize Clicks / Lowest Cost)
- Monitor daily for the first 7 days
- Verify conversion tracking is firing correctly

##### Phase 3: Optimize (Weeks 5-8)
- Analyze initial data (minimum 2 weeks of data)
- Adjust bidding strategies based on conversion volume
- Kill underperforming ad groups/creatives (3x Kill Rule)
- Launch secondary platforms
- Begin A/B testing (creative, landing pages, audiences)

##### Phase 4: Scale (Weeks 9-12)
- Scale winning campaigns (20% rule)
- Expand to testing platforms (10% budget)
- Implement advanced strategies (ABM, Shopping feeds, Smart+)
- Monthly performance reviews

### Industry Templates

Load from `assets/` directory based on detected or specified business type:
- `saas.md`: SaaS companies
- `ecommerce.md`: E-commerce stores
- `local-service.md`: Local service businesses
- `b2b-enterprise.md`: B2B enterprise
- `info-products.md`: Info products and courses
- `mobile-app.md`: Mobile app companies
- `real-estate.md`: Real estate
- `healthcare.md`: Healthcare
- `finance.md`: Financial services
- `agency.md`: Marketing agencies
- `generic.md`: General business template

### Output

#### Deliverables
- `ADS-STRATEGY.md`: Complete strategic advertising plan
- `CAMPAIGN-ARCHITECTURE.md`: Campaign structure with naming conventions
- `BUDGET-PLAN.md`: Budget allocation with monthly pacing
- `CREATIVE-BRIEF.md`: Creative production plan with specifications
- `TRACKING-SETUP.md`: Tracking implementation checklist
- `IMPLEMENTATION-ROADMAP.md`: Phased rollout timeline

#### KPI Targets
| Metric | Month 1 | Month 3 | Month 6 | Month 12 |
|--------|---------|---------|---------|----------|
| ROAS | Baseline | Target -20% | Target | Target +20% |
| CPA | Baseline | Target +30% | Target | Target -10% |
| CVR | Baseline | +10% | +20% | +30% |
| CTR | Baseline | +15% | +25% | +30% |
| Budget | Testing | Optimizing | Scaling | Maintaining |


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




