# Canva Configuration

Canva is used for creating visual content for PR campaigns, social media, and reports.

## Setup

1. Go to the Canva Developer Portal: https://www.canva.com/developers/
2. Create an app and get your API key
3. Add to your `.env` file:
   ```
   CANVA_API_KEY=your-canva-api-key
   ```

## How Canva Fits In

- **Campaign visuals** - Social media graphics, press kit images
- **Report templates** - Branded coverage report layouts
- **Event materials** - Invitations, banners, social cards

## Integration with n8n

n8n can trigger Canva design generation or pull completed designs into your workflows.
Useful for automating social media post creation as part of a campaign workflow.

## Tips

- Keep a set of brand templates in Canva that your automations can reference
- Use Canva's brand kit feature to keep colours, fonts, and logos consistent
- Export designs to `data/templates/` if you need local copies
