# Competitive Monitor

## What It Does

Tracks your competitors' PR activity, news coverage, and public announcements. Delivers a daily digest to Slack so you always know what they're up to.

## Why It Matters

Understanding competitor communications helps you spot industry trends, respond to market shifts, and identify opportunities to differentiate your brand's messaging.

## How It Works

1. **Runs daily** (morning) via n8n scheduled trigger
2. **Searches** news APIs for competitor brand names and key executives
3. **Categorises** mentions by type (press release, news article, social media)
4. **Compiles a digest** summarising what each competitor did
5. **Posts to Slack** with a formatted summary and links

## Setup Instructions

1. Ensure your `NEWSAPI_KEY` is in the `.env` file
2. Edit `config.json` in this folder:
   - Add competitor names and their key people to `inputs.competitors`
   - Set the Slack channel for digests
3. Import the n8n workflow from `config/n8n/`
4. Run manually once to verify, then activate

## Configuration

Key settings in `config.json`:

- `inputs.competitors` - List of competitor names to track
- `inputs.industry_terms` - Industry-specific keywords to monitor
- `schedule` - Default is daily at 8am
- `outputs.slack_channel` - Where the digest goes

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Digest is empty | Check competitor names are spelled correctly in config |
| Too much noise | Add more specific terms; remove generic company names |
| Missing a competitor | Add them to the `competitors` list in config.json |
