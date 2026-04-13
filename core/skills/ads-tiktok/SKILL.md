---
name: ads-tiktok
description: "TikTok Ads deep analysis covering creative quality, tracking, bidding, campaign structure, and TikTok Shop. Evaluates 25 checks with emphasis on creative-first strategy, safe zone compliance, and Smart+ campaigns. Use when user says TikTok Ads, TikTok marketing, TikTok Shop, Spark Ads, Smart+, or TikTok campaign."
---

# Ads tiktok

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

1. Collect TikTok Ads data (Ads Manager export, Pixel/Events API status)
2. Read `core/skills/ads/references/tiktok-audit.md` for full 25-check audit
3. Read `core/skills/ads/references/benchmarks.md` for TikTok-specific benchmarks
4. Read `core/skills/ads/references/platform-specs.md` for creative specifications
5. Read `core/skills/ads/references/scoring-system.md` for weighted scoring algorithm
6. Evaluate all applicable checks as PASS, WARNING, or FAIL
7. Calculate TikTok Ads Health Score (0-100)
8. Generate findings report with action plan

### What to Analyze

#### Creative Quality (30% weight)
- â‰¥6 creatives per ad group (T05) [Critical]
- All video 9:16 vertical 1080x1920 (T06) [Critical]
- Native-looking content, not corporate/polished (T07)
- Hook in first 1-2 seconds (T08)
- No creative active >7 days with declining CTR (T09)
- Spark Ads tested: ~3% CTR vs ~2% standard (T10)
- TikTok Shop integration for e-commerce (T20)
- Video Shopping Ads tested (T21)
- Caption SEO with high-intent keywords (T22)
- Trending audio used (sound-on platform) (T23)
- Custom CTA button, not default (T24)
- Safe zone compliance: X:40-940, Y:150-1470 (T25)

#### Technical Setup (25% weight)
- TikTok Pixel installed and firing on all pages (T01)
- Events API + ttclid passback active (T02)
- Standard events configured (ViewContent, AddToCart, Purchase, CompleteRegistration)
- Advanced matching parameters configured

#### Bidding & Budget (20% weight)
- Bid strategy matches goal: Lowest Cost for volume, Cost Cap for efficiency (T11)
- Daily budget â‰¥50x target CPA per ad group (T12)
- Learning phase: â‰¥50 conversions per 7 days per ad group (T13)
- No edits during learning phase (resets learning)

#### Structure & Settings (15% weight)
- Separate campaigns for prospecting vs retargeting (T03)
- Smart+ campaigns tested: 42% adoption, 1.41-1.67 ROAS (T04)
- Search Ads Toggle enabled (T14)
- Placement selection reviewed: TikTok, Pangle, etc. (T15)
- Dayparting aligned with audience activity (T16)

#### Performance (10% weight)
- CTR â‰¥1.0% for in-feed ads (T17)
- CPA within target, 3x Kill Rule applies (T18)
- Average video watch time â‰¥6 seconds (T19)

### Creative-First Strategy

TikTok is a creative-first platform. Unlike Google/Meta where targeting and bidding
drive most performance, TikTok success depends primarily on creative quality.

#### What Makes a TikTok Ad Work
- **Native feel**: looks like organic content, not a polished ad
- **Sound-on**: 93% of TikTok is consumed with sound (never run silent)
- **Fast hooks**: capture attention in 1-2 seconds or lose the viewer
- **Trend alignment**: use trending sounds, formats, and editing styles
- **UGC style**: user-generated content outperforms studio content
- **Vertical only**: 9:16 is non-negotiable (no letterboxed horizontal)

#### Creative Testing Framework
1. Test 3-5 hooks per winning concept
2. Rotate creatives every 5-7 days (fatigue sets in fast)
3. Kill underperformers after 3 days if CTR <0.5%
4. Scale winners by duplicating (not increasing budget on same ad)
5. Repurpose winning concepts, not assets (fresh footage, same angle)

### Safe Zone

All critical text, logos, and CTAs must be within the safe zone:

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   UNSAFE (status)    â”‚  Y: 0-150px
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚                 â”‚UNSAâ”‚
â”‚                 â”‚FE  â”‚
â”‚   SAFE ZONE     â”‚iconâ”‚  X: 40-940px
â”‚   900Ã—1320px    â”‚    â”‚  Y: 150-1470px
â”‚                 â”‚    â”‚
â”‚                 â”‚    â”‚  Right 140px: like/comment/share
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚   UNSAFE (caption)   â”‚  Y: 1470-1920px
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### TikTok Shop Assessment

If e-commerce, evaluate TikTok Shop setup:
- Product catalog connected and synced
- Product detail pages complete (images, descriptions, reviews)
- Video Shopping Ads linking to in-app checkout
- Shop tab on TikTok profile configured
- Affiliate program active (if applicable)
- Shop CVR benchmark: >10% (significantly higher than standard landing page)

### Smart+ Campaigns

- 42% of advertisers have adopted Smart+ (TikTok's automated campaign type)
- Average ROAS: 1.41-1.67
- Best for: e-commerce with product feed, app installs
- Evaluate: is the advertiser testing Smart+ alongside manual campaigns?
- Compare Smart+ performance vs manual for same objectives

### TikTok Context

| Setting | Value |
|---------|-------|
| CPM | 40-60% cheaper than Meta |
| Spark Ads CTR | ~3% (vs ~2% standard) |
| Smart+ adoption | 42% of advertisers |
| Smart+ ROAS | 1.41-1.67 |
| Shop CVR | >10% |
| Available markets | 11 countries (US, UK, ID, MY, PH, SG, TH, VN, JP, KR, BR) |

### Key Thresholds

| Metric | Pass | Warning | Fail |
|--------|------|---------|------|
| CTR (in-feed) | â‰¥1.0% | 0.5-1.0% | <0.5% |
| Creatives per ad group | â‰¥6 | 3-5 | <3 |
| Video watch time | â‰¥6s | 3-6s | <3s |
| Learning conversions | â‰¥50/week | 30-50/week | <30/week |
| Daily budget | â‰¥50x CPA | 20-49x CPA | <20x CPA |
| Creative age (declining) | <7 days | 7-14 days | >14 days |

### Output

#### TikTok Ads Health Score

```
TikTok Ads Health Score: XX/100 (Grade: X)

Creative Quality:  XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (30%)
Technical Setup:   XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆ  (25%)
Bidding & Budget:  XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘  (20%)
Structure:         XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘â–‘â–‘â–‘  (15%)
Performance:       XX/100  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–‘â–‘  (10%)
```

#### Deliverables
- `TIKTOK-ADS-REPORT.md`: Full 25-check findings with pass/warning/fail
- Creative scorecard per ad (hook quality, safe zone, native feel)
- Smart+ vs manual performance comparison
- TikTok Shop readiness assessment (if e-commerce)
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




