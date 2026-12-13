# Changelog

All notable changes to the `skill-creator` skill are documented here.

## [2026-12-13] - Codex Source Refresh

### Changed

- Refreshed the entrypoint and helpers against OpenAI Codex samples: `SKILL.md` commit `5e32f728f1f86a967c6be057351f12505778df8f` (2026-08-13), `init_skill.py` commit `84aa75204ad604bcf498df180d128181c89b2f0b` (2026-09-01), and `generate_openai_yaml.py` plus `quick_validate.py` commit `93f105d29b31e524facc32706993e76cad370b2f` (2026-11-23). Installed source snapshot manifest SHA-256: `e95e14ed77773cf3c24519fc7ef6c1f47c03efb100470c88faff62ee281e1bd6` (observed 2026-12-13).
- Updated Codex user-skill examples to `$HOME/.agents/skills` and added this catalog's required string metadata to generated skills.
- Corrected the local validator to enforce the Agent Skills frontmatter fields, reject unfinished scaffold text outside fenced examples, and accept UTF-8 BOM and CRLF files. Added deterministic edge tests for frontmatter, metadata, limits, invalid UI metadata, and overwrite protection.
- Restored explicit UTF-8 I/O in helpers and made the UI metadata reader tolerate BOM and Windows line endings.

## [2026-12-13] - Catalog Normalization

### Changed

- Normalized catalog metadata and managed cross-client guidance.

## [2026-09-08] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-09-08 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-09-05] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-09-05 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-08-31] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-08-31 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-08-29] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-08-29 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-08-24] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-08-24 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-08-14] - Catalog Freshness And Source Sync

### Added

- Refreshed the catalog metadata and retained-client portability baseline.

### Changed

- Updated the catalog metadata and last-updated state for the 2026-08-14 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Preserved explicit no-MCP fallbacks and the catalog's safety, approval, and source-boundary guidance.

## [2026-07-29] - Version 2.0 Client Support Reset

### Added

- Promoted this skill from a verified `.codex` or `.claude` child path into the parent catalog.
- Added the current GitHub Copilot, Claude Code, and Codex portability baseline.

### Changed

- **BREAKING:** Removed Gemini CLI and Antigravity as supported clients.
- Added target-host selection for Codex, Claude Code, and shared-catalog skill
  roots.
- Refreshed catalog metadata and last-updated state for the 2026-07-29 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Prevented catalog modernization from reintroducing removed Gemini or Antigravity guidance.
- Updated `quick_validate.py` to accept the catalog's version, date, tags, and
  compatibility metadata while retaining upstream name and description checks.
