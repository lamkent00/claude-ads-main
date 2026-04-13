# File Inventory Report

This report classifies every file from the pre-refactor repository tree and maps it to the extracted portable core, the Claude adapter snapshot, or an unchanged repo-root location. The original root files were left in place for compatibility.

| Old path | Classification | New path | Notes |
|---|---|---|---|
| `.claude-plugin/marketplace.json` | adapter-specific | adapters/claude/.claude-plugin/marketplace.json | Claude plugin metadata. |
| `.claude-plugin/plugin.json` | adapter-specific | adapters/claude/.claude-plugin/plugin.json | Claude plugin metadata. |
| `.gitattributes` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `.github/dependabot.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/ISSUE_TEMPLATE/config.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/PULL_REQUEST_TEMPLATE.md` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/release.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/workflows/ci.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.github/workflows/dependabot-automerge.yml` | adapter-specific | unchanged in repo root | Repository automation still references current project/package assumptions. |
| `.gitignore` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `ads/references/benchmarks.md` | portable | core/skills/ads/references/benchmarks.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/bidding-strategies.md` | portable | core/skills/ads/references/bidding-strategies.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/brand-dna-template.md` | portable | core/skills/ads/references/brand-dna-template.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/budget-allocation.md` | portable | core/skills/ads/references/budget-allocation.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/compliance.md` | portable | core/skills/ads/references/compliance.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/conversion-tracking.md` | portable | core/skills/ads/references/conversion-tracking.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/copy-frameworks.md` | portable | core/skills/ads/references/copy-frameworks.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/gaql-notes.md` | portable | core/skills/ads/references/gaql-notes.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/google-audit.md` | portable | core/skills/ads/references/google-audit.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/google-creative-specs.md` | portable | core/skills/ads/references/google-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/image-providers.md` | portable | core/skills/ads/references/image-providers.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/linkedin-audit.md` | portable | core/skills/ads/references/linkedin-audit.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/linkedin-creative-specs.md` | portable | core/skills/ads/references/linkedin-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/meta-audit.md` | portable | core/skills/ads/references/meta-audit.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/meta-creative-specs.md` | portable | core/skills/ads/references/meta-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/microsoft-audit.md` | portable | core/skills/ads/references/microsoft-audit.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/microsoft-creative-specs.md` | portable | core/skills/ads/references/microsoft-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/platform-specs.md` | portable | core/skills/ads/references/platform-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/scoring-system.md` | portable | core/skills/ads/references/scoring-system.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/tiktok-audit.md` | portable | core/skills/ads/references/tiktok-audit.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/tiktok-creative-specs.md` | portable | core/skills/ads/references/tiktok-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/voice-to-style.md` | portable | core/skills/ads/references/voice-to-style.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/references/youtube-creative-specs.md` | portable | core/skills/ads/references/youtube-creative-specs.md | Portable checklist/reference content; normalized where provider-specific. |
| `ads/research-sources/claude-research.md` | adapter-specific | adapters/claude/ads/research-sources/claude-research.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/research-sources/gemini-research.md` | adapter-specific | adapters/claude/ads/research-sources/gemini-research.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/research-sources/google-audit-checklists.md` | adapter-specific | adapters/claude/ads/research-sources/google-audit-checklists.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/research-sources/google-optimization-logic.md` | adapter-specific | adapters/claude/ads/research-sources/google-optimization-logic.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/research-sources/google-platform-specs.md` | adapter-specific | adapters/claude/ads/research-sources/google-platform-specs.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/research-sources/README.md` | adapter-specific | adapters/claude/ads/research-sources/README.md | Raw source archive kept out of core to avoid source/runtime coupling. |
| `ads/SKILL.md` | mixed | core/skills/ads/SKILL.md; adapters/claude/ads/SKILL.md | Portable orchestration rewritten in core; original kept for Claude. |
| `agents/audit-budget.md` | adapter-specific | adapters/claude/agents/audit-budget.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/audit-compliance.md` | adapter-specific | adapters/claude/agents/audit-compliance.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/audit-creative.md` | adapter-specific | adapters/claude/agents/audit-creative.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/audit-google.md` | adapter-specific | adapters/claude/agents/audit-google.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/audit-meta.md` | adapter-specific | adapters/claude/agents/audit-meta.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/audit-tracking.md` | adapter-specific | adapters/claude/agents/audit-tracking.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/copy-writer.md` | adapter-specific | adapters/claude/agents/copy-writer.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/creative-strategist.md` | adapter-specific | adapters/claude/agents/creative-strategist.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/format-adapter.md` | adapter-specific | adapters/claude/agents/format-adapter.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `agents/visual-designer.md` | adapter-specific | adapters/claude/agents/visual-designer.md | Original Claude agent Markdown. Codex equivalents added separately for audit roles. |
| `assets/banner.png` | adapter-specific | adapters/claude/assets/banner.png | Demo/banner assets for Claude-branded docs. |
| `assets/demo.gif` | adapter-specific | adapters/claude/assets/demo.gif | Demo/banner assets for Claude-branded docs. |
| `CHANGELOG.md` | mixed | adapters/claude/CHANGELOG.md; MIGRATION.md | Claude-branded public docs copied to Claude adapter; portable migration notes added. |
| `CITATION.cff` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `CLAUDE.md` | adapter-specific | adapters/claude/CLAUDE.md | Claude project instructions. |
| `CODE_OF_CONDUCT.md` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `CONTRIBUTING.md` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `evals/creative-evals.json` | portable | core/evals/creative-evals.json; adapters/claude/evals/creative-evals.json | Existing eval copied; additional portable smoke/golden evals added. |
| `install.ps1` | adapter-specific | adapters/claude/install.ps1 | Installer targets Claude home paths. |
| `install.sh` | adapter-specific | adapters/claude/install.sh | Installer targets Claude home paths. |
| `LICENSE` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `README.md` | mixed | adapters/claude/README.md; MIGRATION.md | Claude-branded public docs copied to Claude adapter; portable migration notes added. |
| `requirements.txt` | mixed | core/skills/ads/requirements.txt; adapters/claude/requirements.txt | Core copy normalized for portable scripts; original preserved. |
| `research/Ad Audit Checklist & Scoring System.md` | mixed | adapters/claude/research/Ad Audit Checklist & Scoring System.md; distilled criteria remain in core/skills/ads/references/ | Raw research archive not normalized into core in this pass. |
| `research/Ad Optimization Tool Logic Request.md` | mixed | adapters/claude/research/Ad Optimization Tool Logic Request.md; distilled criteria remain in core/skills/ads/references/ | Raw research archive not normalized into core in this pass. |
| `research/Paid Ad Technical Specifications Request.md` | mixed | adapters/claude/research/Paid Ad Technical Specifications Request.md; distilled criteria remain in core/skills/ads/references/ | Raw research archive not normalized into core in this pass. |
| `research/Paid Advertising Research for Claude-Ads.md` | mixed | adapters/claude/research/Paid Advertising Research for Claude-Ads.md; distilled criteria remain in core/skills/ads/references/ | Raw research archive not normalized into core in this pass. |
| `research/The Definitive Paid Advertising Reference for 2026_ Benchmarks, Audits, and Platform Strategy.md` | mixed | adapters/claude/research/The Definitive Paid Advertising Reference for 2026_ Benchmarks, Audits, and Platform Strategy.md; distilled criteria remain in core/skills/ads/references/ | Raw research archive not normalized into core in this pass. |
| `scripts/analyze_landing.py` | mixed | core/skills/ads/scripts/analyze_landing.py; adapters/claude/scripts/analyze_landing.py | Portable script copy sanitized; original preserved for Claude installer behavior. |
| `scripts/capture_screenshot.py` | mixed | core/skills/ads/scripts/capture_screenshot.py; adapters/claude/scripts/capture_screenshot.py | Portable script copy sanitized; original preserved for Claude installer behavior. |
| `scripts/fetch_page.py` | mixed | core/skills/ads/scripts/fetch_page.py; adapters/claude/scripts/fetch_page.py | Portable script copy sanitized; original preserved for Claude installer behavior. |
| `scripts/generate_image.py` | mixed | core/skills/ads/scripts/generate_image.py; adapters/claude/scripts/generate_image.py | Portable script copy sanitized; original preserved for Claude installer behavior. |
| `SECURITY.md` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `skills/ads-apple/SKILL.md` | mixed | core/skills/ads-apple/SKILL.md; adapters/claude/skills/ads-apple/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-audit/SKILL.md` | mixed | core/skills/ads-audit/SKILL.md; adapters/claude/skills/ads-audit/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-budget/SKILL.md` | mixed | core/skills/ads-budget/SKILL.md; adapters/claude/skills/ads-budget/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-competitor/SKILL.md` | mixed | core/skills/ads-competitor/SKILL.md; adapters/claude/skills/ads-competitor/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-create/SKILL.md` | mixed | core/skills/ads-create/SKILL.md; adapters/claude/skills/ads-create/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-creative/SKILL.md` | mixed | core/skills/ads-creative/SKILL.md; adapters/claude/skills/ads-creative/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-dna/SKILL.md` | mixed | core/skills/ads-dna/SKILL.md; adapters/claude/skills/ads-dna/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-generate/SKILL.md` | mixed | core/skills/ads-generate/SKILL.md; adapters/claude/skills/ads-generate/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-google/SKILL.md` | mixed | core/skills/ads-google/SKILL.md; adapters/claude/skills/ads-google/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-landing/SKILL.md` | mixed | core/skills/ads-landing/SKILL.md; adapters/claude/skills/ads-landing/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-linkedin/SKILL.md` | mixed | core/skills/ads-linkedin/SKILL.md; adapters/claude/skills/ads-linkedin/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-meta/SKILL.md` | mixed | core/skills/ads-meta/SKILL.md; adapters/claude/skills/ads-meta/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-microsoft/SKILL.md` | mixed | core/skills/ads-microsoft/SKILL.md; adapters/claude/skills/ads-microsoft/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-photoshoot/SKILL.md` | mixed | core/skills/ads-photoshoot/SKILL.md; adapters/claude/skills/ads-photoshoot/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-plan/assets/agency.md` | portable | core/skills/ads-plan/assets/agency.md | Industry template copied into core. |
| `skills/ads-plan/assets/b2b-enterprise.md` | portable | core/skills/ads-plan/assets/b2b-enterprise.md | Industry template copied into core. |
| `skills/ads-plan/assets/ecommerce.md` | portable | core/skills/ads-plan/assets/ecommerce.md | Industry template copied into core. |
| `skills/ads-plan/assets/ecommerce-creative.md` | portable | core/skills/ads-plan/assets/ecommerce-creative.md | Industry template copied into core. |
| `skills/ads-plan/assets/finance.md` | portable | core/skills/ads-plan/assets/finance.md | Industry template copied into core. |
| `skills/ads-plan/assets/generic.md` | portable | core/skills/ads-plan/assets/generic.md | Industry template copied into core. |
| `skills/ads-plan/assets/healthcare.md` | portable | core/skills/ads-plan/assets/healthcare.md | Industry template copied into core. |
| `skills/ads-plan/assets/info-products.md` | portable | core/skills/ads-plan/assets/info-products.md | Industry template copied into core. |
| `skills/ads-plan/assets/local-service.md` | portable | core/skills/ads-plan/assets/local-service.md | Industry template copied into core. |
| `skills/ads-plan/assets/mobile-app.md` | portable | core/skills/ads-plan/assets/mobile-app.md | Industry template copied into core. |
| `skills/ads-plan/assets/real-estate.md` | portable | core/skills/ads-plan/assets/real-estate.md | Industry template copied into core. |
| `skills/ads-plan/assets/saas.md` | portable | core/skills/ads-plan/assets/saas.md | Industry template copied into core. |
| `skills/ads-plan/SKILL.md` | mixed | core/skills/ads-plan/SKILL.md; adapters/claude/skills/ads-plan/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-tiktok/SKILL.md` | mixed | core/skills/ads-tiktok/SKILL.md; adapters/claude/skills/ads-tiktok/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `skills/ads-youtube/SKILL.md` | mixed | core/skills/ads-youtube/SKILL.md; adapters/claude/skills/ads-youtube/SKILL.md | Core SKILL.md rewritten to standard portable shape; original kept for Claude. |
| `SUPPORT.md` | portable | unchanged in repo root | Repository metadata/docs not part of runtime extraction. |
| `uninstall.ps1` | adapter-specific | adapters/claude/uninstall.ps1 | Installer targets Claude home paths. |
| `uninstall.sh` | adapter-specific | adapters/claude/uninstall.sh | Installer targets Claude home paths. |
