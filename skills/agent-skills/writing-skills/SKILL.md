---
name: writing-skills
description: Use when creating, revising, or validating reusable agent skills and their instructions.
metadata:
  last_updated: "2026-12-13"
  tags: "[writing, skills]"
  version: "2.1"
---
# Writing Skills

## Overview

**Writing skills IS Test-Driven Development applied to process documentation.**

Author skills in the approved source repository. Validate them before syncing to configured client skill directories; repository instructions define those destinations.

You write a baseline test, write the skill (documentation), check whether it
closes the observed gap, and refine unclear guidance.

**Core principle:** Match the baseline test to the skill type. For behavior
guidance, observe what agents do without it; for reference guidance, check
whether they can retrieve and apply the information.

See [test-driven-development](../test-driven-development/SKILL.md) for the
fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

## What is a Skill?

A **skill** is a reference guide for proven techniques, patterns, or tools. Skills help agents discover and apply effective approaches.

**Skills are:** Reusable techniques, patterns, tools, reference guides

**Skills are NOT:** Narratives about how you solved a problem once

## TDD Mapping for Skills

| TDD Concept | Skill Creation |
|-------------|----------------|
| **Test case** | Baseline task that exposes a behavior or retrieval gap |
| **Production code** | Skill document (SKILL.md) |
| **Test fails (RED)** | Agent misses the behavior or information without the skill |
| **Test passes (GREEN)** | Agent follows the guidance or retrieves and applies the information |
| **Refactor** | Close loopholes while maintaining compliance |
| **Write test first** | Run baseline scenario BEFORE writing skill |
| **Watch it fail** | Record the observed behavior or retrieval gap |
| **Minimal code** | Write skill addressing those specific violations |
| **Watch it pass** | Verify agent now complies |
| **Refactor cycle** | Address remaining gaps → re-verify |

The entire skill creation process follows RED-GREEN-REFACTOR.

## Match the Form to the Failure

Classify the baseline failure before writing guidance. The wrong form can
reinforce the failure:

| Failure | Guidance form |
|---|---|
| An agent knows a rule but skips it under pressure | Clear prohibition, rationalization counters, and red flags; see [testing and iteration](./references/testing-and-iteration.md). |
| The output has the wrong shape | Positive recipe or contract that states the parts and order. |
| An output omits a required element | Required field or slot in the template. |
| Behavior depends on a condition | Conditional keyed to an observable predicate. |

Prohibitions can backfire on output-shaping problems: under competing
incentives, an agent may negotiate with "don't X." Test the wording against a
no-guidance control before adding more rules. Express real exceptions as
separate conditionals, and structure any exempt content outside the rule's
scope.

## When to Create a Skill

**Create when:**
- Technique wasn't intuitively obvious to you
- You'd reference this again across projects
- Pattern applies broadly (not project-specific)
- Others would benefit

**Don't create for:**
- One-off solutions
- Standard practices well-documented elsewhere
- Project-specific conventions (put in the nearest applicable project instructions)

## Skill Types

### Technique
Concrete method with steps to follow (systematic-debugging, test-driven-development)

### Pattern
Way of thinking about problems (flatten-with-flags, test-invariants)

### Reference
API docs, syntax guides, tool documentation (office docs)

## Directory Structure

**All skills are in the skills repository at `<catalog-root>`:**

```
<catalog-root>
  skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Only if needed
```

**Flat namespace** - all skills in one searchable location

**Separate files for:**
1. **Heavy reference** (100+ lines) - API docs, comprehensive syntax
2. **Reusable tools** - Scripts, utilities, templates

For bundled scripts, name the required interpreter or runtime and its
invocation. Do not rely on packaged file permissions to make a script directly
executable.

**Keep inline:**
- Principles and concepts
- Code patterns (< 50 lines)
- Everything else

## SKILL.md Structure

```markdown
---
name: example-skill
description: Use when [specific trigger or symptom].
metadata:
  version: "1.0.0"
  last_updated: "YYYY-MM-DD"
  tags: "topic, workflow"
---

# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
[Small inline flowchart IF decision non-obvious]

Bullet list with SYMPTOMS and use cases
When NOT to use

## Core Pattern (for techniques/patterns)
Before/after code comparison

## Quick Reference
Table or bullets for scanning common operations

## Implementation
Inline code for simple patterns
Link to a local support file for heavy reference or reusable tools

## Common Mistakes
What goes wrong + fixes

## Real-World Impact (optional)
Concrete results
```

