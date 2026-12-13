---
name: stitch-remotion
description: "Create Remotion walkthrough videos from Stitch screen exports with ordered assets, transitions, captions, and render checks."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, remotion, video, screens, react]"
  version: "2.1"
---
# Stitch Remotion Walkthrough

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-build/skills/remotion`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when Stitch screens or a design flow should become a Remotion video walkthrough.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Gather screenshots and optional HTML/text from `.stitch/designs/`, Stitch
   web exports, or active MCP tools. V2 uses `project_list`,
   `canvas_list`, and `file_get`; V1 uses `list_screens`,
   `get_screen`, and `download_file` when exposed.
2. Create deterministic `screens.json` with title, order, image path, dimensions, and narration notes.
3. Use bundled templates as starting points, not final untailored output.
4. Set composition dimensions from the actual screen set.
5. Preview the Remotion composition before rendering.
6. Render the final MP4 only after timing, crop, and text overlays are acceptable.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. V2 uses `project_list`,
`canvas_list`, and `file_get`; V1 uses `list_projects`, `list_screens`,
`get_screen` with the full resource name, and `download_file`. Retrieve
screenshots through `file_get` or `download_file`; do not fetch
credential-protected `downloadUrl` values directly. If V2 rejects a legacy
project, ask the user to upgrade it in Stitch or select/create a Canvas project.

<!-- MCP:START -->

<!-- PORTABILITY:START -->
## Cross-Client Portability

Place the folder in a skill directory the client scans: `.github/skills` or
`.copilot/skills` (Copilot), `.claude/skills` (Claude Code), or `.agents/skills`
(Codex and other compatible clients). Codex user skills are commonly stored in
`.agents/skills` under the user home; `.codex/skills` remains a compatibility location.
If the active client does not discover skills, follow the workflow manually.

<!-- PORTABILITY:END -->

## MCP Availability And Fallback

Preferred MCP Server: Stitch MCP

- Use the documented fallback when this server is unavailable.
- Use local `.stitch/` artifacts, exported HTML or screenshots, bundled scripts, and the Stitch web UI when the host does not expose the needed Stitch MCP operation.
- Do not claim screen lookup, generation, editing, or variant MCP calls unless those tools are present in the active host tool list.
- Do not claim an MCP operation was used when the active host does not expose it.

<!-- MCP:END -->

## Anti-Patterns

- Claiming a Stitch screen-generation, screen-editing, or screen-retrieval MCP call succeeded when the active host does not expose that tool.
- Uploading files, screenshots, HTML, markdown, or design assets to Stitch without user-approved destination and artifact details.
- Reading, printing, storing, or committing Stitch API keys, MCP config secrets, cookies, or credential-bearing files.
- Treating generated design or code as final without local render, syntax, or artifact verification.
- Collapsing this workflow into a broader frontend/design skill when Stitch-specific files, project IDs, or design-system assets matter.

## Verification Protocol

Before claiming this skill was applied successfully:

1. Pass/fail: Every manifest entry points to an existing screenshot or approved placeholder.
2. Pass/fail: Preview was reviewed for crop, timing, text, and transitions.
3. Pass/fail: The final render command and output path are recorded.
4. Pass/fail: Unavailable Stitch or Remotion MCP tools are not claimed as used.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-generate-design](../stitch-generate-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-react-components](../stitch-react-components/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [frontend-design](../frontend-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
