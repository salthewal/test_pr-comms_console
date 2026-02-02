# Pitch Development

## What It Does

Guides the process of creating and sending media pitches, from initial research through drafting, refinement, and outreach to journalists.

## Why It Matters

A well-researched, personalised pitch is far more effective than a generic blast. This workflow ensures each pitch is tailored to the journalist and their beat.

## Steps

1. **Research**: Identify relevant journalists and understand what they cover
2. **Draft Pitch**: Create a personalised pitch based on the journalist's interests
3. **Refine**: Review and polish the pitch
4. **Send**: Deliver the pitch via email
5. **Follow Up**: Track responses and schedule follow-ups

## Setup Instructions

1. Ensure your media contacts sheet is up to date (see `automations/contact-management/`)
2. Edit `config.json` with your contacts sheet ID
3. Import the n8n workflow
4. Test with a single pitch before scaling

## Configuration

- `inputs.contacts_sheet` - Your media contacts Google Sheet
- `steps` - Customise the stages to match your pitch process
- `outputs.tracking` - Where pitch status is tracked

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No journalist data available | Ensure contacts sheet has beat/topic columns filled in |
| Pitch feels generic | Add more personalisation fields to your contacts sheet |