Follow the [Agent Skills specification](https://agentskills.io/specification)
and the catalog's local metadata rules. Names use lowercase letters, digits,
and single hyphens, match the skill folder, and stay within the 64-character
limit. Descriptions state only when to use the skill and stay within 1,024
characters.

## Skill Design and Token Efficiency

See [skill design and token-efficiency guidance](./references/design-and-token-efficiency.md)
for the detailed checks and examples.

## Flowcharts, Examples, and File Organization

See the [design reference](./references/design-and-token-efficiency.md) for
complete examples and organization patterns.
## The Iron Law (Same as TDD)

```
NO SKILL CHANGE WITHOUT A FAILING BASELINE TEST FIRST
```

For a new skill, record a baseline failure before writing guidance. For an
existing skill, test its current behavior before editing. Keep the original
recoverable and make changes in task-owned working files. Do not publish an
untested change or delete user-owned material to satisfy this rule; restore a
baseline only through an authorized, verified recovery path. Re-run the same
scenario after the change and record whether behavior improved.

Apply the same discipline to simple additions and documentation updates. Do not
adapt the guidance while the baseline scenario is running.

See [test-driven-development](../test-driven-development/SKILL.md) for the
underlying RED-GREEN-REFACTOR cycle; apply it to documentation with the
task-owned-file safeguards above.

## Testing and Iteration

See [skill testing and iteration](./references/testing-and-iteration.md) for
test patterns and the full improvement loop.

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

Preferred MCP Server: None required

- Use the documented CLI, local files, or manual workflow when MCP is unavailable.
- Report the evidence checked; do not claim an MCP operation that did not run.

<!-- MCP:END -->

## Anti-Patterns

### ❌ Narrative Example
"In session 2025-10-03, we found empty projectDir caused..."
**Why bad:** Too specific, not reusable

### ❌ Multi-Language Dilution
example-js.js, example-py.py, example-go.go
**Why bad:** Mediocre quality, maintenance burden

### ❌ Code in Flowcharts
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**Why bad:** Can't copy-paste, hard to read

### ❌ Generic Labels
helper1, helper2, step3, pattern4
**Why bad:** Labels should have semantic meaning

## Verification Protocol

Before claiming the `writing-skills` workflow succeeded:

1. Pass/fail: The request matches this skill's documented activation boundary.
2. Pass/fail: Required inputs, dependencies, and safety checks were resolved or reported as blockers.
3. Pass/fail: The narrowest relevant workflow was completed without inventing unavailable tools or results.
4. Pass/fail: Output was checked with the most relevant local test, inspection, render, or source evidence.
5. Pressure test: Repeat the decision with the preferred integration unavailable and confirm the fallback remains safe and actionable.
6. Success metric: The result, evidence, and any unverified limitation are explicit enough for another agent to reproduce.

## Skill Creation Checklist

Use the [skill testing and iteration checklist](./references/testing-and-iteration.md) before publishing a new skill.
## Discovery Workflow

How an agent discovers a skill depends on the active client and its configured
skill directories. Keep the name and description clear so supported clients and
catalog search tools can match the skill to the task:

1. The task presents a concrete trigger or symptom.
2. The client or agent searches available skill descriptions and names.
3. The matching `SKILL.md` confirms scope and points to needed references.
4. The agent loads only supporting material needed for the task.

Check the active client's discovery mechanism when placement or visibility is
unclear; do not assume a particular search tool exists.

## The Bottom Line

**Creating skills applies a test-first cycle to process documentation.**
Capture a real baseline failure, add the smallest guidance that addresses it,
and repeat the same scenario to check the result.

## Related Skills

- [verification-before-completion](../verification-before-completion/SKILL.md): Use it when the task also needs its adjacent verification or quality workflow.
- [documentation-verification](../documentation-verification/SKILL.md): Use it when the task also needs its adjacent verification or quality workflow.
