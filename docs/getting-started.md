# Getting Started

This guide walks you through setting up your PR & Communications workspace for the first time.

## What You'll Need

Before you begin, make sure you have:

- [ ] A GitHub account (for backing up your workspace)
- [ ] A Google account with access to Sheets and Gmail
- [ ] A Slack workspace (with permission to add apps)
- [ ] An n8n instance (cloud or self-hosted)
- [ ] A Canva account

## Step 1: Clone the Workspace

If you're setting this up on a new computer, clone it from GitHub:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

If this is your first time and there's no GitHub repo yet, skip to Step 5.

## Step 2: Set Up Your API Keys

1. In the workspace root folder, find the file `.env.example`
2. Copy it and rename the copy to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` in any text editor (VS Code, TextEdit, etc.)
4. Replace each `your-...-here` value with your real API key
5. **Important**: Never share this `.env` file or commit it to GitHub

### Where to find your keys:

| Key | Where to Get It |
|-----|----------------|
| Google API Key | [Google Cloud Console](https://console.cloud.google.com/apis/credentials) |
| Slack Webhook | [Slack API Apps](https://api.slack.com/apps) > Your App > Incoming Webhooks |
| n8n API Key | n8n Dashboard > Settings > API |
| Canva API Key | [Canva Developer Portal](https://www.canva.com/developers/) |
| NewsAPI Key | [NewsAPI Account](https://newsapi.org/account) |

## Step 3: Set Up Your Tools

Follow the setup guide in each config folder:

1. [config/n8n/README.md](../config/n8n/README.md) - Connect your n8n instance
2. [config/google-workspace/README.md](../config/google-workspace/README.md) - Set up Google APIs
3. [config/slack/README.md](../config/slack/README.md) - Configure Slack notifications
4. [config/canva/README.md](../config/canva/README.md) - Connect Canva

## Step 4: Set Up Your Contacts Sheet

1. Create a Google Sheet for your media contacts
2. Add the recommended columns from [data/contacts/README.md](../data/contacts/README.md)
3. Copy the Sheet ID (from the URL) into your `.env` file as `GOOGLE_SHEETS_ID`

## Step 5: Initialize GitHub (First Time Only)

If this is a brand new workspace that isn't on GitHub yet:

```bash
git init
git add .
git commit -m "Add: initial workspace structure"
```

Then create a repo on GitHub and push:

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

## Step 6: Test Your First Automation

Pick one automation to test:

1. Go to `automations/media-monitoring/`
2. Read the README for setup instructions
3. Import the n8n workflow and run it manually
4. Check Slack for the notification

## What's Next?

- Browse the [agents/](../agents/) folder to see what AI monitors are available
- Check [workflows/](../workflows/) for multi-step processes
- Read [adding-new-items.md](adding-new-items.md) when you want to create something new
- See [troubleshooting.md](troubleshooting.md) if you run into issues
