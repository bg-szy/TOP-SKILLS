---
name: stitch-react-vite-dashboard
description: "Convert approved Stitch exports into accessible React and Vite dashboards with DESIGN.md tokens, TanStack Query data boundaries, responsive layouts, and optional read-only Web3 integrations."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, react, vite, dashboard, typescript]"
  version: "2.1"
---
# Stitch React Vite Dashboard

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-build/skills/react-vite-dashboard`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when a Stitch design should become a data-dense React and Vite dashboard rather than a general component library.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Acquire approved Stitch HTML and screenshots from local exports, the web
   UI, or active MCP tools. V2 uses `canvas_list` + `file_get`; V1 uses
   `get_screen` + `download_file` when exposed.
2. Read DESIGN.md and map real color, typography, spacing, radius, and focus tokens into CSS variables or the selected styling system.
3. Scaffold or confirm React, Vite, TypeScript, React Router, and TanStack Query boundaries before generating dashboard components.
4. Use semantic tables or TanStack Table for tabular data, native buttons and labels, visible focus states, and `aria-busy` for loading regions.
5. Keep presentational components pure and place asynchronous access in typed query hooks.
6. For optional Web3 reads, isolate providers, format token values safely, show network identity, and never embed private keys or private RPC credentials.
7. Run the local build, type checks, responsive checks at narrow and desktop widths, and an accessibility review.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host. V2 uses `canvas_list` and
`file_get` with the node `sourceUri`; V1 uses `get_screen` with the full
resource name and `download_file`. Do not fetch credential-protected
`downloadUrl` values directly. If V2 rejects a legacy project, ask the user
to upgrade it in Stitch or select/create a Canvas project.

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

1. Pass/fail: Dashboard tokens are traceable to DESIGN.md or explicitly labeled as fallbacks.
2. Pass/fail: Tables, forms, loading states, keyboard order, and focus behavior use accessible semantics.
3. Pass/fail: Data access is isolated from presentational components and does not leak secrets into Vite-exposed environment variables.
4. Pass/fail: The dashboard build and representative responsive states were checked locally or the blocker is documented.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-react-components](../stitch-react-components/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-design-md](../stitch-design-md/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [react-development](../react-development/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [vite-development](../vite-development/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
