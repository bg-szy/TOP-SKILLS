---
name: stitch-generate-design
description: "Prepare Stitch screen-generation, edit, image-to-design, and variant prompts with verified tool checks and design-system-aware wording."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, design, prompting, screens, ui]"
  version: "2.1"
---
# Stitch Generate Design

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-design/skills/generate-design`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when the user wants to generate, edit, or vary Stitch screens from text, screenshots, or mockups.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Check the active host tool list and identify the Stitch MCP version.
2. If V2 `conversation_send_message` is available, use it for generation,
   edits, or variations. Include the target device and reference
   `DESIGN.md` with `contextPaths` when present; pass target screen IDs in
   `canvasNodeIds` for edits. On V1, use `generate_screen_from_text`,
   `edit_screens`, or `generate_variants` only when exposed.
3. If the needed tool is absent, prepare the enhanced prompt for the Stitch
   web UI and state that generation remains to be done there.
4. Before generation, run `stitch-enhance-prompt` and avoid repeating
   project-level colors and fonts when a design system exists.
5. Use `stitch-manage-design-system` first when the project needs one.
6. Inspect V2 results with `canvas_list` + `file_get`; use V1
   `download_file` when available. Save approved exports under
   `.stitch/designs/` and update `.stitch/metadata.json`.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. On `/mcp/v2`, use
`conversation_send_message` for screen generation or edits, and use
`contextPaths: ["DESIGN.md"]` when the project contains that file. Discover
results with `canvas_list` and read them with `file_get`. On `/mcp/v1`,
use exposed `generate_screen_from_text` or `edit_screens`, then
`download_file`; V1 screen lookup uses the full
`projects/{projectId}/screens/{screenId}` resource name.

Do not claim tools that are absent from the active host. Never fetch
credential-protected `downloadUrl` values with unauthenticated `curl` or
`web_fetch`. On a V2 timeout, do not repeat the request; inspect conversation
history or the canvas to determine its status. If V2 rejects a legacy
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

1. Pass/fail: The final prompt is structured by purpose, platform, and page sections.
2. Pass/fail: Design-system tokens are project-level or explicit edit instructions, not repeated blindly.
3. Pass/fail: Final screen evidence is a real Stitch export, screenshot, browser capture, or clearly labeled pending web-UI action.
4. Pass/fail: Unavailable MCP tools are not claimed as executed.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-enhance-prompt](../stitch-enhance-prompt/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-manage-design-system](../stitch-manage-design-system/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-design-md](../stitch-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-loop](../stitch-loop/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
