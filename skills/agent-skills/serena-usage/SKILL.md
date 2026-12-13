---
name: serena-usage
description: "Use Serena MCP for project memory, symbol navigation, or tool-assisted refactoring. Activate when Serena is available or requested; use local search and editor tools when it is not."
license: MIT
metadata:
  last_updated: "2026-12-13"
  tags: "[serena, memory, symbols, refactoring, workflow]"
  version: "2.1"
---
# Serena Usage

Use Serena when its MCP tools are available and the task benefits from persistent project context or symbol-aware code navigation. Serena supplements the repository's instructions, direct source inspection, and tests.

## Activation Conditions

Use this skill when the user requests Serena or when the task needs one of these Serena workflows:

- Read or maintain project memories across sessions.
- Navigate definitions and references by symbol.
- Make a code change using Serena's refactoring tools.
- Check Serena onboarding or project activation.

Do not activate it for unrelated tasks merely because Serena is configured.

## Confirm Serena and Activate the Project

1. Check the active tool list for the Serena MCP server and the operations needed for the task.
2. Call `get_current_config` before project-specific Serena operations. Confirm that the active project matches the current workspace.
3. If no project is active, activate the current workspace using the exposed activation tool. Do not guess or reuse a path from memory.
4. Check onboarding status. Run onboarding only when it is missing or the user asks for it.

Use the tool names and parameter shapes exposed by the current Serena server. If they differ from the examples in this skill, follow the live schema.

## Memory Workflow

1. List and read only memories relevant to the current task.
2. Before creating a memory, check whether a current memory already covers the topic. Update that memory when possible.
3. Store durable decisions, conventions, and unresolved work. Keep transient details in task notes only when needed to resume work.
4. Use neutral, descriptive names such as `project-brief`, `active-context`, `system-patterns`, `tech-context`, `progress`, or `task-search`. These are optional conventions, not required Serena names.
5. Keep memories concise, date updates accurately, and avoid duplicating the same fact across files.
6. Never store credentials, tokens, private personal data, or unrelated project information. Do not copy private workspace content into this shared skill.
7. Inspect the exact memory before editing or removing it. Remove a memory only when the user requests it or approves the exact target.

For templates and lifecycle examples, read [Memory Management](./references/memory-management.md).

## Symbol Navigation

Use Serena's symbol tools when they are available and useful:

1. Start with `get_symbols_overview` to map the relevant file or module.
2. Use `find_symbol` to inspect only the definition or implementation needed.
3. Use `find_referencing_symbols` before changing a public symbol to understand its callers.
4. Use `search_for_pattern` when a symbol is unknown, generated, or not indexed.

Prefer declarations and references first; load full implementations only when they affect the task. See [Symbol Navigation](./references/symbol-navigation.md) for examples.

## Safe Refactoring

1. Inspect the current implementation and its callers.
2. Plan the smallest change that preserves the public contract.
3. Use Serena refactoring operations only when the exposed tool supports the exact operation. Use normal editing tools for surrounding files and call sites.
4. Re-query the changed symbol and its references after editing.
5. Run the relevant tests or checks and inspect the diff before reporting completion.

Do not retry a write blindly after a timeout or partial failure. Re-read the project and symbol state first. For a worked example, read [Refactoring Workflow](./examples/refactoring-workflow.md).

## Backup and No-MCP Fallback

Use [the backup script](./scripts/serena-memory-backup.ps1) only when a memory backup is useful for the requested work. Choose an explicit, workspace-local backup destination and keep generated backups out of source control.

Without Serena, use targeted file reads, `rg`, editor navigation, `git diff`, and the project's normal tests. Keep continuity notes in the project's approved documentation or local memory location.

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

Preferred MCP Server: Serena MCP

- Use the documented fallback when this server is unavailable.
- Use `rg`, `git diff`, targeted file reads, and local Markdown memory files when Serena is unavailable.
- Keep a lightweight Memory Bank in repo docs or notes so project continuity still survives across sessions.
- Do not claim an MCP operation was used when the active host does not expose it.

<!-- MCP:END -->

## Anti-Patterns

- Assuming the active project or MCP tool schema without checking it.
- Reading every memory or copying old project state into a new session without checking freshness.
- Creating duplicate memories instead of updating a relevant current memory.
- Saving credentials, personal data, project-specific examples, or private paths in shared skill files.
- Refactoring before checking callers, or claiming success without a fresh search, relevant checks, and diff review.

## Verification Protocol

Before reporting that Serena was used successfully:

1. Confirm the active Serena server and intended project, or state that the local fallback was used.
2. For memory work, confirm the exact memory was read and that updates do not duplicate or expose unrelated information.
3. For code work, inspect the changed symbol and references after editing.
4. Run relevant tests or checks and review the diff; report failures and unverified behavior.
5. Pressure test the workflow with Serena unavailable and ensure the fallback remains usable.

## Related Skills

- [development-workflow](../development-workflow/SKILL.md): Use it for requirements, implementation phases, and release gates.
- [code-quality](../code-quality/SKILL.md): Use it for focused review, refactoring decisions, and maintainability checks.
- [systematic-debugging](../systematic-debugging/SKILL.md): Use it to trace a defect before making a code change.
- [verification-before-completion](../verification-before-completion/SKILL.md): Use it to structure evidence before a completion claim.
