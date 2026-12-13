---
name: stitch-taste-design
description: "Create opinionated premium DESIGN.md guidance for Stitch, emphasizing calibrated typography, restrained color, layout discipline, motion, and anti-generic UI rules."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, design-system, taste, ui, prompting]"
  version: "2.1"
---
# Stitch Taste Design

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-utilities/skills/taste-design`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when a Stitch DESIGN.md needs a stronger design-quality point of view rather than token extraction.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Clarify product type, audience, density, motion, brand constraints, and
   forbidden aesthetics. Use the Stitch web UI at
   [stitch.withgoogle.com](https://stitch.withgoogle.com) when the user wants
   to review or apply the guidance there.
2. Define atmosphere, palette, typography, component behavior, layout, responsive rules, motion, and anti-patterns.
3. Use exact values only when chosen or derived intentionally.
4. Avoid invented metrics, fake dashboards, decorative cliches, and data claims the user did not provide.
5. Write DESIGN.md language that Stitch can use directly.
6. Optionally hand off to `stitch-manage-design-system` to upload after approval.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host before referring to Stitch operations.
V2 uses `project_list`, `canvas_list`, and `file_get`; V1 uses
`list_projects`, `list_screens`, `get_screen`, and `download_file`.
Do not claim a tool call unless it is present and succeeded.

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

1. Pass/fail: The direction matches product domain and audience.
2. Pass/fail: Color, type, layout, and motion rules are concrete enough for Stitch generation.
3. Pass/fail: The anti-pattern list is specific and enforceable.
4. Pass/fail: No fake data, unsupported claims, or inaccessible requirements were introduced.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [frontend-design](../frontend-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-design-md](../stitch-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-enhance-prompt](../stitch-enhance-prompt/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
