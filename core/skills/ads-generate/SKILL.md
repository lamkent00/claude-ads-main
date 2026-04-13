---
name: ads-generate
description: "AI image generation for paid ad creatives. Reads campaign-brief.md and brand-profile.json to produce platform-sized ad images using image generation provider. Requires a configured image generation provider. Triggers on: generate ads, create images, make ad creatives, generate visuals, create ad images, generate campaign images, make the images, generate from brief."
---

# Ads generate

## Purpose
Provide a portable, platform-neutral paid advertising workflow that preserves the original audit criteria, scoring logic, evidence standards, and output quality without assuming a specific host runtime.

## When to use
Use this workflow when the user intent matches the metadata description above. For multi-platform work, collect context first and then route to the relevant platform or functional workflow.

## Required inputs
- `campaign-brief.md` and `brand-profile.json` when available.
- Platform, format, dimensions/aspect ratio, and image generation provider configuration.
- Optional reference imagery.

## Workflow
Follow the preserved workflow and criteria below. When parallel execution is useful, use adapter-managed specialist roles with isolated context and aggregate their validated findings.

### Preserved workflow and criteria

Generates platform-sized ad creative images from your campaign brief and brand
profile. Uses image generation provider as the image generation provider.

### Quick Reference

| Command | What it does |
|---------|-------------|
| `ads generate` | Generate all images from campaign-brief.md |
| `ads generate --platform meta` | Generate Meta assets only |
| `ads generate --prompt "text" --ratio 9:16` | Standalone generation without brief |

### Environment Setup

**Required before running:**

- Requires a configured image generation provider
- Run `provider setup` to configure API key and MCP
- Fallback: if provider is not available, use `scripts/generate_image.py` (deprecated)

If image generation provider is not installed, this skill will display setup instructions
and stop. It will never fail silently.

### Process

#### Step 1: Verify image generation provider

Verify image generation provider is installed (run `provider setup` to check). If not installed,
display setup instructions and exit.

#### Step 2: Locate Source Files

Check for:
- `campaign-brief.md` â†’ primary source for prompts and dimensions
- `brand-profile.json` â†’ brand color/style injection (optional but recommended)

**If campaign-brief.md is found**: Use `## Image Generation Briefs` section as the
generation job list.

**If no campaign-brief.md**: Enter standalone mode (Step 2b).

##### Step 2b: Standalone Mode

Ask the user:
1. Generation prompt (what should the image show?)
2. Target platform (to set correct dimensions)
3. Output filename (optional)

Then skip to Step 5.

#### Step 3: Read Provider Config

Load `core/skills/ads/references/image-providers.md` to confirm:
- Active provider pricing (show user the cost estimate)
- Rate limits for current tier
- Batch API availability

#### Step 4: Read Platform Specs

For each platform in the campaign brief, load the relevant spec reference:
- `core/skills/ads/references/meta-creative-specs.md`
- `core/skills/ads/references/google-creative-specs.md`
- `core/skills/ads/references/tiktok-creative-specs.md`
- `core/skills/ads/references/linkedin-creative-specs.md`
- `core/skills/ads/references/youtube-creative-specs.md`
- `core/skills/ads/references/microsoft-creative-specs.md`

#### Step 5: Prepare Provider Configuration

Create provider brand preset from brand-profile.json if one does not already exist
at `adapter provider state directory/presets/{brand-slug}.json`.

Select Provider domain mode based on campaign brief content:
- **Product**: e-commerce, packshots
- **Editorial**: brand awareness, lifestyle
- **Cinema**: video thumbnails, dramatic
- **UI/Web**: app install, SaaS
- **Portrait**: testimonials, people

#### Step 6: Spawn Visual Designer Specialist Role

Spawn the `visual-designer` specialist role using the adapter-managed parallel workers with isolated context,
passing the selected domain mode and preset name.

The specialist role will:
- Parse the image generation briefs from campaign-brief.md
- Inject brand colors and mood from brand-profile.json
- Use image generation provider with the configured domain mode for each asset
- Save to `./ad-assets/[platform]/[concept]/` directory structure
- Write `generation-manifest.json`

#### Step 7: Validate with Format Adapter

After the visual-designer completes, spawn the `format-adapter` specialist role
with `isolated context` to validate dimensions and report missing formats.

#### Step 8: Quality Gate

Use the adapter vision model to assess each generated image against the brief (score 1 to 10
on brand alignment, composition, platform fit). If any image scores below 6,
regenerate once with an adjusted prompt.

#### Step 9: Aggregate Costs

Read provider cost data from `adapter provider state directory/costs.json` and include total creative spend
in generation-manifest.json.

#### Step 10: Report Results

Present a summary:
```
Generation complete:

  Generated assets:
    âœ“ ./ad-assets/meta/concept-1/feed-1080x1350.png
    âœ“ ./ad-assets/tiktok/concept-1/vertical-1080x1920.png
    âœ— ./ad-assets/google/concept-1/landscape-1200x628.png [error reason]

  Format validation: See format-report.md

  Cost: $[N] total creative spend (from adapter provider state directory/costs.json)

  Next steps:
    1. Review assets in ./ad-assets/
    2. Check format-report.md for any missing formats
    3. Upload to your ad platform managers
```

### Cost Transparency

Before generating, estimate and show the cost:
- Count the number of image briefs in campaign-brief.md
- Show estimated cost based on provider pricing tiers
- If >$1.00, ask for confirmation before proceeding

### Standalone Mode (No campaign-brief.md)

When running without a campaign brief:

```
Platform target â†’ dimensions used:
  meta-feed     â†’ 1080Ã—1350 (4:5)
  meta-reels    â†’ 1080Ã—1920 (9:16)
  tiktok        â†’ 1080Ã—1920 (9:16)
  google-pmax   â†’ 1200Ã—628 (1.91:1)
  linkedin      â†’ 1080Ã—1080 (1:1)
  youtube       â†’ 1280Ã—720 (16:9)
  youtube-short â†’ 1080Ã—1920 (9:16)
```

Use `provider generation tool` directly with the specified prompt and aspect ratio.

### Reference Files

- `core/skills/ads/references/image-providers.md`: provider config, pricing, limits
- `core/skills/ads/references/[platform]-creative-specs.md`: per-platform specs
- `core/skills/ads/references/brand-dna-template.md`: brand injection schema


## Evidence requirements
- Tie every finding to account data, exports, screenshots, pasted metrics, landing page evidence, or clearly named assumptions.
- Mark missing data as `Not provided` or `N/A`; do not convert missing evidence into a fail unless the checklist explicitly requires the item.
- Use PASS, WARNING, FAIL, or N/A for checklist items and keep the severity labels Critical, High, Medium, and Low.
- Preserve the weighted scoring algorithm and grade thresholds from `core/skills/ads/references/scoring-system.md`.
- Do not recommend destructive account changes without sufficient lookback data and a stated confidence level.

## Output artifacts
- Generated ad assets in `ad-assets/`.
- Generation summary with provider, dimensions, costs when available, and validation notes.

## References
- `core/skills/ads/references/scoring-system.md`
- `core/skills/ads/references/benchmarks.md`

## Scripts
- `core/skills/ads/scripts/generate_image.py`: fallback pluggable image generation.

## Failure modes
- If required context is missing, ask only for the minimum additional data needed to avoid generic recommendations.
- If platform exports are unavailable, proceed from screenshots or manual data and lower confidence where evidence is incomplete.
- If adapter-managed specialist roles are unavailable, run the same checks inline and sequentially.
- If a referenced file or script is unavailable, continue with the known criteria and flag the missing dependency as a TODO rather than inventing replacement logic.





