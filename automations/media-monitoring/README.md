# Media Monitoring

## What It Does

Runs on a schedule to check for new media coverage and sends you a Slack notification with a summary. Unlike the media-mention-tracker agent, this is a simpler alert system focused on quick notifications.

## Why It Matters

Timely awareness of media coverage lets you respond quickly, share positive coverage with stakeholders, and address any inaccuracies before they spread.

## How It Works

1. **Scheduled trigger** runs every hour via n8n
2. **Checks** news APIs for your brand keywords
3. **Sends** a Slack message with headline, source, and link for each new mention

## Setup Instructions

1. Add `NEWSAPI_KEY` to your `.env` file
2. Edit `config.json` - update keywords with your brand name
3. Import the n8n workflow
4. Test with a manual run, then activate the schedule

## Configuration

- `inputs.keywords` - Your brand name and key terms to monitor
- `schedule` - How often to check (default: hourly)
- `outputs.slack_channel` - Where notifications are sent

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No alerts coming through | Check NEWSAPI_KEY is valid and keywords aren't too narrow |
| Slack not receiving messages | Verify SLACK_WEBHOOK_URL in .env file |
