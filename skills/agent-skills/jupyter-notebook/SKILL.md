---
name: jupyter-notebook
description: "Create, edit, scaffold, or validate reproducible Jupyter notebooks for analysis, experiments, tutorials, or reviewable handoffs. Use when the requested deliverable is an .ipynb file."
metadata:
  last_updated: "2026-12-13"
  tags: "[jupyter, notebook, python, analysis, tutorial]"
  version: "2.2"
---
# Jupyter Notebook

Create notebooks that are readable, reproducible, and easy to rerun. Treat the notebook as a deliverable, not a scratchpad dump.

## Workflow

1. Inspect the existing notebook and inputs. Identify the reader, purpose, expected result, execution environment, and whether the task needs a new notebook or a targeted edit.
2. Choose a shape that fits the work:
   - For analysis or experiments, state the question, data and provenance, assumptions, method, results, and takeaways. Write summaries after checking executed outputs.
   - For tutorials, state the audience and prerequisites, then pair small runnable steps with checks and brief explanations.
3. For a new notebook, prefer the bundled templates and helper over hand-authoring JSON:

   ~~~text
   python <active-skill-root>/scripts/new_notebook.py --kind experiment --title "Compare prompt variants" --out output/jupyter-notebook/compare-prompt-variants.ipynb
   ~~~

   Use kind tutorial for a teaching walkthrough. Run the helper from the project working directory; without --out, it writes under that workspace's output/jupyter-notebook folder, not into the installed skill. On Windows, use py -3 if python is not on PATH.
4. Keep the computation path clear. Show important inputs, filters, assumptions, dates, seeds, and source references. Use focused cells, avoid hidden state, bound outputs, and keep sensitive data and credentials out of cells and outputs.
5. When editing an existing notebook, preserve its purpose, order, metadata, and useful outputs. Make targeted changes. Read references/notebook-structure.md before touching raw JSON.
6. Review code and side effects before execution, especially for notebooks from untrusted sources. Use the intended project environment and run top-to-bottom when the environment allows. For example:

   ~~~text
   python -m jupyter nbconvert --to notebook --execute path/to/notebook.ipynb
   ~~~

   This writes an executed copy alongside the input. Check that the output path is unused. The --inplace option replaces the input; use it only when overwrite is intended or on a task-owned copy.
7. Validate the rendered flow, outputs, key calculations, and conclusions against the execution results. If execution is unavailable, report the exact dependency, kernel, data access, or environment step needed to reproduce it.

Read references/experiment-patterns.md or references/tutorial-patterns.md when the notebook needs a detailed mode outline. Use references/quality-checklist.md before handoff.

## Templates and helper

- Templates: assets/experiment-template.ipynb and assets/tutorial-template.ipynb.
- Helper: scripts/new_notebook.py. It uses only the Python standard library.
- The default output location is based on the current working directory and its nearest Git root. Set --out to choose a specific file. The helper refuses to overwrite an existing file unless --force is passed.
- Notebook execution needs a suitable Python kernel and Jupyter tools in the selected environment. Use the project's existing dependency manager; do not install packages just to scaffold a notebook.

<!-- MCP:START -->

<!-- PORTABILITY:START -->
## Cross-Client Portability

Resolve the helper path from the active skill folder. Codex user skills default to ~/.agents/skills; Claude Code user skills use ~/.claude/skills. Repository skills may live in a client-supported project skill root. Do not assume CODEX_HOME/skills is the default or that one client's skill path works in another. If the helper is unavailable, use the bundled templates or a manual notebook workflow.

<!-- PORTABILITY:END -->

## MCP Availability And Fallback

Preferred MCP Server: None required.

- Use local notebook files, the bundled templates, and installed Python or Jupyter commands.
- If execution tools are unavailable, validate the notebook structure and describe the runtime check the user can perform.
- Do not claim a notebook ran unless execution evidence exists.

<!-- MCP:END -->

## Anti-Patterns

- Replacing an existing notebook wholesale when a targeted edit will preserve its intent and outputs.
- Running untrusted notebook code before reviewing its filesystem, network, and package side effects.
- Writing takeaways from unexecuted calculations or presenting stale outputs as current results.
- Using --inplace without confirming that overwriting the input is intended.
- Returning huge tables, raw data, debug logs, secrets, or personal data in cell outputs.

## Verification Protocol

1. Pass/fail: The notebook parses as valid JSON and preserves the required notebook format fields and ordered cells.
2. Pass/fail: The requested sections and a readable top-to-bottom flow are present.
3. Pass/fail: The notebook ran top-to-bottom, or the precise execution gap is reported.
4. Pressure test: Confirm a failed cell stops validation by default and does not get presented as a successful run.
5. Success metric: The notebook path, checked outputs, conclusions, and any unverified runtime boundary are clear.

## Related Skills

- [codebase-to-course](../codebase-to-course/SKILL.md): Use it when turning code into a step-by-step teaching notebook.
- [notebooklm-management](../notebooklm-management/SKILL.md): Use it when the task also involves NotebookLM.
- [excel-sheet](../excel-sheet/SKILL.md): Use it when a workbook is the requested analysis artifact.
- [documentation-authoring](../documentation-authoring/SKILL.md): Use it when the notebook needs formal accompanying documentation.
