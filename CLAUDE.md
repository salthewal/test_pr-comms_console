# CLAUDE.md

This is a PR & Communications workspace for a solo Head of PR/Comms at an SME. The user is non-technical.

## Workspace Structure

- `agents/` - AI-powered autonomous monitors (run on schedule, watch for things)
- `automations/` - Triggered tasks that do one specific thing
- `workflows/` - Multi-step business processes with decision points
- `config/` - Tool configurations (n8n, Google Workspace, Slack, Canva)
- `data/` - Working files: contacts, templates, reports
- `docs/` - User-facing guides and reference material

## Key Patterns

- Every agent, automation, and workflow has a `README.md` and `config.json`
- Each section has a `_template/` folder users copy to create new items
- Config files include an `approvals` section for future team growth
- API keys live in `.env` (gitignored), `.env.example` has placeholders

## Naming Conventions

- Folders: `kebab-case` (e.g. `media-monitoring`)
- Config files: always `config.json` and `README.md`
- n8n exports: `n8n-workflow-{name}.json`
- Data files: `{type}-{description}-{date}.csv`
- Git commits: prefix with `Add:`, `Update:`, `Fix:`, `Remove:`

## Tools in Use

- **n8n** - Workflow automation engine
- **Google Workspace** - Sheets (contacts, tracking), Gmail, Docs, Calendar
- **Slack** - Notifications and alerts
- **Canva** - Visual content creation

## When Adding New Items

1. Copy the relevant `_template/` folder
2. Rename using kebab-case
3. Fill in README.md and config.json
4. New tools get a folder in `config/` and a key in `.env.example`

## Important

- The user is non-technical. Keep documentation clear, jargon-free, and step-by-step.
- Never commit `.env` files. Only `.env.example` with placeholder values.
- Report files in `data/reports/` are gitignored (large, regenerable).
- The workspace is designed to scale: new workflows, tools, and team approvals can be added without restructuring.
