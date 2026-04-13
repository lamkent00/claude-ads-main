---
name: ads-budget
description: "Budget allocation and bidding strategy review across all ad platforms. Evaluates spend distribution, bidding strategy appropriateness, scaling readiness, and identifies campaigns to kill or scale. Uses 70/20/10 rule, 3x Kill Rule, and 20% scaling rule. Use when user says budget allocation, bidding strategy, ad spend, ROAS target, media budget, or scaling."
---

# Ads budget

## Purpose
Provide a portable, platform-neutral paid advertising workflow that preserves the original audit criteria, scoring logic, evidence standards, and output quality without assuming a specific host runtime.

## When to use
Use this workflow when the user intent matches the metadata description above. For multi-platform work, collect context first and then route to the relevant platform or functional workflow.

## Required inputs
- Budget and performance data for at least 14 days where available.
- Target CPA/ROAS, monthly spend, platform split, active campaigns, and conversion volume.

## Workflow
Follow the preserved workflow and criteria below. When parallel execution is useful, use adapter-managed specialist roles with isolated context and aggregate their validated findings.

### Preserved workflow and criteria

### Process

1. Collect budget and performance data across all active platforms
2. Read `core/skills/ads/references/budget-allocation.md` for allocation framework
3. Read `core/skills/ads/references/bidding-strategies.md` for strategy decision trees
4. Read `core/skills/ads/references/benchmarks.md` for CPC/CPA benchmarks
5. Read `core/skills/ads/references/scoring-system.md` for health score algorithm
6. **Validate**: confirm spend data covers â‰¥14 days before evaluating kill/scale decisions
7. Evaluate budget allocation, bidding strategy, and scaling readiness
8. **Validate**: verify kill list candidates have sufficient data (â‰¥20 clicks or â‰¥$100 spend) before recommending pause
9. Generate recommendations with kill list and scale list

### Budget Allocation Framework

#### 70/20/10 Rule
- **70%** on proven channels (consistent ROAS/CPA targets met)
- **20%** on scaling channels (showing promise, need more data)
- **10%** on testing channels (new platforms, audiences, creatives)

#### Platform Selection Matrix

| Business Type | Primary | Secondary | Testing |
|---------------|---------|-----------|---------|
| SaaS B2B | Google Search, LinkedIn | Meta, YouTube | TikTok, Microsoft |
| E-commerce | Google Shopping, Meta | TikTok, YouTube | Microsoft, LinkedIn |
| Local Service | Google Search, Google LSA | Meta | Microsoft, YouTube |
| B2B Enterprise | LinkedIn, Google Search | Meta | Microsoft, TikTok |
| Info Products | Meta, YouTube | Google Search | TikTok |
| Mobile App | Meta, Google UAC | TikTok | Apple Search Ads |
| Real Estate | Google Search, Meta | YouTube | Microsoft |
| Healthcare | Google Search | Meta | Microsoft, YouTube |
| Finance | Google Search, Meta | LinkedIn | Microsoft |
| Agency (clients) | Varies by client | N/A | N/A |

#### Budget Sufficiency Rules

| Platform | Minimum Daily | Learning Phase Budget |
|----------|--------------|----------------------|
| Google Search | $20/day | Sufficient for 15+ conv/month |
| Google PMax | $50/day | Sufficient for algorithm optimization |
| Meta | $20/day per ad set | â‰¥5x target CPA per ad set |
| LinkedIn | $50/day Sponsored Content | 15+ conversions/month |
| TikTok | $50/day campaign, $20/day ad group | â‰¥50x target CPA per ad group |
| Microsoft | No strict minimum | Sufficient for stable delivery |

### Bidding Strategy Evaluation

#### Google Ads Bidding Decision Tree

```
Start
â”œâ”€ <30 conversions/month?
â”‚  â””â”€ Use Maximize Clicks (cap CPC at benchmark)
â”‚     â””â”€ When >30 conv/month â†’ Maximize Conversions
â”œâ”€ 30-50 conversions/month?
â”‚  â””â”€ Use Maximize Conversions
â”‚     â””â”€ When stable CPA â†’ Target CPA
â”œâ”€ >50 conversions/month?
â”‚  â””â”€ Use Target CPA
â”‚     â””â”€ When revenue tracking â†’ Target ROAS
â””â”€ Revenue tracking active + >50 conv/month?
   â””â”€ Use Target ROAS
```

