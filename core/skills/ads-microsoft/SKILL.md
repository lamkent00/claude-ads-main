---
name: ads-microsoft
description: "Microsoft/Bing Ads deep analysis covering search, Performance Max, Audience Network, and Copilot integration. Evaluates 20 checks with focus on Google import validation, unique Microsoft features, and cost advantage assessment. Use when user says Microsoft Ads, Bing Ads, Bing PPC, Copilot ads, or Microsoft campaign."
---

# Ads microsoft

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

1. Collect Microsoft Ads data (account export, UET tag status, import results)
2. Read `core/skills/ads/references/microsoft-audit.md` for full 20-check audit
3. Read `core/skills/ads/references/benchmarks.md` for Microsoft-specific benchmarks
4. Read `core/skills/ads/references/scoring-system.md` for weighted scoring
5. Evaluate all applicable checks as PASS, WARNING, or FAIL
6. Calculate Microsoft Ads Health Score (0-100)
7. Generate findings report with action plan

### What to Analyze

#### Technical Setup (25% weight)
- UET tag installed and firing on all pages (MS01)
- Enhanced conversions enabled (MS02)
- Google Ads import validated: URLs, extensions, bids, goals (MS03)

#### Syndication & Bidding (20% weight)
- Search partner network reviewed, low-performers excluded (MS04)
- Audience Network enabled only if testing intentionally (MS05)
- Bid targets 20-35% lower than Google (CPC advantage) (MS06)
- Target New Customers enabled for PMax, Beta 2026 (MS07)

#### Campaign Structure (20% weight)
- Campaign structure mirrors Google or follows best practices (MS08)
- Budget proportional to Bing volume: typically 20-30% of Google (MS09)
- LinkedIn profile targeting for B2B (unique advantage) (MS10)

#### Creative & Extensions (20% weight)
- RSA: â‰¥8 headlines, â‰¥3 descriptions (MS11)
- Multimedia Ads tested (unique rich format) (MS12)
- Ad copy optimized for Bing demographics (MS13)
- Action Extension utilized (unique to Microsoft) (MS19)
- Filter Link Extension tested (MS20)

#### Settings & Performance (15% weight)
- Copilot chat placement enabled for PMax: 73% CTR lift (MS14)
- Conversion goals configured natively, not relying on imported (MS15)
- CPC 20-40% lower than Google for same keywords (MS16)
- CVR comparable to Google, not >50% lower (MS17)
- Impression share tracked for brand and top terms (MS18)

### Google Import Validation

Most Microsoft Ads accounts start as Google Ads imports. Critical validation:

#### What Transfers Correctly
- Campaign structure and ad groups
- Keywords and match types
- RSA headlines and descriptions
- Basic bid strategies

#### What Needs Manual Review
- **URLs**: verify all landing page URLs are correct post-import
- **Extensions**: not all Google extensions have Microsoft equivalents
- **Bid amounts**: should be 20-35% lower (don't import Google bids as-is)
- **Conversion goals**: re-create natively for better tracking
- **Audiences**: import may miss segments, verify all are present
- **Negative keywords**: verify shared negative lists transferred

#### Import Schedule
- Auto-import: useful but review changes monthly
- Manual import: more control, recommended for large accounts
- Never import without post-import audit

### Copilot Integration

Microsoft's AI assistant creates unique ad opportunities:

#### Copilot Chat Ads
- Available in Performance Max campaigns
- 73% CTR lift reported in chat placement
- Copilot Checkout launched Jan 2026 (in-chat purchase)
- Natural language ad delivery (conversational context)

#### How to Evaluate
- Is Copilot placement enabled? (If not, HIGH priority for PMax)
- What % of impressions/clicks come from Copilot?
- CTR/CVR comparison: Copilot vs traditional placements
- Ad copy quality: does it read well in conversational context?

### Microsoft-Unique Features

These features are exclusive to Microsoft Ads; evaluate adoption:

| Feature | Description | Priority |
|---------|-------------|----------|
| Multimedia Ads | Image-rich search ads with visual elements | Medium |
| Action Extension | CTA button directly in search ad | Medium |
| Filter Link Extension | Filterable category links in ad | Low |
| LinkedIn Profile Targeting | Target by company, industry, job function | High (B2B) |
| Copilot Chat Placement | Ads within Copilot conversations | High |

### Bing Demographic Context

Microsoft Ads reach a distinct audience:
- Older demographic (35-65+ over-indexed)
- Higher household income (top 25% income brackets)
- Desktop-heavy (Windows default browser = Edge = Bing)
- Enterprise/corporate users (Office 365 integration)

Ad copy optimization for this audience:
- Professional tone, less casual than Google/Meta
- Emphasize quality, reliability, premium positioning
- Desktop-optimized landing pages matter more
- B2B messaging resonates strongly

### Key Thresholds

| Metric | Pass | Warning | Fail |
|--------|------|---------|------|
| CTR (Search) | â‰¥2.83% | 1.5-2.83% | <1.5% |
| CPC (Search) | â‰¤$1.55 | $1.55-2.50 | >$2.50 |
| CPC vs Google | 20-40% lower | 10-20% lower | Same or higher |
| CVR vs Google | Within 20% | 20-50% lower | >50% lower |
| Impression share (brand) | â‰¥80% | 60-80% | <60% |

### Output

#### Microsoft Ads Health Score

```
Microsoft Ads Health Score: XX/100 (Grade: X)

Technical Setup:   XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (25%)
Syndication:       XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆ  (20%)
Structure:         XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘  (20%)
Creative:          XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘â–‘â–‘  (20%)
Settings:          XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (15%)
```

#### Deliverables
- `MICROSOFT-ADS-REPORT.md`: Full 20-check findings with pass/warning/fail
- Google import validation results
- Copilot integration readiness assessment
- Cost advantage analysis (CPC savings vs Google)
- Microsoft-unique feature adoption checklist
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




