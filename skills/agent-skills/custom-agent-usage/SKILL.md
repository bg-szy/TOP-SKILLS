---
name: custom-agent-usage
description: "Find and use custom agent definitions in VS Code Copilot or Claude Code. Use when checking agent locations, file formats, frontmatter, or client-specific delegation."
metadata:
  last_updated: "2026-12-13"
  tags: "[custom, agents, delegation, discovery, workflow]"
  version: "3.0"
---
# Custom Agent Usage

Use this workflow when you need to find a reusable custom agent, check whether
its definition fits the active client, or delegate a bounded task to it.

## Native locations

Start from the workspace root and the user home directory. Current VS Code
locations are `.github/agents` and `~/.copilot/agents`; Copilot accepts `.agent.md`
and `.md` files. VS Code can also read Claude-format `.md` agents in
`.claude/agents` and `~/.claude/agents`. Claude Code uses those two Claude
locations and scans them recursively. A custom VS Code editor search path is
optional and editor-specific; Copilot CLI and the Copilot app do not inherit it.

The active harness determines how a file is interpreted. A shared directory or
similar filename does not make the frontmatter or tools portable. Codex has its
own agent configuration and delegation flow; confirm it from the active Codex
session before reusing another client's definition.

For a quick inventory, run `node ./path/to/agent-finder.js` from the workspace
root. Add directory paths to inspect extra roots. The helper lists likely agent
files and reads a small set of simple frontmatter scalars; inspect the file and
client documentation before relying on fields it does not parse.

## Client-specific definition checks

For VS Code Copilot agents, `description` is required and `name` defaults to the
filename. `user-invocable` controls the picker, while
`disable-model-invocation` controls subagent invocation and defaults to `false`.
Tool names and other supported fields depend on the selected harness. Do not
copy a Local-only field or tool name into a Copilot agent without checking the
current schema.

For Claude Code subagents, `name` and `description` are required; `tools` is
optional and uses Claude's tool names. Claude uses the description to decide
when to delegate, and you can request a named agent directly. Claude does not
use Copilot's `disable-model-invocation` as its subagent gate. See the
[frontmatter reference](https://code.claude.com/docs/en/sub-agents#frontmatter-reference).

## Delegate and verify

In Copilot, ask for the named subagent and a specific outcome. Copilot uses its
native delegation tool; do not treat VS Code Local's `agent/runSubagent` as a
portable API. In Claude Code, ask Claude to use the named subagent or let it
select one from the description. Other clients have their own mechanisms.

Check the active client's tool activity or transcript to confirm that it really
delegated, that the intended agent ran, and that the result is supported by the
files, tests, or sources cited. Instructions inside an agent file do not enforce
tool restrictions; inspect the client's effective tool set.

## Cross-Client Portability

Treat an agent file as client-specific unless both the frontmatter and tools are
documented for each target. Keep separate definitions when formats differ. If
an active client cannot discover or invoke a custom agent, use its documented
manual delegation workflow instead.

## MCP Availability And Fallback

Preferred MCP Server: None required.

- Use the active client's customization UI, local file search, or documented
  CLI when MCP is unavailable. Check the live tool list before claiming a
  delegation tool exists.

## Anti-Patterns

- Do not assume an agent file or tool name works across harnesses.
- Do not infer Claude invocation eligibility from Copilot-only fields.
- Do not report delegation from a prompt alone; confirm the actual activity.
- Do not include secrets or unrelated personal data in a delegated prompt.

## Verification Protocol

1. Confirm the active client and inspect its native agent roots.
2. Check required fields and tool names against that client's current docs.
3. Request a small, bounded task and verify the delegated activity and result.
4. Confirm conclusions against evidence before integrating them.

## Examples & Scripts

- [Discovery and delegation examples](./examples/agent-discovery-workflow.md)
- [Agent finder](./scripts/agent-finder.js)
- [Frontmatter and location reference](./references/discovery-workflow.md)

## Related Skills

- [agent-task-mapping](../agent-task-mapping/SKILL.md): Route a task to a suitable agent.
- [subagent-delegation](../subagent-delegation/SKILL.md): Scope and review delegated work.
- [subagent-driven-development](../subagent-driven-development/SKILL.md): Use agents in a plan-driven implementation workflow.
- [agentic-eval](../agentic-eval/SKILL.md): Evaluate agent behavior with a rubric.
