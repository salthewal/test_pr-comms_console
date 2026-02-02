# Automations

Automations are triggered tasks that do one specific thing when an event happens or on a schedule. They're simpler than agents (no decision-making) and more focused than workflows (one task, not a multi-step process).

## What's Here

| Automation | What It Does | Trigger |
|-----------|-------------|---------|
| `media-monitoring/` | Sends alerts when your brand appears in media | Scheduled (hourly) |
| `contact-management/` | Keeps your media contact spreadsheet synced and up to date | On change / weekly |
| `press-distribution/` | Sends press releases to your media contact lists | Manual trigger |

## How Automations Differ from Agents and Workflows

- **Automations**: One trigger, one action. Simple and reliable.
- **Agents**: Monitor and decide what to do. More autonomous.
- **Workflows**: Multiple steps with decisions. More complex.

## Adding a New Automation

1. Copy the `_template/` folder
2. Rename it (e.g. `social-posting`, `event-reminder`)
3. Edit the `README.md` and `config.json` inside
4. Build the n8n workflow and export it to `config/n8n/`

Full guide: [../docs/adding-new-items.md](../docs/adding-new-items.md)
