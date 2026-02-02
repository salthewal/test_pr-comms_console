# Slack Configuration

Slack is used for notifications, alerts, and team communication about PR activities.

## Setup

### Option 1: Incoming Webhook (simplest - for notifications only)
1. Go to https://api.slack.com/apps
2. Click **Create New App > From scratch**
3. Name it something like "PR Workspace Bot"
4. Go to **Incoming Webhooks** > toggle it on
5. Click **Add New Webhook to Workspace** > select your channel
6. Copy the webhook URL and add to `.env`:
   ```
   SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx/xxx/xxx
   ```

### Option 2: Bot Token (for richer interactions)
1. Follow steps 1-3 above
2. Go to **OAuth & Permissions**
3. Add scopes: `chat:write`, `channels:read`
4. Install to workspace and copy the Bot Token:
   ```
   SLACK_BOT_TOKEN=xoxb-your-token
   ```

## What Gets Sent to Slack

- Media mention alerts (from the media-mention-tracker agent)
- Competitive intelligence updates
- Approval requests for content (when team approvals are enabled)
- Weekly/monthly report summaries

## Recommended Channels

Consider creating these Slack channels:
- `#pr-alerts` - Automated media mention notifications
- `#pr-approvals` - Content review requests (for when your team grows)
- `#pr-reports` - Weekly and monthly report summaries
