# Press Distribution

## What It Does

Sends press releases to selected segments of your media contact list via email. You choose the contact group and provide the release; it handles personalisation and delivery.

## Why It Matters

Personalised, well-timed distribution increases the chance journalists will read and cover your news. Manual sending is slow and error-prone at scale.

## How It Works

1. **You trigger it** manually when a press release is approved
2. **Selects contacts** from your Google Sheet based on the segment you choose (e.g. "tech journalists", "national media")
3. **Personalises** the email with the journalist's name and outlet
4. **Sends** via Gmail
5. **Logs** the send to your Google Sheet and notifies you on Slack

## Setup Instructions

1. Ensure Google Workspace is configured for Gmail sending
2. Prepare your press release in Google Docs
3. Edit `config.json` - set your contact sheet ID and default segments
4. Import the n8n workflow
5. Test with a small group first before full distribution

## Configuration

- `inputs.google_sheet_id` - Your contacts spreadsheet
- `inputs.segments` - Contact groups you can select from
- `inputs.email_template` - Default email structure
- `outputs.log_sheet` - Where send logs are recorded

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Emails not sending | Check Gmail API is enabled and credentials are valid |
| Wrong contacts selected | Verify segment names match your sheet's "segment" column |
| Emails going to spam | Use a professional sender address; avoid all-caps subjects |
