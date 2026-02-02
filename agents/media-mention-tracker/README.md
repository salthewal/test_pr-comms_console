# Media Mention Tracker

## What It Does

Scans news sources and the web for mentions of your brand, spokespeople, and key topics. Sends you a Slack alert when something is found.

## Why It Matters

Catching media mentions quickly lets you respond to coverage (positive or negative), amplify good press, and stay aware of how your brand appears in public.

## How It Works

1. **Runs hourly** via n8n on a scheduled trigger
2. **Searches** news APIs and web sources for your configured keywords
3. **Filters** results to remove duplicates and irrelevant matches
4. **Sends a Slack alert** with the headline, source, and link
5. **Logs** the mention to your Google Sheet for monthly reporting

## Setup Instructions

1. Add your `NEWSAPI_KEY` to the `.env` file (get one at https://newsapi.org)
2. Edit `config.json` in this folder:
   - Set your brand name and keywords in `inputs`
   - Choose your Slack notification channel
3. Import the n8n workflow (when available) from `config/n8n/`
4. Run it once manually to test, then activate the schedule

## Configuration

Key settings in `config.json`:

- `inputs.keywords` - Brand name, spokesperson names, product names
- `inputs.exclude` - Terms to filter out (reduces false matches)
- `schedule` - Default is hourly; change to suit your needs
- `outputs.slack_channel` - Where alerts go

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No results found | Check your keywords aren't too specific; try broader terms |
| Too many irrelevant results | Add terms to the `exclude` list |
| Slack alerts not arriving | Verify your `SLACK_WEBHOOK_URL` in `.env` |
| Duplicate alerts | The agent deduplicates by URL; if still happening, check the Google Sheet log |
