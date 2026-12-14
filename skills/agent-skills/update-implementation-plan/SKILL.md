---
name: update-implementation-plan
description: "Create or revise a sequenced implementation plan with verified requirements, decisions, dependencies, and completion checks. Use when the user asks to create or update a plan."
license: MIT
disable-model-invocation: true
metadata:
  last_updated: "2026-12-14"
  tags: "[planning, requirements, verification]"
  version: "1.0.0"
---

# Update an Implementation Plan

A plan guides work; it does not authorize implementation, publication, or other
consequential actions. Use this skill when the user asks to create or revise a
plan.

## Workflow

1. Read the named plan and applicable instructions. Inspect only related
   requirements, code, tests, configuration, and documentation.
2. Reconcile the request with the current plan. Preserve approved decisions and
   completed work. Separate verified facts, assumptions, and open decisions.
3. Ask about ambiguity only when it materially changes scope, behavior, risk,
   or cost; otherwise state a reversible assumption.
4. Order work into phases and state dependencies. Mark work parallel only when
   tasks are independent and the active workflow permits delegation.
5. Use verified paths and symbols. If a location is unknown, make discovery a
   task instead of inventing a path.
6. Give each task an observable completion check. Include testing, migration,
   documentation, rollback, or review tasks when relevant.
7. Update only the requested plan. Do not implement it unless separately asked.

For a new plan, follow the repository's established directory and naming
conventions. If none exist, use
`plan/<purpose>-<component>-<version>.md`, where purpose is specific, such as
`feature`, `upgrade`, `refactor`, `data`, `infrastructure`, or
`process`. Avoid placeholders.

## Suggested plan format

Use the project's existing format when available. Otherwise, valid YAML
frontmatter can record goal, version, creation and update dates, owner, status,
and tags. Use status values consistently; a small default set is
`planned`, `in_progress`, `completed`, `deprecated`, and `on_hold`.

Suggested sections, as needed:

- Goal and status
- Requirements and constraints
- Decisions
- Phases and tasks
- Dependencies
- Files and interfaces
- Validation
- Risks and assumptions
- References

For each task, record a stable identifier, dependencies, status, and completion
check. Include alternatives and risks only when they affect a real decision.

## Cross-Client Portability

Use the active client's file and repository tools; no MCP server is required.
Without repository access, draft a plan from the supplied material and mark
unverified paths, dependencies, and commands as open checks.

## MCP Availability And Fallback

Preferred MCP Server: None required

- Inspect named plan and repository files with the active client's local tools.
- Without repository access, use supplied requirements only and label paths and dependencies as open checks.

## Anti-Patterns

- Treating a plan as authorization to implement or publish.
- Erasing approved decisions or completed work when revising a plan.
- Inventing file paths, symbols, commands, task dependencies, or dates.
- Marking dependent work parallel or declaring completion without evidence.
- Leaving template placeholders in a finished plan.

## Verification Protocol

Check that the plan matches the request, preserves completed work, orders
dependencies correctly, and gives every task a concrete completion criterion.
Verify paths, symbols, commands, links, YAML, and status consistency when
repository evidence is available; label unresolved items as assumptions or
open checks.

## Related Skills

- [writing-plans](../writing-plans/SKILL.md): Use it for a detailed new implementation plan.
- [documentation-authoring](../documentation-authoring/SKILL.md): Use it when a plan needs a broader technical document.
- [verification-before-completion](../verification-before-completion/SKILL.md): Use it for end-of-task evidence checks.
