# Changelog

All notable changes to the `skill-installer` skill are documented here.

## [2026-12-13] - Current Codex Paths And Explicit Sources

### Changed

- Removed the deprecated openai/skills curated directory as the helper's implicit source. Listing now requires an explicit repository and path.
- Set the default Codex user skill root to `~/.agents/skills`; retained legacy `CODEX_HOME/skills` only as an explicit compatibility destination.
- Clarified that Codex's built-in installer and plugin directory are the host-managed choices for official skills and reusable distribution.

### Fixed

- Ported the current Codex installer's repository-bound and symlink checks to the portable helper.
- Reject host-managed `.system` targets and destination paths that cross symlinks or junctions.
- Preflight all selected skills and destination names before copying, avoiding partial installs for missing skills or duplicate destination names.
- Corrected parent-path matching so a safe name beginning with two dots is not mistaken for traversal; detect dangling destination links and report malformed network responses cleanly.

### Source

- Codex skill installer sample and skill-root resolver, inspected at `openai/codex@dcfcefa444c1da386e6ee367998d8abe710750b3`: [installer source](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/skills/src/assets/samples/skill-installer), [user root resolver](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/ext/skills/src/host_roots.rs).
- Codex skill guide: [Build skills](https://learn.chatgpt.com/docs/build-skills). The former [openai/skills repository](https://github.com/openai/skills/blob/main/README.md) now marks itself deprecated.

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
- Added explicit Claude Code destinations and installed-state annotations
  while retaining the default Codex installer behavior.
- Refreshed catalog metadata and last-updated state for the 2026-07-29 maintenance pass.
- Kept the retained-client portability, MCP fallback, Anti-Patterns, Verification Protocol, and Related Skills sections aligned.

### Fixed

- Prevented catalog modernization from reintroducing removed Gemini or Antigravity guidance.
