<!-- Updated: 2026-02-11 -->
# Mobile App Paid Advertising Template

## Industry Characteristics

- App install is the primary conversion event
- Post-install events (registration, purchase, subscription) determine true value
- LTV (lifetime value) optimization is critical; not all installs are equal
- App store optimization (ASO) and paid acquisition work together
- Deep linking required for seamless ad-to-app experience
- Attribution complexity; SKAdNetwork (iOS) and Privacy Sandbox (Android)
- High install volume needed for algorithm optimization (especially Google UAC)

## Recommended Platform Mix

| Platform | Role | Budget % | Why |
|----------|------|----------|-----|
| Apple Search Ads | Primary | 25-30% | High-intent (searching App Store), iOS-specific, best CVR |
| Google App (UAC) | Primary | 25-30% | Cross-network reach (Search, Play, YouTube, Display) |
| Meta App Installs | Primary | 20-25% | Precise targeting, Advantage+ App Campaigns |
| TikTok | Secondary | 15-20% | High engagement, young demographics, low CPM |

## Campaign Architecture

```
Account; Meta
â”œâ”€â”€ Advantage+ App Campaigns (AAC)
â”‚   â””â”€â”€ Auto-optimized for app events
â”œâ”€â”€ App Install; Prospecting
â”‚   â”œâ”€â”€ Ad Set: Lookalike 1% of high-LTV users
â”‚   â”œâ”€â”€ Ad Set: Interest-based (app category relevant)
â”‚   â””â”€â”€ Ad Set: Broad (creative-driven, at scale)
â”œâ”€â”€ App Install; Value Optimization
â”‚   â””â”€â”€ Optimize for purchase/subscription (not just install)
â”œâ”€â”€ Re-engagement
â”‚   â”œâ”€â”€ Ad Set: Lapsed users (30-60 days inactive)
â”‚   â”œâ”€â”€ Ad Set: Trial users (didn't subscribe)
â”‚   â””â”€â”€ Ad Set: Free users (upsell to premium)
â””â”€â”€ Testing
    â””â”€â”€ New creative, new audiences, new events

Account; Google
â”œâ”€â”€ UAC; Install Volume
â”‚   â””â”€â”€ Maximize conversions (install)
â”œâ”€â”€ UAC; In-App Action
â”‚   â””â”€â”€ Optimize for registration/purchase/subscription
â”œâ”€â”€ UAC; Value
â”‚   â””â”€â”€ Target ROAS on in-app purchases
â””â”€â”€ UAC; Pre-Registration (if applicable)

Account; Apple Search Ads
â”œâ”€â”€ Brand
â”‚   â””â”€â”€ Exact match on app name
â”œâ”€â”€ Category
â”‚   â”œâ”€â”€ Discovery: Search Match enabled
â”‚   â””â”€â”€ Exact: [category] + app, best [category] app
â”œâ”€â”€ Competitor
â”‚   â””â”€â”€ Competitor app names
â””â”€â”€ Discovery
    â””â”€â”€ Broad match, search match for keyword research

Account; TikTok
â”œâ”€â”€ App Install
â”‚   â”œâ”€â”€ Spark Ads (organic content boosted)
â”‚   â””â”€â”€ In-Feed (demo/tutorial style)
â”œâ”€â”€ Smart+ App Campaigns
â”‚   â””â”€â”€ Auto-optimized
â””â”€â”€ Re-engagement
    â””â”€â”€ Lapsed user deep links
```

## Creative Strategy

### What Works for Mobile Apps
- **App demo videos**: 15-30s showing core functionality
- **Screen recordings**: actual app usage with finger taps/swipes
- **UGC reactions**: users discovering the app for the first time
- **Problem â†’ solution**: "Tired of [problem]? This app fixes it in 10 seconds"
- **Social proof**: "10M+ downloads", "4.8â˜… on App Store"
- **Before/after**: life without app vs with app

### Creative by Platform
| Platform | Format | Length | Notes |
|----------|--------|--------|-------|
| Meta | Video (9:16 + 1:1) | 15-30s | Multiple aspect ratios required |
| Google UAC | Video + image + HTML5 | 15-30s video | Provide 20+ creative assets |
| TikTok | Vertical video (9:16) | 15-30s | Native-looking, not polished |
| Apple Search Ads | App Store screenshots | N/A | Custom Product Pages recommended |

