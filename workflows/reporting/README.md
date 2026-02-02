# Reporting

## What It Does

Automatically generates weekly and monthly PR performance reports by pulling data from your media monitoring, campaign tracking, and contact activity.

## Why It Matters

Regular reporting demonstrates PR value to leadership. Automating it saves hours of manual data gathering and ensures consistency.

## Steps

1. **Gather Data**: Pulls media mentions, coverage metrics, and campaign data from Google Sheets
2. **Analyse**: Calculates key metrics (mentions, reach, sentiment, share of voice)
3. **Generate Report**: Creates a formatted report in Google Docs or Sheets
4. **Distribute**: Sends the report summary to Slack and/or email

## Setup Instructions

1. Ensure your media monitoring and campaign sheets are set up
2. Edit `config.json` with your data source sheet IDs
3. Set the schedule (weekly on Fridays, monthly on the 1st)
4. Import the n8n workflow

## Configuration

- `schedule` - When reports are generated (default: weekly Friday, monthly 1st)
- `inputs.data_sources` - Google Sheet IDs to pull data from
- `outputs.report_format` - Google Docs, Sheets, or PDF
- `outputs.distribution` - Slack channel and/or email recipients

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Report is empty | Check data source sheet IDs are correct |
| Metrics look wrong | Verify the date range in config matches your reporting period |
| Report not sending | Check Slack webhook or email configuration |
