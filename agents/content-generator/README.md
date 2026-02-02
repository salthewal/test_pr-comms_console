# Content Generator

## What It Does

Uses AI to draft PR content: press releases, social media posts, talking points, and media pitches. You provide the topic and key messages; it produces a first draft for you to review and refine.

## Why It Matters

First drafts are the most time-consuming part of writing. This agent gives you a solid starting point so you can focus on refining messaging rather than staring at a blank page.

## How It Works

1. **You trigger it** manually or as part of a campaign workflow
2. **You provide** the topic, key messages, tone, and target audience
3. **AI generates** a draft based on your brand voice guidelines
4. **Output is saved** to Google Docs for your review and editing
5. **Optionally notifies** you via Slack that a draft is ready

## Setup Instructions

1. Ensure your Google Workspace API is configured (see `config/google-workspace/`)
2. Edit `config.json` in this folder:
   - Set your brand voice guidelines in `inputs.brand_voice`
   - Configure output formats you want
3. Import the n8n workflow from `config/n8n/`
4. Test by requesting a sample press release draft

## Configuration

Key settings in `config.json`:

- `inputs.brand_voice` - Tone and style guidelines for your brand
- `inputs.content_types` - What it can generate (press release, social post, etc.)
- `outputs.destination` - Where drafts are saved (Google Docs by default)

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Drafts don't match your tone | Update `brand_voice` in config with more specific guidelines |
| Output is too generic | Provide more detailed key messages and context when triggering |
| Google Doc not created | Check Google Workspace API credentials in `.env` |
