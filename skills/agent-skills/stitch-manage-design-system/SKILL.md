---
name: stitch-manage-design-system
description: "Create or update a Stitch design system from DESIGN.md using available V2 or V1 MCP tools, with local and web UI fallbacks."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, design-system, mcp, tokens, ui]"
  version: "2.1"
---
# Stitch Manage Design System

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-design/skills/manage-design-system`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when `.stitch/DESIGN.md` should become a Stitch design system or an existing design system should be listed or applied.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Create or identify the target project using `project_list` /
   `project_create` on V2 or the corresponding V1 tools when present.
2. Inspect `.stitch/DESIGN.md` for project name, colors, type, shape, component, layout, and anti-pattern rules.
3. On V2, save `DESIGN.md` with `file_save`; if it is not already on the
   canvas, call `canvas_add` with `sourceType: "DESIGN_SYSTEM"`.
4. On V1, use the upload helper and then
   `create_design_system_from_design_md` with the returned screen instance
   `id` and `sourceScreen`.
5. Confirm the system through V2 `canvas_list` or V1 `list_design_systems`.
6. On V1, call `apply_design_system` only with valid selected screen
   instance `id` and `sourceScreen` values. On V2, use
   `conversation_send_message` with `contextPaths: ["DESIGN.md"]` to apply
   the system to the selected screen.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. On `/mcp/v2`, save the markdown with
`file_save`, then add one `DESIGN_SYSTEM` canvas node with `canvas_add` if
none exists. Use `canvas_list` to find screens and
`conversation_send_message` with `contextPaths: ["DESIGN.md"]` to apply the
system. On `/mcp/v1`, use the upload helper and the
`create_design_system_from_design_md` / `apply_design_system` tools only
when they are exposed.

Do not claim tools that are absent from the active host. Do not fetch
credential-protected `downloadUrl` values directly. If V2 rejects a legacy
non-Canvas project, ask the user to upgrade it in Stitch or select/create a
Canvas project.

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

1. Pass/fail: `upload_design_md` and `create_design_system_from_design_md` were called in sequence, or fallback evidence is recorded.
2. Pass/fail: `list_design_systems` returns the expected design-system asset.
3. Pass/fail: `apply_design_system` calls pass only `id` and `sourceScreen` for selected screen instances.
4. Pass/fail: Local metadata records the project ID and design-system asset ID when available.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-design-md](../stitch-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-extract-design-md](../stitch-extract-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-taste-design](../stitch-taste-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-generate-design](../stitch-generate-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
