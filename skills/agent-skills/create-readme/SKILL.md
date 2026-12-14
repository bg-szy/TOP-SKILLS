---
name: create-readme
description: "Create or revise a concise project README from verified repository files, commands, and behavior. Use when the user explicitly asks for README documentation."
license: MIT
disable-model-invocation: true
metadata:
  last_updated: "2026-12-14"
  tags: "[documentation, README, verification]"
  version: "1.0.0"
---

# Create or Update a README

Use only when the user asks to create or update a README. Preserve existing
project decisions and unrelated work.

## Workflow

1. Resolve the repository root, read applicable instructions, and check Git
   status and the existing README.
2. Inspect only relevant evidence: manifests, entry points, setup scripts,
   configuration, tests, and linked documentation as needed.
3. Write for the intended reader. Cover the project's purpose, supported setup
   and usage, and only useful, verified commands. Link to maintained technical
   references instead of duplicating them.
4. Match the destination's Markdown conventions. Add platform-specific syntax
   only when that platform is confirmed.
5. Verify commands, links, paths, examples, and claims against the repository.
   Use current official sources for external behavior that affects the text.

## Cross-Client Portability

Use the active client's repository and file tools; no MCP server is required.
If a documentation checker is unavailable, manually verify local links,
commands, and referenced files, and report that limit.

## MCP Availability And Fallback

Preferred MCP Server: None required

- Verify commands, paths, and local links against repository files and configuration.
- Do not claim documentation-checker or MCP results unless those tools actually ran.

## Anti-Patterns

- Guessing setup steps, features, versions, or supported platforms.
- Copying another project's README or assets as if they described this project.
- Repeating material already maintained in a linked technical document.
- Replacing audience-specific or project-required content with a generic template.

## Verification Protocol

Check each command and link against its source, inspect the README diff, and
report any external or runtime claim that could not be verified locally.

## Related Skills

- [documentation-authoring](../documentation-authoring/SKILL.md): Use it for broader technical documentation or plans.
- [documentation-verification](../documentation-verification/SKILL.md): Use it for a focused documentation accuracy check.
