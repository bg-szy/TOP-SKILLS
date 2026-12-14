---
name: code-review
description: "Review a requested code change for correctness, missing logic, inconsistent data flow, validation gaps, and risky hard-coded values. Use only when the user explicitly asks for a code review."
license: MIT
disable-model-invocation: true
metadata:
  last_updated: "2026-12-14"
  tags: "[review, correctness, code-quality]"
  version: "1.0.0"
---

# Code Review

Use only when the user explicitly asks for a code review or invokes this skill.
Keep review read-only unless the user separately asks for fixes.

## Workflow

1. Read the applicable instructions and inspect the requested diff or code. Check
   repository status and preserve unrelated work.
2. Trace relevant values and state changes. Check missing branches, validation,
   error handling, authorization, and compatibility where the change makes
   them relevant.
3. Treat hard-coded values in context. Flag one only when evidence shows it
   should be configurable or is inconsistent with existing behavior.
4. Report actionable findings first. Include severity, file and line, evidence,
   impact, and a focused recommendation. Separate verified defects from risks
   and state what you could not verify.
5. If asked to fix findings, make the smallest relevant changes and verify the
   affected behavior. Do not silently expand the review into implementation.

## Cross-Client Portability

Use the active client’s file, search, diff, and test tools. No MCP server is
required; if those tools are limited, inspect the available files and tests and
state the verification boundary. Hosts may differ in how users invoke a skill;
follow the user's explicit request as the activation boundary.

## MCP Availability And Fallback

Preferred MCP Server: None required

- Inspect the requested code, diff, and focused tests using the active client's local tools.
- Do not claim MCP operations unless an available MCP tool actually ran.

## Anti-Patterns

- Reporting speculative concerns as confirmed defects.
- Recommending configuration for a value without showing why it needs to vary.
- Claiming tests or tools ran without direct output.
- Editing code during a review-only request.

## Verification Protocol

Before reporting completion, confirm the reviewed scope, tie every finding to
evidence, run only relevant checks when requested or needed, and state any
unverified behavior or unavailable tool.

## Related Skills

- [review-agent](../review-agent/SKILL.md): Use it for a defect-first review of a specified change with stricter finding requirements.
- [code-quality](../code-quality/SKILL.md): Use it for broader maintainability assessment or refactoring guidance.
- [systematic-debugging](../systematic-debugging/SKILL.md): Use it to investigate a reproduced defect before proposing a fix.
