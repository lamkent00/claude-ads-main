---
name: ads-audit
description: "Full multi-platform paid advertising audit with parallel specialist-role delegation. Analyzes Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, and Microsoft Ads accounts. Generates health score per platform and aggregate score. Use when user says audit, full ad check, analyze my ads, account health check, or PPC audit."
---

# Ads audit

## Purpose
Provide a portable, platform-neutral paid advertising workflow that preserves the original audit criteria, scoring logic, evidence standards, and output quality without assuming a specific host runtime.

## When to use
Use this workflow when the user intent matches the metadata description above. For multi-platform work, collect context first and then route to the relevant platform or functional workflow.

## Required inputs
- Industry/business type, monthly ad spend, primary goal, active platforms.
- Account exports, screenshots, or pasted metrics for each active platform.
- Target CPA/ROAS and attribution windows where available.

## Workflow
Follow the preserved workflow and criteria below. When parallel execution is useful, use adapter-managed specialist roles with isolated context and aggregate their validated findings.

### Preserved workflow and criteria

### Process

1. **Collect account data**: request exports, screenshots, or API access
2. **Validate**: confirm at least one platform's data is available before proceeding
3. **Detect business type**: analyze account signals per ads orchestrator
4. **Identify active platforms**: determine which platforms are in use
5. **Delegate to specialist roles** (if available, otherwise run inline sequentially):
   - `audit-google`: Conversion tracking, wasted spend, structure, keywords, ads, settings (G01-G74)
   - `audit-meta`: Pixel/CAPI health, creative fatigue, structure, audience (M01-M46)
   - `audit-creative`: LinkedIn, TikTok, Microsoft creative checks + cross-platform synthesis
   - `audit-tracking`: LinkedIn, TikTok, Microsoft tracking + cross-platform tracking health
   - `audit-budget`: LinkedIn, TikTok, Microsoft budget/bidding + cross-platform allocation
   - `audit-compliance`: All-platform compliance, settings, performance benchmarks
6. **Validate**: verify each specialist role returned valid scores with required fields before aggregating
7. **Score**: calculate per-platform and aggregate Ads Health Score (0-100)
8. **Report**: generate prioritized action plan with Quick Wins

### Data Collection

Ask the user for available data. Accept any combination:
- Google Ads: account export, Change History, Search Terms Report
- Meta Ads: Ads Manager export, Events Manager screenshot, EMQ scores
- LinkedIn Ads: Campaign Manager export, Insight Tag status
- TikTok Ads: Ads Manager export, Pixel/Events API status
- Microsoft Ads: account export, UET tag status, import validation results

If no exports available, audit from screenshots or manual data entry.

### Scoring

Read `core/skills/ads/references/scoring-system.md` for full algorithm.

#### Per-Platform Weights

| Platform | Category Weights |
|----------|-----------------|
| Google | Conversion 25%, Waste 20%, Structure 15%, Keywords 15%, Ads 15%, Settings 10% |
| Meta | Pixel/CAPI 30%, Creative 30%, Structure 20%, Audience 20% |
| LinkedIn | Tech 25%, Audience 25%, Creative 20%, Lead Gen 15%, Budget 15% |
| TikTok | Creative 30%, Tech 25%, Bidding 20%, Structure 15%, Performance 10% |
| Microsoft | Tech 25%, Syndication 20%, Structure 20%, Creative 20%, Settings 15% |

#### Aggregate Score

```
Aggregate = Sum(Platform_Score x Platform_Budget_Share)
Grade: A (90-100), B (75-89), C (60-74), D (40-59), F (<40)
```

### Output Files

- `ADS-AUDIT-REPORT.md`: Comprehensive multi-platform findings
- `ADS-ACTION-PLAN.md`: Prioritized recommendations (Critical > High > Medium > Low)
- `ADS-QUICK-WINS.md`: Items fixable in <15 minutes with high impact

### Report Structure

#### Executive Summary
- Aggregate Ads Health Score (0-100) with grade
- Per-platform scores
- Business type detected
- Active platforms identified
- Top 5 critical issues across all platforms
- Top 5 quick wins across all platforms

#### Per-Platform Sections
Each platform section includes:
- Platform Health Score with grade
- Category breakdown with pass/warning/fail per check
- Platform-specific Quick Wins
- Detailed findings with remediation steps

#### Cross-Platform Analysis
- Budget allocation assessment (actual vs recommended)
- Tracking consistency (are all platforms tracking the same events?)
- Creative consistency (is messaging aligned across platforms?)
- Attribution overlap (are platforms double-counting conversions?)

#### Strategic Recommendations
- Platform prioritization based on business type
- Budget reallocation recommendations
- Scaling opportunities (platforms/campaigns ready to scale)
- Kill list (campaigns/ad groups to pause immediately)

### Priority Definitions

- **Critical**: Revenue/data loss risk (fix immediately)
- **High**: Significant performance drag (fix within 7 days)
- **Medium**: Optimization opportunity (fix within 30 days)
- **Low**: Best practice, minor impact (backlog)

### Quick Wins Criteria

```
IF severity == "Critical" OR severity == "High"
AND estimated_fix_time < 15 minutes
THEN flag as Quick Win
SORT BY (severity_multiplier x estimated_impact) DESC
```


## Evidence requirements
- Tie every finding to account data, exports, screenshots, pasted metrics, landing page evidence, or clearly named assumptions.
- Mark missing data as `Not provided` or `N/A`; do not convert missing evidence into a fail unless the checklist explicitly requires the item.
- Use PASS, WARNING, FAIL, or N/A for checklist items and keep the severity labels Critical, High, Medium, and Low.
- Preserve the weighted scoring algorithm and grade thresholds from `core/skills/ads/references/scoring-system.md`.
- Do not recommend destructive account changes without sufficient lookback data and a stated confidence level.

## Output artifacts
- `ADS-AUDIT-REPORT.md` comprehensive findings.
- `ADS-ACTION-PLAN.md` prioritized recommendations.
- `ADS-QUICK-WINS.md` high-impact fixes under 15 minutes.
- Score JSON conforming to `core/schemas/audit-score.schema.json` when machine-readable output is requested.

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




