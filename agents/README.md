# Agents

Agents are AI-powered monitors that run autonomously on a schedule. They watch for things and take action without you needing to trigger them.

## What's Here

| Agent | What It Does | Schedule |
|-------|-------------|----------|
| `media-mention-tracker/` | Scans news and web for mentions of your brand | Hourly |
| `competitive-monitor/` | Tracks competitor PR activity and coverage | Daily |
| `content-generator/` | Drafts press releases, social posts, and talking points | On demand |

## How Agents Differ from Automations

- **Agents** are proactive: they look for things and decide what to do
- **Automations** are reactive: they wait for a trigger and do one task

Think of an agent as a virtual team member who keeps an eye on things for you.

## Adding a New Agent

1. Copy the `_template/` folder
2. Rename it using lowercase-with-hyphens (e.g. `sentiment-analyzer`)
3. Edit the `README.md` inside to describe what it does
4. Edit `config.json` to set up its behaviour
5. Build the actual automation in n8n and export the workflow here

Full guide: [../docs/adding-new-items.md](../docs/adding-new-items.md)
