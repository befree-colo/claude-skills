# job-application skill

A Claude skill that turns a job posting link into a fit check, a Jira ticket under a weekly epic, and a tailored Google Docs resume built from a portfolio content repo.

## Requirements

### Connectors (MCP)

| Connector | Used for |
|---|---|
| **Atlassian** (Jira) | Searching for duplicate tickets, finding or creating the weekly epic, creating and updating the application story. Also supplies your Jira cloud ID and account ID at runtime. |
| **Google Drive** | Finding the resumes folder, copying the latest resume as a template, exporting it to PDF to check the page count. |
| **Google Docs** | Rewriting the copied resume. |

### Other capabilities

- **Web fetch** to read the job posting, plus a **browser** (Claude's built-in browser, Claude in Chrome or the cloud browser) for job boards that only render with JavaScript (Workday, NEOGOV, some Greenhouse pages).
- **A shell with `git` and `pdfinfo`** to clone the content repo and count PDF pages. The content repo is expected to be public, so no GitHub connector is needed.
- **The `google-workspace` skill** (built into Claude), which the workflow reads before editing Docs.

## Recommended: a dedicated Google account for Claude

Instead of connecting Google Drive and Docs with your personal account, create a separate Google account just for the Claude connectors, and share only your resumes folder with it (as Editor). That way:

- Claude can see and edit only the resumes folder, not the rest of your Drive.
- Everything Claude creates is owned by that account, so it's easy to see what came from Claude.
- You can revoke access by unsharing the folder or disconnecting that one account.

Set `drive.resumes_folder_id` in `config.yaml` to the shared folder's ID (the last part of its Drive URL). Because the folder is shared rather than owned, a name search may not find it reliably.

## Setup

1. Copy `config.example.yaml` to `config.yaml` and fill in your values. `config.yaml` is git-ignored.
2. Connect the Atlassian, Google Drive and Google Docs connectors in Claude (Google ones with the dedicated account above, if you use one).
3. Make sure your Jira project has an epic "Start date" field and set `jira.start_date_field` to its ID.
4. Add this folder (with your `config.yaml`) as a skill.

Jira cloud ID and your account ID are looked up at runtime, so they never need to be stored.
