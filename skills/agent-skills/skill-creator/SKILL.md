---
name: skill-creator
description: Create or update an agent skill with a clear activation boundary, useful instructions, and only the supporting files its workflow needs.
metadata:
  version: "2.2.0"
  last_updated: "2026-12-13"
  tags: "skills, authoring, workflow"
---

# Skill Creator

Create or revise a reusable skill when its guidance improves an agent's decisions beyond what it already knows. Follow the target client's current skill format and local repository instructions.

## Design the skill

- Preserve the user's task, choices, scope, and permissions. A skill does not authorize extra work or external actions.
- Write the non-obvious, reusable guidance that changes decisions or results. Remove generic advice, repetition, speculative edge cases, and stale details.
- Make the description state what the skill does and when to use it. Put real trigger terms early; name exclusions only when they prevent likely misrouting.
- Match specificity to risk. Use decision criteria when options depend on context; reserve fixed steps and scripts for fragile or consequential workflows.
- Keep the main file focused on purpose, essential constraints, and routing. Put detailed references, examples, schemas, or scripts behind relevant links, and load them only when needed.
- Keep concepts, rules, and caveats together. Maintain one source of truth for each instruction; do not duplicate material available from code, configuration, or authoritative docs unless the lookup is costly or error-prone.

## Format and resources

Every skill folder needs `SKILL.md`; add only files the workflow uses. The [Agent Skills specification](https://agentskills.io/specification) requires YAML frontmatter with `name` and `description`:

- `name`: 1–64 lowercase letters, digits, or single hyphen-separated segments; no leading, trailing, or consecutive hyphens; it must match the skill folder.
- `description`: non-empty, up to 1024 characters, and explains what the skill does and when it applies.
- Optional fields include `license`, `compatibility` (up to 500 characters), and `metadata` (string keys and values). `allowed-tools` is experimental and client support varies.
- For this catalog, add `metadata.version`, `metadata.last_updated`, and `metadata.tags` as strings, as required by repository instructions.

Use the optional directories only when they have a concrete purpose:

- `scripts/` for repeated transformations or deterministic operations. Document runtime/dependencies and run changed scripts against safe fixtures.
- `references/` for detailed material needed only on certain paths. Link it from the main file at the point where it applies; keep the link one level deep.
- `assets/` for files that are copied or used in generated output, not for instructions.

Most skills do not need examples, a router, a README, or other auxiliary files. Keep `SKILL.md` under 500 lines where practical.

## Create or update

1. Confirm the intended skill, target client, location, and applicable local instructions. Inspect an existing skill and its resources before changing or removing anything.
2. For a new skill, identify a concrete trigger and a reusable outcome. For an update, use a real task or documented failure to find the gap; make the smallest correction that closes it.
3. Initialize only a new folder. From this skill directory, use `scripts/init_skill.py <skill-name> --path <target-root>`. Do not initialize an existing skill. Create only the resource directories needed.
4. For Codex, user skills belong in `$HOME/.agents/skills`; repository skills belong in `.agents/skills`. Honor an explicitly selected target path. For other clients, follow their current official skill-location guidance. The initializer requires an explicit `--path`.
5. If the skill uses ChatGPT UI metadata, read [the `openai.yaml` reference](references/openai_yaml.md). Preserve existing policy and dependency fields. `scripts/generate_openai_yaml.py` replaces the whole file, so do not use it to make a partial update.
6. Validate frontmatter and links. Run `scripts/quick_validate.py <skill-folder>` for a quick format check, plus the target repository's validator when applicable. When changing bundled helpers, run `scripts/test_skill_tools.py <new-empty-fixture-directory>` and remove its fixtures through the active host's approved cleanup method.
7. Test behavior when an observed gap or meaningful risk warrants it. Use a realistic task with clear pass criteria, inspect the actual output, and report any client or live-service behavior that was not verified.

Ask for clarification only if the target or missing input materially affects the skill's behavior and cannot be inferred. Preserve existing invocation policy and unrelated UI metadata unless the user asks to change them.

## Cross-Client Portability

Skills use a shared folder-and-`SKILL.md` format, but discovery locations, optional UI metadata, and invocation differ by client. Check the active client's current documentation when placement or behavior matters. If skill discovery, MCP, or a helper script is unavailable, author the files manually using the target client's documented format; do not claim unavailable integration ran. No MCP server is required for skill authoring.

## MCP Availability And Fallback

Preferred MCP Server: None required.

- If a documentation lookup tool is unavailable, use the active client's browser or web retrieval to check the target client's official skill documentation.
- If validation helpers are unavailable, inspect the YAML and required files manually, then run the target catalog's validator when possible.

## Anti-Patterns

- Writing a narrative about a one-time fix instead of reusable decision guidance.
- Reinitializing an existing skill or removing support files before checking their callers and purpose.
- Copying a large manual or duplicating behavior already enforced by repository code or policy.
- Treating `allowed-tools`, client-specific UI metadata, or one client's path as universal.
- Adding a rule because it sounds helpful without evidence that it changes behavior.
- Publishing or performing external actions without the required authorization and validation.

## Verification Protocol

Before claiming a skill change is complete:

1. Confirm its name matches the folder and its description clearly routes relevant tasks.
2. Validate YAML, supported fields, metadata types, local references, and target-repository requirements.
3. Run changed scripts on a safe representative input and verify their output; include an invalid or boundary input where practical.
4. For behavioral changes, compare the same realistic task before and after when feasible. Distinguish static checks from client execution or live-service evidence.
5. Report what changed, checks run, failures or skipped checks, and remaining compatibility limits.

## Related Skills

- [writing-skills](../writing-skills/SKILL.md): Use when the work needs a measured, test-driven skill-writing workflow.
- [skill-installer](../skill-installer/SKILL.md): Use when the user asks to list or install a skill.
- [openai-docs](../openai-docs/SKILL.md): Use when verifying OpenAI product or API documentation.
