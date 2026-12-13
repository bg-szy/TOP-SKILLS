# Raw Scan to AAA, Preserve Original Texture

A Blender skill for converting messy photogrammetry/COLMAP/Scaniverse/LiDAR reconstruction into a high-quality cleaned game asset **without replacing the original scan texture images**.

## Intended Use

Treat this as a portable reference ZIP: extract/read `SKILL.md` and its referenced files for raw scan cleanup. It is self-contained and does not include ChatGPT install-card metadata. It may also cooperate with broader Blender skill libraries when available.

## Key Policy

The scan's original base-color texture and UV mapping are protected by default. The AI must clean and sculpt the geometry underneath, diagnose defects repeatedly with close-up cameras, and reject fixes that merely hide scan problems with replacement materials.

## Package Contents

- `SKILL.md` — concise activation and mandatory workflow.
- `references/texture-preservation-contract.md` — non-negotiable texture/UV rules.
- `references/workflow.md` — detailed cleanup/sculpt/smoothing workflow.
- `references/sculpting-recipes.md` — preservation-safe sculpt/fairing recipes.
- `references/visual-qa.md` — multi-angle camera QA and defect grading.
- `references/failure-patterns.md` — anti-patterns learned from real iteration.
- `references/game-delivery.md` — LOD/collision/pivot rules after LOD0 lock.
- `references/mcp-execution.md` — safe Blender MCP execution/recovery.
- `scripts/scan_audit.py` — read-only Blender audit helper.
- `scripts/texture_binding_check.py` — captures a pre-edit preservation baseline and verifies Base Color image identity/file fingerprints, UV layers **and UV coordinates**, active/render UVs, protected material-slot bindings, source-image state, and per-face material assignments.
- `scripts/surface_displacement_report.py` — validates topology/order first, then measures overall and boundary-specific smoothing displacement against the source.
- `tests/acceptance-scenarios.md` — behavior pressure tests.

## Important Limitation

"AAA" is a quality target, not a guarantee that missing scan information can be recovered. When the source image itself contains irreparable smear/occlusion and replacement textures are forbidden, the skill requires the AI to document that limitation rather than invent a new texture.

## Portable ZIP behavior

This archive intentionally omits `agents/openai.yaml` and icon metadata so it remains a normal downloadable ZIP instead of presenting itself as an installable ChatGPT skill card.