### App Store Creative Alignment
- Ad creative should match App Store listing (message match)
- Custom Product Pages (Apple) for different ad campaigns
- Custom Store Listings (Google Play) for different campaigns
- App preview video on store listing should match ad creative themes

## Targeting Strategy

### Meta
- **Lookalikes**: 1% of highest-LTV users (best), subscribers, power users
- **Interest-based**: app category interests, competitor apps
- **Broad**: works well at scale with Advantage+ App Campaigns
- **Exclusions**: existing app users (device-based), past installers

### Google UAC
- **Targeting is automated**: Google optimizes across Search, YouTube, Play, Display
- **Control levers**: creative assets, bid strategy, geography, language
- **Budget**: minimum $50/day for algorithm learning

### Apple Search Ads
- **Exact match**: high-intent category keywords, competitor names
- **Broad match + Search Match**: keyword discovery
- **Custom Product Pages**: match search intent to landing experience

### Deep Linking (Critical)
- Deferred deep links: new users â†’ install â†’ open to specific content
- Standard deep links: existing users â†’ open to specific screen
- Universal Links (iOS) and App Links (Android) configured
- Attribution parameters passed through deep links

## Budget Guidelines

| Metric | Mobile App Benchmark |
|--------|---------------------|
| Meta CPI (iOS) | $3-$8 |
| Meta CPI (Android) | $1-$4 |
| Google UAC CPI | $1-$5 |
| Apple Search Ads CPI | $2-$5 |
| TikTok CPI | $1-$3 |
| Meta CPA (subscription) | $15-$50 |
| Cost per subscriber | 3-5x CPI |
| Min monthly budget | $5,000+ (Meta + UAC minimum viable) |

### Budget Allocation by App Type
| App Type | Meta % | Google % | TikTok % | Apple % |
|----------|--------|----------|----------|---------|
| Gaming | 35% | 30% | 20% | 15% |
| Subscription (utility) | 40% | 25% | 15% | 20% |
| E-commerce app | 30% | 35% | 20% | 15% |
| Social/community | 30% | 25% | 30% | 15% |

## Bidding Strategy Selection

| Platform | Optimization Goal | Recommended Strategy |
|----------|------------------|--------------------|
| Meta | App installs (volume) | Lowest Cost (Advantage+ App Campaigns) |
| Meta | In-app events | Cost Cap or ROAS Goal |
| Google UAC | Install volume | Maximize Conversions (install) |
| Google UAC | In-app actions | Target CPA (registration/purchase) |
| Google UAC | Revenue | Target ROAS (in-app purchases) |
| Apple Search | Default | Cost-Per-Tap (CPT) manual bidding |
| Apple Search | Scale | Cost-Per-Acquisition (CPA) goal |
| TikTok | <50 conversions/week | Maximum Delivery |
| TikTok | 50+ conversions/week | Cost Cap |

## Attribution & Measurement

- **MMP required**: AppsFlyer, Adjust, Branch, or Singular
- **SKAdNetwork (iOS)**: limited to 63 conversion values, 24-48h delay
- **Privacy Sandbox (Android)**: Attribution Reporting API, Topics API
- **Cohort analysis**: Day 1, Day 7, Day 30 retention rates
- **LTV modeling**: predict 180-day LTV from Day 7 behavior
- **Key formula**: LTV > (CPI Ã— 3) for sustainable growth

## KPI Targets

| Metric | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| CPI | Baseline | -20% | -30% |
| Day 1 Retention | Track | 30%+ | 35%+ |
| Day 7 Retention | Track | 15%+ | 20%+ |
| Install â†’ Registration | Track | 40%+ | 50%+ |
| CPA (key event) | Baseline | Target | Target -15% |
| LTV:CPI Ratio | Track | 2:1 | 3:1+ |

## Common Pitfalls

- Optimizing for installs instead of post-install events (low-quality users)
- Not using an MMP (Mobile Measurement Partner); no cross-platform attribution
- Ignoring organic ASO; paid and organic should work together
- Same creative for iOS and Android (different user behaviors and store layouts)
- Not setting up Custom Product Pages (Apple) / Custom Store Listings (Google Play)
- Deep linking not configured; users land on App Store instead of specific content
- Budget too low for Google UAC (<$50/day, algorithm can't learn)
- Not tracking Day 7+ LTV; overspending on low-retention user segments
- Ignoring SKAdNetwork postback configuration (iOS attribution data lost)




