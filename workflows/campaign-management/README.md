# Campaign Management

## What It Does

Manages an end-to-end PR campaign from initial planning through execution to final reporting. Tracks progress across all stages and keeps everything in one place.

## Why It Matters

PR campaigns have many moving parts. This workflow ensures nothing falls through the cracks and gives you a clear view of where each campaign stands.

## Steps

1. **Plan**: Define campaign objectives, key messages, target media, and timeline
2. **Create Content**: Draft press releases, social posts, and pitch emails
3. **Review**: Review and refine all content (approval stage when team grows)
4. **Distribute**: Send press releases and pitches to media contacts
5. **Monitor**: Track coverage and media responses
6. **Report**: Compile campaign results and coverage metrics

## Setup Instructions

1. Ensure Google Workspace and Slack are configured
2. Create a campaign tracking Google Sheet (or use the template in `data/templates/`)
3. Edit `config.json` with your sheet ID
4. Set up the n8n workflow to move through each stage

## Configuration

- `steps` - Campaign stages (customise to match your process)
- `inputs.tracking_sheet` - Google Sheet for campaign tracking
- `outputs.report_destination` - Where final reports are saved

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Campaign stuck at a stage | Check the n8n workflow for errors at that step |
| Report not generating | Verify Google Sheets API access and sheet ID |
