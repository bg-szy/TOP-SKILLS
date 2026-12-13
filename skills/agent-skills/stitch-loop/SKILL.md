---
name: stitch-loop
description: "Run an iterative Stitch website-building loop using `.stitch/next-prompt.md`, SITE.md, DESIGN.md, generated pages, and verification checkpoints."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, workflow, websites, iteration, frontend]"
  version: "2.1"
---
# Stitch Build Loop

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-utilities/skills/stitch-loop`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when a multi-page site should be built iteratively with Stitch and baton files.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Read `.stitch/next-prompt.md`, `.stitch/SITE.md`, and `.stitch/DESIGN.md` before generating or integrating pages.
2. Use `stitch-generate-design` for prompts and check the active host for V2
   `conversation_send_message` or V1 `generate_screen_from_text`.
3. When generation tools are absent, prepare the next prompt and record that
   the web UI/API step is still required.
4. Move generated or exported HTML into the site only after checking the sitemap.
5. Run local browser verification when a page is integrated into a runnable site.
6. Update `SITE.md`, `.stitch/metadata.json`, and
   `.stitch/next-prompt.md` before closing the loop. After V2 generation,
   use `canvas_list` to record each node's `sourceUri`; on timeout, inspect
   conversation history or the canvas before deciding whether to continue.

When writing `.stitch/next-prompt.md`, include one design-system block copied
from `.stitch/DESIGN.md`, then give the page goal and a numbered structure.
Keep the prompt specific to the next page and do not repeat token details.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. On `/mcp/v2`, create or find a project
with `project_create` / `project_list`, generate with
`conversation_send_message`, inspect with `canvas_list`, and read assets with
`file_get`. On `/mcp/v1`, use exposed `create_project`,
`generate_screen_from_text`, and `download_file`.

After a V2 timeout, do not repeat the request; inspect conversation history or
the canvas to determine its status. Do not fetch credential-protected
`downloadUrl` values directly.
If V2 rejects a legacy non-Canvas project, ask the user to upgrade it in Stitch
or select/create a Canvas project.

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

1. Pass/fail: Baton frontmatter has a page slug and concrete task body.
2. Pass/fail: SITE.md reflects sitemap, completed pages, and next backlog item.
3. Pass/fail: Generated or integrated pages were checked locally or unavailable generation is recorded.
4. Pass/fail: The loop leaves a next baton for the following session.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-generate-design](../stitch-generate-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-design-md](../stitch-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-extract-static-html](../stitch-extract-static-html/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [web-testing](../web-testing/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
