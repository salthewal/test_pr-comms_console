# Troubleshooting

Common issues and how to fix them.

## API Keys & Connections

### "Unauthorised" or "Invalid API Key" errors

**Problem**: A tool can't connect because the API key is wrong or expired.

**Fix**:
1. Open your `.env` file
2. Check that the key for the failing service is correct (no extra spaces or line breaks)
3. If you recently regenerated the key, update it in `.env`
4. Restart n8n after changing `.env` values

### "Permission denied" errors with Google

**Problem**: Google API returns a permission error.

**Fix**:
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Check that the required API is enabled (Sheets, Gmail, etc.)
3. Verify your API key or OAuth credentials have the right scopes
4. Make sure the Google Sheet is shared with the service account email (if using OAuth)

## Slack Notifications

### Messages not appearing in Slack

**Check these in order**:
1. Is the `SLACK_WEBHOOK_URL` in `.env` correct?
2. Does the webhook point to the right channel?
3. Is the Slack app still installed in your workspace?
4. Test the webhook manually: paste the URL in a browser or use the n8n HTTP Request node

### Wrong channel

**Fix**: Update the webhook URL in `.env`. Each webhook is tied to a specific channel. Create a new webhook for a different channel.

## n8n Workflows

### Workflow not running on schedule

**Check**:
1. Is the workflow activated (green toggle) in n8n?
2. Is the schedule trigger node configured correctly?
3. Is your n8n instance running? (Check n8n dashboard)

### Workflow errors

1. Open the workflow in n8n
2. Click on the failed node (it will be highlighted in red)
3. Check the error message in the node output
4. Common fixes:
   - Missing API key: check `.env`
   - Wrong Sheet ID: verify the ID matches your Google Sheet
   - Rate limit: the API is being called too often; increase the schedule interval

## Git & GitHub

### "Nothing to commit" when you expect changes

**Fix**: Make sure you saved the files. Then run:
```bash
git status
```
This shows which files have changed. If your changes don't appear, you may be in the wrong folder.

### Accidentally committed .env file

**Immediate action**:
1. Remove it from git tracking:
   ```bash
   git rm --cached .env
   git commit -m "Remove: .env from tracking"
   git push
   ```
2. Rotate ALL your API keys immediately (generate new ones from each service)
3. Update your `.env` with the new keys

### Push rejected

**Fix**: Pull first, then push:
```bash
git pull
git push
```

## General Tips

- **When in doubt, check `.env` first.** Most connection issues come from missing or wrong API keys.
- **Read the error message.** It usually tells you exactly what's wrong.
- **Test manually in n8n.** Before activating a schedule, run the workflow manually and check each node's output.
- **Check the README.** Each agent/automation/workflow has troubleshooting tips specific to it.
