# Google Workspace Configuration

Connects your workspace to Google Sheets, Docs, Gmail, and Calendar.

## Setup

No Google Cloud Console needed. You connect Google services in two ways:

### 1. Sheet URLs and IDs (for this workspace)

Your agents, automations, and workflows reference Google Sheets by their URL or Sheet ID. Just create the sheets in Google Drive as normal and paste the URLs or IDs into the relevant `config.json` files.

### 2. n8n Google Connection (for automated workflows)

When you set up a Google Sheets or Gmail node in n8n:
1. Click **Create New Credential** in the node settings
2. Select **OAuth2**
3. Click **Sign in with Google**
4. Authorise with your Google account
5. n8n handles the rest - no API keys needed

## Finding Your Google Sheets ID

The Sheet ID is the long string in the URL when you open a Google Sheet:
```
https://docs.google.com/spreadsheets/d/THIS_IS_YOUR_SHEET_ID/edit
```

You can use either the full URL or just the ID in your config files.

## Sheets You Need

Create these Google Sheets and add their IDs to the relevant configs:

| Sheet | Used By | Config Location |
|-------|---------|----------------|
| Media Contacts | contact-management, press-distribution, pitch-development | `automations/contact-management/config.json` |
| Media Mentions Log | media-mention-tracker, media-monitoring, reporting | `agents/media-mention-tracker/config.json` |
| Competitor Activity Log | competitive-monitor, reporting | `agents/competitive-monitor/config.json` |
| Distribution Log | press-distribution, reporting | `automations/press-distribution/config.json` |
| Campaign Tracker | campaign-management, reporting | `workflows/campaign-management/config.json` |

See `data/templates/README.md` for the recommended columns for each sheet.

## What This Connects To

- **Contacts spreadsheet** - Your media contact database
- **Report templates** - Auto-generated coverage reports
- **Press release drafts** - Google Docs for collaborative editing
- **Calendar** - Event and deadline tracking
