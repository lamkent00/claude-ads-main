# Bidding Strategy Decision Trees

<!-- Updated: 2026-02-10 -->
<!-- Sources: Google Research PDF 2, research notes, Gemini Research -->

## Google Ads Bidding Decision Engine

### Strategy Selection Flow

```
START â†’ How many conversions in last 30 days?

â”Œâ”€ < 15 conversions â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â†’ Maximize Clicks (cold start)             â”‚
â”‚  â†’ Set Max CPC = Target_CPA / (CVR Ã— 1.5)  â”‚
â”‚  â†’ Learning: 3-5 days                       â”‚
â”‚  â†’ Monitor until 15+ conversions achieved    â”‚
â”‚  â†’ OR use Manual CPC if full control needed  â”‚
â”‚  â†’ NOTE: eCPC deprecated March 31, 2025      â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

â”Œâ”€ 15-29 conversions â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â†’ Maximize Conversions (uncapped)          â”‚
â”‚  â†’ Learning: 7-14 days                      â”‚
â”‚  â†’ Transition when CPA SD < 20% over 14d   â”‚
â”‚  â†’ THEN switch to Target CPA               â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

â”Œâ”€ 30+ conversions, NO dynamic values â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â†’ Target CPA                               â”‚
â”‚  â†’ Strict: 30+ (Google says 15, but 30+     â”‚
â”‚    for reliable performance, 50+ ideal)      â”‚
â”‚  â†’ Set at: 1.1x-1.2x historical CPA        â”‚
â”‚  â†’ Adjust: Max 10% change every 14 days     â”‚
â”‚  â†’ Never lower by more than 15% at once     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

â”Œâ”€ 50+ conversions WITH dynamic values â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â†’ Target ROAS                              â”‚
â”‚  â†’ Requires dynamic conversion values        â”‚
â”‚  â†’ Set at: EXACT historical ROAS            â”‚
â”‚  â†’ Formula: Bid = P(conv) Ã— Value Ã— 1/tROASâ”‚
â”‚  â†’ Adjust: Same rules as tCPA              â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

### Smart Bidding Exploration (Google, 2025+)

An opt-in feature for Target ROAS campaigns that temporarily eases
ROAS targets to discover new, untapped search traffic:

- **Effect**: +18% more unique search query categories, +19% more conversions
- **How it works**: Algorithm temporarily relaxes ROAS constraints to
  enter auctions it would normally skip, testing new user segments
- **When to enable**: Stable tROAS campaigns with 50+ conversions/month
  seeking incremental growth beyond current query coverage
- **When to avoid**: Tight-margin accounts or campaigns already spending
  full budget (exploration adds volume, not just efficiency)
- **Available on**: Target ROAS bid strategies only

â”Œâ”€ Brand Protection campaigns â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â†’ Target Impression Share                  â”‚
â”‚  â†’ Target: 95-100% on brand keywords        â”‚
â”‚  â†’ No conversion data requirement           â”‚
â”‚  â†’ Search only (not available elsewhere)     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

SPECIAL CASES:
- PMax: Always uses Maximize Conversions or Maximize Conv Value
- Demand Gen: Supports Target CPC (new), tCPA, tROAS, Max Clicks
- Display Pay per Conversion: Eligibility required
```

### Attribution Model (Google)
- **DDA (Data-Driven Attribution) is now MANDATORY default** (September 2025)
- Only two models remain: DDA and Last Click
- All rule-based models deprecated (first-click, linear, time decay, position-based)
- No minimum data threshold for DDA
- Impact on bidding: DDA distributes conversion credit across touchpoints, affecting Smart Bidding signals

### Portfolio Bid Strategies

When to use portfolios:
- Multiple campaigns each with <15 conv, but combined >30
- Need cross-campaign budget optimization
- **CPC Cap Hack**: Only way to set max CPC bid on tCPA/tROAS

Rules:
- Minimum 3 campaigns per portfolio for meaningful data
- Group campaigns with similar target CPAs/ROAS
- Never mix brand and non-brand in same portfolio

### Transition Triggers (Google)

| From | To | Trigger |
|------|----|---------|
| Maximize Clicks | Maximize Conversions | 15+ conversions in 30 days |
| Maximize Conversions | Target CPA | CPA SD <20% over 14 days + 30+ conv |
| Target CPA | Target ROAS | 50+ conv + dynamic values available |
| Manual CPC | Maximize Clicks | Ready to test automation |
| Any | Target Impression Share | Brand protection need identified |

---

## Meta Ads Bidding Decision Engine

### Auction Formula

```
Total Value = Bid Ã— Estimated Action Rate + User Value
```

### Strategy Selection

```
DEFAULT (90% of campaigns):
  â†’ Lowest Cost (no cap)
  â†’ Best for: Most campaigns, volume maximization
  â†’ Risk: CPA can spike during high-competition (Q4)

IF need cost predictability:
  â†’ Cost Cap
  â†’ Set at: 1.2x - 1.5x target CPA
  â†’ Best for: Scaling with margin protection
  â†’ Risk: Under-delivery if cap too aggressive

IF need strict cost control:
  â†’ Bid Cap
  â†’ Set at: 2x - 3x target CPA
  â†’ Best for: Experienced advertisers with clear unit economics
  â†’ Risk: Significant under-delivery if too low

IF e-commerce with revenue tracking:
  â†’ ROAS Goal
  â†’ Best for: Advantage+ Sales Campaigns
  â†’ Requires: Purchase event + dynamic values

IF high-value diverse products:
  â†’ Highest Value
  â†’ Prioritizes high-value conversions
  â†’ Best for: Wide AOV range
```

