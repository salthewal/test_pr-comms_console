# Config

This folder holds settings and credentials for every tool connected to your workspace.

## How It's Organized

Each tool gets its own folder:

| Folder | Tool | What It Connects To |
|--------|------|-------------------|
| `n8n/` | n8n | Workflow automation engine |
| `google-workspace/` | Google | Sheets, Docs, Gmail, Calendar |
| `slack/` | Slack | Notifications and alerts |
| `canva/` | Canva | Visual content creation |

## Adding a New Tool

1. Create a new folder here named after the tool (lowercase, hyphens): e.g. `meltwater/`
2. Add a `README.md` inside explaining how to set it up
3. Add the tool's API key to your `.env` file (the one in the root folder)
4. Update `.env.example` with the new key name (but NOT the real value)

## Important

- Real API keys go in the `.env` file in the root folder, NOT in these config folders
- These folders are for setup instructions, exported settings, and non-secret configurations
- The `.env` file is protected by `.gitignore` and will never be pushed to GitHub
