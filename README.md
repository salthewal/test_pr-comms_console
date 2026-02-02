# PR & Communications Workspace

A structured workspace for managing PR automations, workflows, and AI agents.

## Quick Start

1. Read [docs/getting-started.md](docs/getting-started.md) for setup instructions
2. Copy your `.env.example` to `.env` and add your API keys
3. Browse the folders below to see what's available

## Folder Structure

| Folder | What's Inside | When to Use |
|--------|--------------|-------------|
| `config/` | Tool settings (n8n, Slack, Google, Canva) | Setting up or changing tool connections |
| `agents/` | AI monitors that run autonomously | Tracking media mentions, competitors, generating content |
| `automations/` | Triggered tasks that do one thing | Sending alerts, syncing contacts, distributing releases |
| `workflows/` | Multi-step processes with decisions | Running campaigns, approvals, reporting, pitches, events |
| `data/` | Working files (contacts, templates, reports) | Storing and accessing your PR data |
| `docs/` | Guides and reference material | Learning how to use and expand this workspace |

## Agents vs Automations vs Workflows

| Type | What it does | Example |
|------|-------------|---------|
| **Agent** | Runs on a schedule, watches for things and acts on its own | Media mention tracker scans news every hour |
| **Automation** | Triggered by an event, does one specific task | New contact added to sheet -> sends welcome email |
| **Workflow** | Multi-step process that may need your input at stages | Campaign: plan -> create content -> review -> distribute -> report |

## Adding Something New

Every folder has a `_template/` subfolder. To add a new agent, automation, or workflow:

1. Copy the `_template/` folder
2. Rename it using lowercase-with-hyphens (e.g. `crisis-comms`)
3. Edit the `README.md` and `config.json` inside
4. Save and commit to GitHub

Full instructions: [docs/adding-new-items.md](docs/adding-new-items.md)

## Naming Rules

- **Folders**: lowercase with hyphens (`media-monitoring`, not `Media Monitoring`)
- **Data files**: `{type}-{description}-{date}.csv` (e.g. `contacts-tech-journalists-2026-02.csv`)
- **n8n exports**: `n8n-workflow-{name}.json`

## Tools Used

- **n8n** - Workflow automation engine
- **Google Workspace** - Sheets, Docs, Gmail, Calendar
- **Slack** - Notifications and team communication
- **Canva** - Visual content creation
