# Contact Management

## What It Does

Keeps your media contact spreadsheet organised and up to date. Detects duplicates, flags outdated contacts, and can sync contacts from external sources.

## Why It Matters

A clean, current media list is the foundation of effective PR. Sending pitches to wrong email addresses or outdated contacts wastes time and damages credibility.

## How It Works

1. **Weekly scan** of your Google Sheet contact list
2. **Checks** for duplicate entries, missing fields, and bounced email addresses
3. **Flags** issues by adding a "Needs Review" tag in the sheet
4. **Sends** you a Slack summary of what needs attention

## Setup Instructions

1. Ensure Google Workspace is configured (see `config/google-workspace/`)
2. Create or identify your media contacts Google Sheet
3. Edit `config.json` - add your Google Sheet ID
4. Import the n8n workflow
5. Run manually to test, then activate weekly schedule

## Configuration

- `inputs.google_sheet_id` - Your contacts spreadsheet ID
- `inputs.required_fields` - Which columns must be filled in
- `schedule` - Default: weekly on Monday mornings
- `outputs.slack_channel` - Where the summary goes

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Sheet not found | Check the GOOGLE_SHEETS_ID in .env matches your sheet |
| No issues flagged | Verify the required_fields list matches your column headers |
| Permission denied | Re-check Google API credentials have Sheets access |
