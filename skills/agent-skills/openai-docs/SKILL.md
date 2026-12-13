---
name: openai-docs
description: "Use for questions about Codex or ChatGPT Work behavior, current OpenAI product or API documentation, first-time API onboarding, model selection or migration, and prompt upgrades. Identify the product and surface, then verify claims against current official sources."
metadata:
  version: "2.2.0"
  last_updated: "2026-12-13"
  tags: "openai, docs, Codex"
---

# OpenAI Docs

Use for OpenAI product and API documentation questions, first-time OpenAI API integrations, Codex or ChatGPT Work behavior, model selection, model migration, and prompt upgrades. For other tasks, continue the requested work and consult only the relevant documentation.

## Workflow

1. Identify the product and surface: API, Codex CLI, IDE, desktop app, cloud, or ChatGPT Work. If asked what is available in this session, inspect its active tools and settings first.
2. For broad Codex behavior, setup, customization, or troubleshooting, follow [Codex self-knowledge](references/codex-self-knowledge.md). In a writable session, run the manual helper only when the active safety policy permits its cache location; if needed, use an approved scratch path with `--cache-dir`. Read the returned outline and relevant manual sections. Reuse a fresh manual from the same thread. Do not guess that a path is writable or approved.
3. For other OpenAI documentation, prefer the `openaiDeveloperDocs` MCP server when the active tool list exposes its relevant search and fetch tools. Use the OpenAPI spec tool as well for endpoint, schema, parameter, or required-field questions. Otherwise, use current official OpenAI documentation and cite the page that supports each claim.
4. For recent product changes, check the [ChatGPT and Codex changelog](https://learn.chatgpt.com/docs/changelog). For Codex behavior, follow the linked release detail or tests when needed to establish the actual client behavior.
5. Keep claims scoped to the source. If official sources do not establish an answer, state the uncertainty and stop expanding the search.

## Model selection and migration

- For a request about the latest, current, default, or recommended model, or a migration without a named target, first run `sh <skill-dir>/scripts/resolve-latest-model-info` on POSIX or `node <skill-dir>\scripts\resolve-latest-model-info.cjs` on Windows with Node.js 18 or newer. Confirm its JSON contains `model`, `migrationGuideUrl`, and `promptingGuideUrl`; fetch the exact returned guide URLs. If output is incomplete, retry once before using an official-docs fallback.
- For a pure model-selection question, fetch the current [latest-model guide](https://developers.openai.com/api/docs/guides/latest-model.md) directly; do not run the resolver.
- Preserve an explicitly named target model. Use its current migration or model-guidance page instead of silently switching to a newer target.
- For prompt guidance, use the explicitly requested model's official guidance and read only the “Prompting Best Practices” section when that is the relevant part. Treat bundled model references as dated fallback material, not as proof of current model availability or behavior.
- During an implementation migration, inspect the actual request, prompt, SDK, parser, and tests. Preserve the user's target, existing contracts, and supported behavior; validate affected behavior before calling the migration complete.

## Cross-Client Portability

This workflow applies across Codex, ChatGPT Work, Claude Code, Copilot, and other clients. MCP names and shell helpers are client-specific: check the active tool list and execution policy before use. When Docs MCP or shell access is unavailable, use the client's documented browser or web-retrieval tool to consult official OpenAI domains. Cite the source and report any remaining gap. Do not claim a helper or MCP call ran unless it actually completed.

## MCP Availability And Fallback

Preferred MCP Server: `openaiDeveloperDocs` when exposed; otherwise use official documentation and web retrieval.

- Search and fetch the specific documentation page before answering. If the MCP tools are unavailable, open the official OpenAI documentation pages in the active browser or web-retrieval tool.
- For exact API shapes, use an official schema source; if that source is unavailable, report the limit and avoid guessing fields.
- Use bundled references only as a dated fallback, and label them as such.

## Anti-Patterns

- Treating bundled model snapshots, prior knowledge, or a model name in another skill as current availability evidence.
- Replacing an explicit user-selected model with a newer target.
- Claiming a feature, setting, entitlement, or tool is available without checking the relevant surface.
- Calling a helper or MCP server that is not exposed or permitted in the active client.
- Broadening research beyond official sources when the documented source route remains unresolved; state bounded uncertainty instead.

## Verification Protocol

Before reporting an OpenAI documentation answer or migration:

1. Confirm the product, client, and surface the claim describes.
2. Check the active tools/settings when answering about this session's capabilities.
3. Fetch the relevant current official source; use the manual/helper route for broad Codex questions and the model resolver when its trigger applies.
4. Cite sources near the claims they support and preserve explicit model targets.
5. For migrations, verify compatibility and the affected request, output, parser, and test contracts; report checks not run and unresolved gaps.

## Related Skills

- [skill-creator](../skill-creator/SKILL.md): Use when creating or updating a reusable agent skill.
- [skill-installer](../skill-installer/SKILL.md): Use when the user asks to install or list a local skill.
