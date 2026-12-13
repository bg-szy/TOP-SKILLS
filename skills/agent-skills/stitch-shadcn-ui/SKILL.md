---
name: stitch-shadcn-ui
description: "Integrate Stitch-derived UI direction into shadcn/ui React projects with registry-aware setup, ownership rules, theming, and validation."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, shadcn, react, components, tailwind]"
  version: "2.1"
---
# Stitch shadcn/ui Integration

Source provenance: `https://github.com/google-labs-code/stitch-skills` at revision `953d8f86cb1d19517afc93350e376b56778ee73`, path `plugins/stitch-build/skills/shadcn-ui`. This catalog copy keeps cross-client guidance and calls tools only when the active host exposes them.

## When to Use This Skill

- Use when a Stitch design should be implemented with shadcn/ui components.
- The task involves Google Stitch project IDs, `.stitch/` artifacts, DESIGN.md files, Stitch exports, or Stitch-specific validation.
- The broader `stitch-design` router points here as the narrowest workflow.

## Workflow

1. Inspect for `components.json`, Tailwind config, path aliases, and existing `components/ui` patterns.
2. Use `npx shadcn@latest init` or `npx shadcn@latest add <component>` unless a verified shadcn MCP tool exists.
3. Map Stitch components to shadcn primitives such as Button, Card, Dialog, Sheet, Tabs, Table, Command, Form, and Select.
4. Keep `components/ui` close to generated source; build project-specific wrappers elsewhere.
5. Update CSS variables and Tailwind tokens to match DESIGN.md.

## Current CLI and Tailwind Setup

For a new project, use `npx shadcn@latest create` (`create` aliases
`init`). Check the installed CLI help and the existing project before
passing template, primitive-library, preset, or overwrite options.

New templates use Tailwind CSS v4 with CSS-first theming: add
`@import "tailwindcss";`, define full CSS color values such as `oklch(...)` or
`hsl(...)`, and map variables with `@theme inline`. Do not use bare HSL
triplets as color values under v4. Existing Tailwind v3 projects keep their
`tailwind.config.*` mappings and may use the HSL-triplet pattern expected by
`hsl(var(--token))`; preserve the project's current major version.
6. Verify light/dark themes, keyboard behavior, ARIA attributes, and responsive layouts.

## Local Assets

- `examples/`, `resources/`, `references/`, or `reference/` are upstream support material when present. Treat `SKILL.md` as the source of truth if a support file mentions an unavailable MCP tool.
- `scripts/` are optional helpers. On Windows, prefer PowerShell or Node equivalents unless Git Bash or WSL is actually available.
- Keep generated `.stitch/` files out of commits unless the user explicitly wants them as durable examples.

## Stitch MCP Version Handling

Check `list_tools` in the active host before retrieving Stitch assets. V2
uses `canvas_list` and `file_get`; V1 uses `get_screen` and
`download_file`. Do not fetch credential-protected `downloadUrl` values
directly or claim tools that are absent.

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

1. Pass/fail: Installed components are present and imports resolve.
2. Pass/fail: The app builds or the dependency/tooling blocker is captured.
3. Pass/fail: Interactive components preserve focus, keyboard, and ARIA behavior.
4. Pass/fail: Design mapping is token-based rather than arbitrary classes.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [react-development](../react-development/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [frontend-design](../frontend-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-react-components](../stitch-react-components/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
