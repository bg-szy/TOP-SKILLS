---
name: memory-merger
description: "Merge approved durable lessons from one named domain memory file into its matching instruction file. Use only when the user explicitly invokes this skill and approves the proposed edits."
license: MIT
disable-model-invocation: true
metadata:
  last_updated: "2026-12-14"
  tags: "[memory, instructions, curation]"
  version: "1.0.0"
---

# Memory Merger

Use only after an explicit user invocation. Invocation alone does not approve
changes.

## Workflow

1. Read applicable host and workspace instructions. Resolve the exact named
   domain memory source and matching instruction destination. Ask if either is
   ambiguous; do not search the whole machine.
2. Read only those named files. Identify durable lessons, decisions, and
   caveats; omit transient status, duplicates, and unsupported conclusions.
3. Present each proposed change with its source and destination. Wait for the
   user's explicit approval before editing.
4. Apply only approved material through the active host's permitted update
   path. Preserve the source by default. If host policy requires a separate
   update note or disallows direct edits, follow that policy or stop.
5. Check the exact diff for scope, lost meaning, duplication, privacy, and
   valid syntax.

## Cross-Client Portability

Use the active client's file tools. No MCP server is required; if file access is
limited, present the proposal without writing and state what could not be
inspected. Host memory policies take precedence over this workflow.

## MCP Availability And Fallback

Preferred MCP Server: None required

- Resolve only the named source and destination with the active client's file tools.
- If file access is unavailable, present a proposal only from user-provided content and do not write.

## Anti-Patterns

- Guessing memory or instruction paths, or scanning unrelated directories.
- Editing before approval or treating the request to review as permission to write.
- Deleting source lessons or bypassing a host's memory update policy.
- Copying private or stale facts without checking provenance and scope.

## Verification Protocol

Confirm that only approved content was written to the resolved destination,
that the memory source stayed within the authorized scope, and that the final
diff preserves meaning and valid syntax.

## Related Skills

- [writing-for-agents](../writing-for-agents/SKILL.md): Use it to revise reusable instructions for clarity and progressive disclosure.
- [documentation-verification](../documentation-verification/SKILL.md): Use it to check instruction files for accuracy and consistency.