#### Meta Ads Bidding
- **Lowest Cost (default)**: best for volume, may have CPA variance
- **Cost Cap**: sets CPA ceiling, may reduce volume
- **Bid Cap**: maximum bid per auction, most control
- **ROAS Goal**: target return on ad spend
- **CBO vs ABO**: CBO for proven campaigns, ABO for testing

#### LinkedIn Bidding
- **Cost Per Send (CPS)**: for Message Ads
- **Maximum Delivery**: for Sponsored Content (recommended)
- **Manual CPC**: for tight budget control
- **Target Cost**: for predictable CPA

#### TikTok Bidding
- **Lowest Cost**: maximize conversions within budget (volume)
- **Cost Cap**: set maximum CPA (efficiency)
- **Bid Cap**: maximum bid per impression
- Budget â‰¥50x CPA per ad group for learning phase exit

#### Microsoft Bidding
- Mirror Google strategy but bid 20-35% lower
- Enhanced CPC for manual campaigns
- Target CPA / Target ROAS for automated

### Scaling Assessment

#### Ready to Scale (Green Light)
- CPA consistently below target for 2+ weeks
- â‰¥50 conversions per week (learning phase exited)
- CTR stable or improving
- ROAS above target
- No creative fatigue signals

#### 20% Rule
Never increase budget by more than 20% at a time:
- Week 1: $100/day â†’ $120/day
- Week 2: $120/day â†’ $144/day
- Week 3: $144/day â†’ $173/day
- Monitor 3-5 days after each increase for performance stability

#### Scaling Methods
1. **Vertical**: increase budget on winning campaigns (20% rule)
2. **Horizontal**: duplicate winning campaigns to new audiences
3. **Platform expansion**: add budget on new platforms
4. **Geographic expansion**: test new markets/regions
5. **Format expansion**: test new ad formats on same platform

### Kill List Assessment

#### 3x Kill Rule
- Any campaign/ad group with CPA >3x target â†’ **flag for pause**
- Review spend in last 14 days with no conversions â†’ **flag for pause**
- Creative with CTR >50% below platform benchmark â†’ **flag for creative kill**

#### Kill Decision Framework
| Scenario | Data Required | Action |
|----------|---------------|--------|
| CPA >3x target | â‰¥7 days data, â‰¥20 clicks | Pause immediately |
| No conversions | â‰¥$100 spend or â‰¥50 clicks | Pause and diagnose |
| CTR <50% of benchmark | â‰¥1,000 impressions | Kill creative, test new |
| ROAS <50% of target | â‰¥14 days data | Reduce budget 50% or pause |

### MER (Marketing Efficiency Ratio)

```
MER = Total Revenue / Total Marketing Spend
```

- Assess blended efficiency across all platforms
- Target MER varies by business: 3x-10x depending on margins
- Use MER to evaluate overall health, not just per-platform ROAS
- Incrementality testing recommended for MER accuracy

### Output

#### Budget & Bidding Assessment

```
Budget Allocation Health

Allocation Strategy:  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  XX/100
Bidding Strategies:   â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆ  XX/100
Scaling Readiness:    â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘  XX/100
Budget Sufficiency:   â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘â–‘â–‘  XX/100
```

#### Deliverables
- `BUDGET-STRATEGY-REPORT.md`: Full allocation and bidding analysis
- Current vs recommended budget split (pie chart data)
- Bidding strategy recommendations per platform/campaign
- Scale list: campaigns ready for more budget
- Kill list: campaigns/ad groups to pause immediately
- MER analysis and trend
- Quick Wins for immediate budget optimization


## Evidence requirements
- Tie every finding to account data, exports, screenshots, pasted metrics, landing page evidence, or clearly named assumptions.
- Mark missing data as `Not provided` or `N/A`; do not convert missing evidence into a fail unless the checklist explicitly requires the item.
- Use PASS, WARNING, FAIL, or N/A for checklist items and keep the severity labels Critical, High, Medium, and Low.
- Preserve the weighted scoring algorithm and grade thresholds from `core/skills/ads/references/scoring-system.md`.
- Do not recommend destructive account changes without sufficient lookback data and a stated confidence level.

## Output artifacts
- `BUDGET-STRATEGY-REPORT.md`.
- Kill list, scale list, budget split data, and MER analysis.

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




