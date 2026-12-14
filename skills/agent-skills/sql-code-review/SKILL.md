---
name: sql-code-review
description: "Review requested SQL or database changes for dialect-aware correctness, security, data integrity, and performance risks. Use for an explicit SQL review, not routine query implementation."
license: MIT
disable-model-invocation: true
metadata:
  last_updated: "2026-12-14"
  tags: "[sql, review, security, databases]"
  version: "1.0.0"
---

# SQL Code Review

Use this skill for an explicit SQL review. Review the named query, migration,
schema change, procedure, or relevant call site. Keep review separate from
implementation unless the user asks for fixes.

## Review workflow

1. Identify the target engine and version, driver or framework, relevant schema,
   and intended behavior. If key context is missing, ask or label assumptions.
2. Trace values from inputs to SQL. Check parameter binding, dynamic identifiers,
   permissions, sensitive data exposure, and transaction boundaries. Placeholder
   syntax is driver-specific; verify it at the actual call site.
3. Check correctness against the target dialect and data model: null handling,
   duplicate rows, join cardinality, ordering, precision, time zones, collation,
   constraints, and failure behavior as relevant.
4. Review concurrency and data integrity where writes or transactions are
   involved. Consider isolation, locking, retries, idempotency, and migration
   rollback only when the code path depends on them.
5. Make performance claims only with evidence such as an execution plan,
   representative cardinalities, indexes, and query shape. If that evidence is
   unavailable, state what to inspect instead of promising an optimization.
6. Report findings first. Include severity, file or object and line, evidence,
   impact, a dialect-correct recommendation, and any material uncertainty.
   Use numeric scores only when the user or project provides a rubric.
7. Do not execute writes against a database during review. Use an authorized
   local fixture or read-only inspection when runtime evidence is needed.

## Cross-Client Portability

Use the active client's repository and database tools only when available and
authorized. No MCP server is required; without database tools, inspect the SQL,
schema, and call sites locally, then mark runtime and plan behavior unverified.

## MCP Availability And Fallback

Preferred MCP Server: None required

- Inspect SQL, schema, and call sites with local repository tools when a database MCP is unavailable.
- Do not claim a query plan or database behavior was observed unless it was inspected in an authorized environment.

## Anti-Patterns

- Treating `SELECT *`, `DISTINCT`, a subquery, or a join type as a defect
  without evidence about the intended result and schema.
- Claiming a function prevents index use or that a rewrite is faster without a
  dialect-specific plan and representative data.
- Assuming join order, index choice, or placeholder syntax is portable.
- Running destructive or production queries to validate a review.
- Rewriting SQL or schema when the user asked for findings only.

## Verification Protocol

Confirm the target dialect assumptions, trace each finding to the query and its
call site, validate proposed syntax against available schema and engine
evidence, and distinguish static findings from runtime or performance claims.

## Related Skills

- [sql-development](../sql-development/SKILL.md): Use it for SQL implementation and broader database workflows.
- [security-review](../security-review/SKILL.md): Use it for a dedicated security audit across application code and data flows.
