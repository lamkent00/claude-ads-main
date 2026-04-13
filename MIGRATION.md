# Migration Report

## Summary

This refactor extracts the paid advertising skill system into a portable core plus
platform adapters while keeping the original Claude implementation intact in the
repo root and snapshotted under `adapters/claude/`.

## Move And Rewrite Plan

| Source | Classification | Migration action |
|--------|----------------|------------------|
| `ads/SKILL.md` | mixed | Rewritten as portable orchestrator at `core/skills/ads/SKILL.md`; original copied to `adapters/claude/ads/SKILL.md`. |
| `skills/*/SKILL.md` | mixed | Rewritten to the portable section shape in `core/skills/*/SKILL.md`; originals copied to `adapters/claude/skills/*/SKILL.md`. |
| `ads/references/*.md` | portable | Copied to `core/skills/ads/references/*.md`; provider/runtime-specific references normalized where needed. |
| `skills/ads-plan/assets/*.md` | portable | Copied to `core/skills/ads-plan/assets/*.md`. |
| `scripts/*.py` | mixed | Portable copies placed in `core/skills/ads/scripts/*.py`; original scripts copied to `adapters/claude/scripts/*.py`. |
| `agents/*.md` | adapter-specific | Copied to `adapters/claude/agents/*.md`; Codex audit TOMLs added under `adapters/codex/.codex/agents/*.toml`. |
| `.claude-plugin/*`, `CLAUDE.md`, installer scripts | adapter-specific | Copied to `adapters/claude/`; root copies left intact for compatibility. |
| `evals/*.json` | portable | Copied to `core/evals/`; additional smoke and golden scoring eval scaffolds added. |
| raw `research/*` and `ads/research-sources/*` | mixed / source archive | Copied to `adapters/claude/`; distilled runtime criteria remain in `core/skills/ads/references/`. |
| repo docs and GitHub metadata | mixed / metadata | Left in place; Claude-branded docs copied to `adapters/claude/` where needed. |

The full old path to new path mapping is in `INVENTORY.md`.

## Core Changes

- Created `core/skills/ads` with portable orchestrator, references, scripts, and requirements.
- Created portable `core/skills/ads-*` workflows for all existing sub-skills.
- Rewrote every core `SKILL.md` to use this shape:
  - metadata header with `name` and `description`
  - Purpose
  - When to use
  - Required inputs
  - Workflow
  - Evidence requirements
  - Output artifacts
  - References
  - Scripts
  - Failure modes
- Replaced Claude runtime assumptions in core:
  - slash-command-only wording became workflow labels such as `ads audit`
  - Task tool / fork wording became adapter-managed specialist roles with isolated context
  - `~/.claude/...` paths became `core/skills/...` or adapter-managed paths
  - Claude-branded image provider assumptions became adapter-provided image generation
- Kept scoring, severity labels, quality gates, quick-win logic, checklist IDs, and report artifacts intact.

## Schemas And Evals

Added:

- `core/schemas/audit-input.schema.json`
- `core/schemas/audit-score.schema.json`
- `core/schemas/audit-report.schema.json`
- `core/evals/smoke-audit.json`
- `core/evals/golden-audit-score.json`

Existing `evals/creative-evals.json` was copied to `core/evals/creative-evals.json`.

## Codex Adapter

Added:

- `adapters/codex/AGENTS.md`
- `adapters/codex/.codex/agents/audit-google.toml`
- `adapters/codex/.codex/agents/audit-meta.toml`
- `adapters/codex/.codex/agents/audit-creative.toml`
- `adapters/codex/.codex/agents/audit-budget.toml`
- `adapters/codex/.codex/agents/audit-compliance.toml`

The Codex adapter maps user intent to core workflows, defines audit orchestration,
requires evidence-based findings, and preserves score aggregation and report artifacts.

## Claude Adapter

Added a compatibility snapshot under `adapters/claude/`:

- original `ads/`
- original `skills/`
- original `agents/`
- `.claude-plugin/`
- installer and uninstaller scripts
- original runtime scripts, evals, docs, assets, and raw research archive

The root Claude implementation was not deleted or modified by this migration pass.

## Unresolved Ambiguities

- Codex subagent TOML schema is inferred from local Codex config conventions; no existing `.codex/agents/*.toml` example was present in this workspace.
- The original `audit-tracking` specialist has no requested Codex TOML file. `adapters/codex/AGENTS.md` currently directs Codex to run tracking checks inline unless a later Codex tracking role is added.
- Raw research archives contain useful source material but are not normalized into portable core in this pass. The distilled operational criteria are already represented in `core/skills/ads/references/`.
- Public docs such as `README.md` remain Claude-branded at the repo root to avoid breaking the original package. A portable public README can be added later once the new packaging target is chosen.
- Image generation provider integration is intentionally adapter-managed. Core now defines provider contract and fallback script behavior, but does not choose a platform-specific image runtime.

## TODOs For Antigravity Adapter

- Create `adapters/antigravity/AGENTS.md` with the same core path resolution and evidence rules as the Codex adapter.
- Decide Antigravity's equivalent for specialist role execution and isolated context.
- Add Antigravity specialist definitions for:
  - `audit-google`
  - `audit-meta`
  - `audit-creative`
  - `audit-tracking`
  - `audit-budget`
  - `audit-compliance`
- Wire Antigravity output validation to `core/schemas/audit-score.schema.json`.
- Define how Antigravity loads references on demand without preloading all `core/skills/ads/references/*.md`.
- Decide whether Antigravity image generation uses an adapter-native provider or `core/skills/ads/scripts/generate_image.py`.

## Verification Notes

- Scanned `core/` for Claude runtime markers after normalization.
- Confirmed `core/skills/*/SKILL.md` files exist for the orchestrator and all 17 original sub-skills.
- Confirmed requested Codex agent TOML files exist.
- Confirmed original Claude files remain in the repo root and are also snapshotted under `adapters/claude/`.
