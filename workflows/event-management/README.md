# Event Management

## What It Does

Manages the full lifecycle of a PR event: planning, promotion, execution, and post-event follow-up. Keeps all tasks on track and coordinates across tools.

## Why It Matters

Events involve many moving parts across a tight timeline. This workflow ensures nothing is missed, from venue booking to thank-you emails.

## Steps

1. **Plan**: Define event objectives, audience, date, venue, and budget
2. **Create Materials**: Design invitations, press kits, social content (Canva + Google Docs)
3. **Promote**: Send invitations to media contacts and post on social channels
4. **Execute**: Day-of logistics checklist and live social posting
5. **Follow Up**: Send thank-you emails, share coverage, compile event report

## Setup Instructions

1. Create an event tracking Google Sheet
2. Edit `config.json` with your sheet ID and event details
3. Set up Canva templates for event materials
4. Import the n8n workflow

## Configuration

- `steps` - Event stages (customise based on your event type)
- `inputs.tracking_sheet` - Google Sheet for event task tracking
- `inputs.event_types` - Types of events you run
- `outputs.post_event_report` - Where the wrap-up report goes

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Invitations not sending | Check Gmail API and contact list segments |
| Timeline slipping | Review the tracking sheet for overdue tasks |
| Missing materials | Check Canva designs are exported to data/templates/ |
