# Codex Adapter: Paid Ads Skill Pack

## Purpose

This adapter maps the portable `core/skills/*` paid advertising workflows onto
Codex orchestration. Keep business logic in `core/`; adapter files may only define
runtime behavior, specialist delegation, file paths, and Codex-specific execution rules.

## Core Path Resolution

- Portable skills: `core/skills/*/SKILL.md`
- Shared references: `core/skills/ads/references/*.md`
- Shared scripts: `core/skills/ads/scripts/*.py`
- Industry templates: `core/skills/ads-plan/assets/*.md`
- Schemas: `core/schemas/*.schema.json`
- Eval scaffolding: `core/evals/*.json`

Load references on demand. Do not preload all reference files before a specific
platform or functional workflow needs them.

## Invocation Mapping

Codex does not require slash commands. Treat these user intents as workflow labels:

| User intent | Core workflow |
|-------------|---------------|
| full audit, PPC audit, account health check | `core/skills/ads-audit/SKILL.md` |
| Google Ads, PMax, Search Ads | `core/skills/ads-google/SKILL.md` |
| Meta, Facebook, Instagram, Advantage+ | `core/skills/ads-meta/SKILL.md` |
| YouTube Ads, Shorts, bumper, pre-roll | `core/skills/ads-youtube/SKILL.md` |
| LinkedIn Ads, B2B, Lead Gen Forms | `core/skills/ads-linkedin/SKILL.md` |
| TikTok Ads, Spark Ads, TikTok Shop | `core/skills/ads-tiktok/SKILL.md` |
| Microsoft/Bing Ads, Copilot Ads | `core/skills/ads-microsoft/SKILL.md` |
| Apple Search Ads, ASA | `core/skills/ads-apple/SKILL.md` |
| creative audit, fatigue, format diversity | `core/skills/ads-creative/SKILL.md` |
| landing page audit | `core/skills/ads-landing/SKILL.md` |
| budget, bidding, scaling, kill list | `core/skills/ads-budget/SKILL.md` |
| media plan, campaign strategy | `core/skills/ads-plan/SKILL.md` |
| competitor ads, ad intelligence | `core/skills/ads-competitor/SKILL.md` |
| brand DNA, brand profile | `core/skills/ads-dna/SKILL.md` |
| campaign brief, ad concepts, copy deck | `core/skills/ads-create/SKILL.md` |
| generate ad images | `core/skills/ads-generate/SKILL.md` |
| product photography | `core/skills/ads-photoshoot/SKILL.md` |

## Audit Orchestration

For a full audit:

1. Collect required context first: industry, monthly spend, primary goal, and active platforms.
2. Request exports, screenshots, pasted metrics, or URLs for the active platforms.
3. Delegate independent scopes to Codex agents when parallel work is available:
   - `audit-google`
   - `audit-meta`
   - `audit-creative`
   - `audit-budget`
   - `audit-compliance`
4. Run conversion-tracking checks inline unless a tracking specialist is added later.
5. Require every specialist to return score JSON matching `core/schemas/audit-score.schema.json` fields where applicable.
6. Validate findings before aggregation:
   - every FAIL/WARNING must include evidence
   - every severity must be one of Critical, High, Medium, Low
   - every checklist result must be PASS, WARNING, FAIL, or N/A
   - N/A items must be excluded from possible score
7. Aggregate platform scores using budget share from `core/skills/ads/references/scoring-system.md`.
8. Produce:
   - `ADS-AUDIT-REPORT.md`
   - `ADS-ACTION-PLAN.md`
   - `ADS-QUICK-WINS.md`
   - optional score JSON conforming to `core/schemas/audit-score.schema.json`

## Evidence Rules

- Prefer direct account exports over screenshots, screenshots over manual metrics, and manual metrics over assumptions.
- State confidence when evidence is partial.
- Do not invent platform status, spend, conversion volume, target CPA/ROAS, or attribution windows.
- Do not recommend broad match without Smart Bidding.
- Do not recommend editing active learning-phase campaigns unless the checklist explicitly justifies it.
- Do not recommend pausing campaigns from insufficient data; use the kill-list data requirements in `core/skills/ads-budget/SKILL.md`.

## Output Rules

- Findings lead with severity, platform, evidence, recommendation, and expected impact.
- Preserve the original scoring thresholds:
  - A: 90-100
  - B: 75-89
  - C: 60-74
  - D: 40-59
  - F: below 40
- Quick Wins require Critical or High severity and estimated fix time under 15 minutes.
- Reference the specific core checklist or reference file used when it materially supports a recommendation.

## Adapter TODOs

- Add a Codex `audit-tracking` specialist TOML if the Codex agent loader supports another role.
- Add adapter-native eval runner wiring for `core/evals/*.json`.
- Decide whether Codex should expose image generation through an MCP tool, local script fallback, or a separate image adapter.
