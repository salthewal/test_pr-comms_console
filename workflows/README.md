# Workflows

Workflows are multi-step business processes that may involve decisions, reviews, or your input at various stages. They coordinate multiple tools and actions into an end-to-end process.

## What's Here

| Workflow | What It Does | Trigger |
|---------|-------------|---------|
| `campaign-management/` | End-to-end PR campaign from planning to reporting | Manual |
| `reporting/` | Generates weekly/monthly PR performance reports | Scheduled |
| `content-approval/` | Draft -> review -> approve -> publish pipeline | Manual |
| `pitch-development/` | Research -> draft -> refine -> send media pitch | Manual |
| `event-management/` | Plan -> promote -> execute -> follow-up for events | Manual |

## How Workflows Differ from Automations

- **Workflows** have multiple steps, often with decision points or waiting for your review
- **Automations** do one thing when triggered, no decisions needed

Think of a workflow as a checklist that moves from step to step, sometimes automatically and sometimes waiting for you.

## Approvals

Each workflow has an `approvals` section in its `config.json`. Right now approvals are disabled (you're the only reviewer). When your team grows:

1. Set `"enabled": true` in the workflow's config.json
2. Add stages: `["author", "editor", "legal", "ceo"]`
3. Each stage can send Slack notifications when it's someone's turn to review

Different workflows can have different approval chains.

## Adding a New Workflow

1. Copy the `_template/` folder
2. Rename it (e.g. `crisis-comms`, `investor-relations`)
3. Edit the `README.md` and `config.json` inside
4. Build the n8n workflow and export to `config/n8n/`

Full guide: [../docs/adding-new-items.md](../docs/adding-new-items.md)