### CBO vs ABO Decision

```
IF daily_budget < $100:
  â†’ ABO (manual control for testing)

IF daily_budget $100-$500:
  â†’ Test both; CBO if similar audiences, ABO if diverse

IF daily_budget > $500:
  â†’ CBO (Advantage+ Campaign Budget)
  â†’ Let Meta optimize distribution

NOTE: Advantage+ Sales/Leads auto-enable CBO
```

### Learning Phase Rules

**Exit criteria:** 50 conversions per week per ad set

**Reset triggers (avoid during learning):**
- Budget change >20%
- Any targeting change
- Creative edit (even text)
- Bid strategy change
- Pausing >7 days

**If "Learning Limited":**
1. Broaden audience
2. Increase budget
3. Switch to higher-funnel event (AddToCart instead of Purchase)
4. Consolidate ad sets
5. Ensure daily budget â‰¥5Ã— target CPA

---

## LinkedIn Ads Bidding

### Strategy Selection

```
Sponsored Content:
  â†’ Maximum Delivery (recommended default)
  â†’ Manual Bidding (for CPC control, experienced only)
  â†’ Minimum daily budget: $10/day (recommend $50+)

Message Ads:
  â†’ CPS (Cost Per Send): bid aggressively
  â†’ Frequency cap: 1 per 30-45 days per user
  â†’ Win the auction for limited inbox slot

Lead Gen Forms:
  â†’ Lowest Cost or Manual CPC
  â†’ 13% CVR benchmark (3.25Ã— landing pages)

Conversation Ads:
  â†’ CPS: similar to Message Ads
  â†’ 10-12% CTR benchmark

TLA (Thought Leader Ads):
  â†’ Allocate â‰¥30% budget
  â†’ CPC $2.29-$4.14 (vs $13.23 standard)

Accelerate Campaigns:
  â†’ AI-powered end-to-end
  â†’ 42% lower CPA, 21% lower CPL
```

---

## TikTok Ads Bidding

### Strategy Selection

```
DEFAULT:
  â†’ Lowest Cost (volume maximization)
  â†’ Most common, good starting point

IF margin protection needed:
  â†’ Cost Cap
  â†’ Set target CPA, system tries to stay near

IF strict cost control needed:
  â†’ Bid Cap
  â†’ Controls maximum bid per auction (not average CPA)
  â†’ Set at 2-3x target CPA initially
  â†’ Best for: retargeting, competitive niches (Q4/BFCM)
  â†’ Risk: significant under-delivery if set too aggressively

IF Smart+ campaign:
  â†’ Modular automation (choose per module)
  â†’ Up to 30 ad groups, 50 creatives per asset group

GMV Max (TikTok Shop):
  â†’ Default/only for Shop campaigns (July 2025)
  â†’ Optimizes for Gross Merchandise Value
```

### Budget Rules
- Campaign minimum: $50/day
- Ad group minimum: $20/day
- Budget should be â‰¥50Ã— target CPA per ad group (provides sufficient learning room)
- Learning phase: ~50 conversions in 7 days

---

## Microsoft Ads Bidding

### Strategy Selection

```
IF importing from Google:
  â†’ Match Google bid strategy
  â†’ Validate settings transferred correctly
  â†’ Adjust targets (typically 20-35% lower CPC on Bing)

IF native campaign:
  â†’ Same strategy framework as Google
  â†’ Lower CPC targets (expect $1.20-$1.55 avg)
  â†’ Enable Copilot placement for PMax

PMax on Microsoft:
  â†’ Enable "Target New Customers" (Beta 2026)
  â†’ Copilot chat placement: 73% higher CTR
  â†’ LinkedIn profile targeting (unique)
```

---

## Cross-Platform Bidding Red Flags

| Red Flag | Severity | Platform | Action |
|----------|----------|----------|--------|
| Broad Match + Manual CPC | Critical | Google | Switch to Smart Bidding or Exact Match |
| tCPA <50% of actual CPA | Critical | Google | Unrealistic target; set at 1.1-1.2Ã— historical |
| Smart Bidding with <15 conv/month | High | Google | Use Manual CPC or Maximize Clicks |
| >50% ad sets "Learning Limited" | Critical | Meta | Consolidate, broaden audience, increase budget |
| Cost Cap below historical CPA | High | Meta | Set at 1.2-1.5Ã— target, not below |
| Daily budget <5Ã— CPA | High | Meta | Increase budget or switch to higher-funnel event |
| Budget < $50/day campaign | High | TikTok | Increase to minimum or consolidate |
| No negative keywords with Broad Match | Critical | Google | Add themed negative lists immediately |
| No Portfolio strategy for low-vol campaigns | Medium | Google | Group <15 conv campaigns into portfolio |




