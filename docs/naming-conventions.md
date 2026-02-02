# Naming Conventions

Consistent naming makes it easy to find things and keeps the workspace organised as it grows.

## Folders

Use **lowercase with hyphens** (called "kebab-case"):

| Good | Bad |
|------|-----|
| `media-monitoring` | `Media Monitoring` |
| `press-distribution` | `press_distribution` |
| `content-generator` | `ContentGenerator` |

## Config Files

Every agent, automation, and workflow has:
- `config.json` - Settings and configuration
- `README.md` - Documentation

These names are always the same. Don't rename them.

## n8n Workflow Exports

Format: `n8n-workflow-{name}.json`

Examples:
- `n8n-workflow-media-monitoring.json`
- `n8n-workflow-press-distribution.json`
- `n8n-workflow-campaign-reporting.json`

## Data Files

Format: `{type}-{description}-{date}.{extension}`

Examples:
- `contacts-tech-journalists-2026-02.csv`
- `report-weekly-2026-02-01.pdf`
- `template-press-release-product-launch.md`

## Reports

Format: `report-{type}-{period}.{format}`

Examples:
- `report-weekly-2026-02-01.pdf`
- `report-monthly-2026-01.xlsx`
- `report-campaign-product-launch-2026.pdf`

## Git Commit Messages

Start each message with a verb prefix:

| Prefix | Use When |
|--------|----------|
| `Add:` | Creating something new |
| `Update:` | Changing something existing |
| `Fix:` | Correcting a problem |
| `Remove:` | Deleting something |

Examples:
```
Add: media-mention-tracker agent
Update: competitive-monitor keywords
Fix: Slack notification formatting
Remove: outdated contact export
```
