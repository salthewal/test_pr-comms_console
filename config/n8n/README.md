# n8n Configuration

n8n is the workflow automation engine that powers most of your automations and agents.

## Setup

1. Install n8n or use n8n Cloud: https://n8n.io
2. Get your API key: Go to **Settings > API** in your n8n dashboard
3. Add these to your `.env` file in the workspace root:
   ```
   N8N_BASE_URL=http://localhost:5678
   N8N_API_KEY=your-api-key
   ```

## Storing Workflow Exports

When you create or update an n8n workflow, export it and save it here:
- Use the naming format: `n8n-workflow-{name}.json`
- Example: `n8n-workflow-media-monitoring.json`

To export: In n8n, open the workflow > click the three dots menu > **Export**

To import: In n8n, go to **Workflows** > **Import from File** > select the JSON file

## Tips

- Always export your workflows after making changes (this is your backup)
- Keep one exported file per workflow
- The export includes all nodes and connections but NOT your credentials (those stay safe)
