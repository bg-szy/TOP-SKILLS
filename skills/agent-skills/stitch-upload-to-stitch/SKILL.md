---
name: stitch-upload-to-stitch
description: "Upload approved local HTML, Markdown, and image assets to Stitch using direct V2 MCP for small text files or the API script for large, binary, or V1 uploads."
license: "Apache-2.0"
metadata:
  last_updated: "2026-12-13"
  tags: "[stitch, upload, assets, html, mcp]"
  version: "2.1"
---
# Upload-to-Stitch

Upload local assets to Stitch. Use V2 MCP `file_save` + `canvas_add` for
small UTF-8 HTML and Markdown files; use the upload script for large files,
binary images, or V1 hosts.

## Choosing the Upload Method

- **V2 (`/mcp/v2`) text files:** Call `file_save` with the file path,
  content, and MIME type. For each user-visible screen or document, call
  `canvas_add` once with the matching `sourceType` (`SCREEN`,
  `DESIGN_SYSTEM`, `HTML`, or `DOCUMENT`). Do not add helper CSS/JS files
  as canvas items or create duplicate nodes when updating an existing file.
- **Large files, images, or V1 (`/mcp/v1`):** Use the Python upload script
  below. It sends the file directly over HTTP, so keep the API key in an
  approved secret source and out of chat and durable files.
- If a V2 write rejects a legacy non-Canvas project, ask the user to upgrade
  it in Stitch or choose/create a Canvas project.

## Steps

### 1. Identify Target Project

Use `project_list` on V2 or `list_projects` on V1 to find the `projectId`,
if the host exposes that tool.

### 2. Check API-Key Availability (Script / V1 Only)

V2 text uploads through `file_save` do not require an API key. For the Python
script or V1, make sure `STITCH_API_KEY` is already available through an
approved secret store or process environment. Prefer this environment variable
over the compatibility `--api-key` argument, which may appear in process lists.

> [!IMPORTANT]
> If no approved secret source is available, stop and report the blocker. Do
> not ask the user to paste an API key into chat and do not proceed with a
> guessed or exposed credential.

### 3. Run Upload Script

> [!WARNING]
Confirm the user authorized the exact files and destination project. Ask only
if the requested upload scope is unclear.

Use an approved shell or CLI to execute the Python script:

```bash
python3 <SKILL_DIR>/scripts/upload_to_stitch.py \
  --project-id <PROJECT_ID> \
  --file-path <PATH_TO_FILE> \
  [--api-url <STITCH_API_URL>] \
  [--title <SCREEN_TITLE>] \
  [--generated-by <GENERATED_BY>]
```

> [!TIP]
> **macOS / SSL Certificate Troubleshooting:**
> If the upload fails with `ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] unable to get local issuer certificate`, the Python environment may lack a usable CA bundle.
>
> The script uses `SSL_CERT_FILE` when set, otherwise it uses `certifi` if available. Use an approved CA bundle and keep the environment setting outside the command line:
> ```bash
> export SSL_CERT_FILE=<APPROVED_CA_BUNDLE>
> python3 <SKILL_DIR>/scripts/upload_to_stitch.py \
>   --project-id <PROJECT_ID> \
>   --file-path <PATH_TO_FILE> \
>   [--api-url <STITCH_API_URL>] \
>   [--title <SCREEN_TITLE>] \
>   [--generated-by <GENERATED_BY>]
> ```

### Supported File Types

| Extension | MIME Type |
|:---|:---|
| `.png` | `image/png` |
| `.jpg`, `.jpeg` | `image/jpeg` |
| `.webp` | `image/webp` |
| `.html`, `.htm` | `text/html` |
| `.md` | `text/markdown` |

The script auto-detects MIME type from the file extension.

### Script Options

- `--project-id`: **Required**. The Stitch project ID.
- `--file-path`: **Required**. Path to the local file to upload.
- `STITCH_API_KEY`: Preferred environment variable for Stitch authorization.
- `--api-key`: Optional compatibility argument; avoid it because process
  listings may expose its value.
- `--api-url`: Optional. Base URL of the Stitch API. Defaults to `https://stitch.googleapis.com`.
- `--title`: Optional. Title for the uploaded screen. When uploading extracted HTML from a web app, set this to the **route path** of the page (e.g., `'/dashboard'`, `'/settings/profile'`, `'/inbox'`) so that the screen name/title in Stitch clearly identifies the route.
- `--generated-by`: Optional. Specify how the uploaded file was generated (for
  example, `stitch::extract-static-html`, `Claude Code`, or `Codex`).
- `--create-screen-instances` / `--no-create-screen-instances`: Include or
  suppress screen instances; inclusion is the default.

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

Preferred MCP Server: Stitch MCP

- Use the documented fallback when this server is unavailable.
- Use local `.stitch/` artifacts, exported HTML or screenshots, bundled scripts, and the Stitch web UI when the host does not expose the needed Stitch MCP operation.
- Do not claim screen lookup, generation, editing, or variant MCP calls unless those tools are present in the active host tool list.
- Do not claim an MCP operation was used when the active host does not expose it.

<!-- MCP:END -->

## Anti-Patterns

- Claiming a Stitch screen-generation, screen-editing, or screen-retrieval MCP call succeeded when the active host does not expose that tool.
- Uploading files, screenshots, HTML, markdown, or design assets to Stitch without user-approved destination and artifact details.
- Reading, printing, storing, or committing Stitch API keys, MCP config secrets, cookies, or credential-bearing files.
- Treating generated design or code as final without local render, syntax, or artifact verification.
- Collapsing this workflow into a broader frontend/design skill when Stitch-specific files, project IDs, or design-system assets matter.

## Verification Protocol

Before claiming this skill was applied successfully:

1. Pass/fail: The file type is supported: `.html`, `.htm`, `.md`, `.png`, `.jpg`, `.jpeg`, or `.webp`.
2. Pass/fail: User approval covers the actual file and destination project.
3. Pass/fail: The response returned expected IDs, or the failure response is captured without leaking secrets.
4. Pass/fail: Local metadata was updated without credentials.
5. Pressure-test scenario: Repeat the workflow with Stitch MCP screen tools unavailable and confirm the fallback path remains honest and actionable.
6. Success metric: The user can identify the exact artifact, project/design-system target, and verification evidence without relying on unstated MCP behavior.

## Related Skills

- [stitch-code-to-design](../stitch-code-to-design/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-manage-design-system](../stitch-manage-design-system/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
- [stitch-extract-static-html](../stitch-extract-static-html/SKILL.md): Use when the task also needs this adjacent Stitch workflow.
