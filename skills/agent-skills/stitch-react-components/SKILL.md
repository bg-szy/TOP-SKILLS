---
name: stitch-react-components
description: "Convert Stitch HTML and screenshots into modular Vite/React/TypeScript components, or sync existing components to updated Stitch designs, with local architecture and validation checks."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, react, typescript, components, frontend]"
  version: "2.1"
---
# Stitch React Components

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-build/skills/react-components`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when a Stitch screen or export should become modular React components or an existing React surface must be synchronized with newer Stitch evidence.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Acquire source HTML and screenshots from `.stitch/designs/`, Stitch web
   exports, or active Stitch MCP tools. On V2, use `canvas_list` and
   `file_get`; on V1, use `get_screen` and `download_file` when exposed.
2. Check existing local files before refreshing them; ask before replacing
   user-owned exports.
3. Record available project and screen identifiers plus the sync timestamp in `.stitch/metadata.json` when that evidence exists.
4. Extract current color, typography, spacing, and radius tokens from the exported HTML before editing components.
5. Move static copy, image URLs, and lists into `src/data/mockData.ts`.
6. Create small components with `Readonly` prop interfaces and isolate interactions in hooks.
7. Map Stitch theme values into Tailwind/theme tokens, replace placeholder links with real application routes, and cover dark-mode states instead of scattering raw hex values.
8. Run the bundled validator where dependencies are available, then run the app build or dev check.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Prefer Stitch MCP `download_file` for protected assets. If using
  `scripts/fetch-stitch.sh` with a Stitch DownloadFile URL, provide
  `STITCH_API_KEY` through an approved environment secret and choose an output
  path that does not exist. The helper keeps the key out of curl's arguments,
  refuses authenticated redirects, and never overwrites an existing output.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. V2 uses `canvas_list`,
`project_get`, and `file_get` (1–50 paths per batch); V1 uses
`list_screens`, `get_screen` with the full resource name, and
`download_file`. Read HTML and images only through these authenticated calls;
do not fetch credential-protected `downloadUrl` values directly. A screenshot
is optional when the project does not provide one.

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

1. Pass/fail: Every component has typed props or an explicit reason it has no props.
2. Pass/fail: Static content is separated from component structure.
3. Pass/fail: Generated project code does not carry irrelevant upstream license headers.
4. Pass/fail: The rendered app was checked locally or the blocker is documented.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [react-development](../react-development/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [frontend-design](../frontend-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-extract-static-html](../stitch-extract-static-html/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-shadcn-ui](../stitch-shadcn-ui/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
