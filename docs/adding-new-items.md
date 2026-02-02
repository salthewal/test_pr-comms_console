# Adding New Agents, Automations, and Workflows

This guide walks you through adding a new item to your workspace. The process is the same whether you're adding an agent, automation, or workflow.

## Quick Version

1. Copy the `_template/` folder in the relevant section
2. Rename it using lowercase-with-hyphens
3. Edit the `README.md` and `config.json` inside
4. Build the n8n workflow
5. Save and commit to GitHub

## Detailed Steps

### Step 1: Decide What Type

| If you need... | Create a... | In folder... |
|---------------|-------------|-------------|
| Something that monitors and acts on its own | Agent | `agents/` |
| A simple triggered task | Automation | `automations/` |
| A multi-step process with decisions | Workflow | `workflows/` |

Not sure? Start with an automation. You can always upgrade it later.

### Step 2: Copy the Template

Open your terminal and run one of these commands (replace `your-item-name` with your actual name):

**For an agent:**
```bash
cp -r agents/_template agents/your-item-name
```

**For an automation:**
```bash
cp -r automations/_template automations/your-item-name
```

**For a workflow:**
```bash
cp -r workflows/_template workflows/your-item-name
```

Or simply copy-paste the `_template` folder in Finder and rename it.

### Step 3: Edit the README

Open the `README.md` inside your new folder. Replace all the `[bracketed text]` with your actual content:

- What it does
- Why it matters
- How it works (step by step)
- Setup instructions
- Troubleshooting tips

Write it as if you're explaining it to someone who has never seen it before. Future-you will thank present-you.

### Step 4: Edit the Config

Open `config.json` and fill in:

- `name` - A readable name for your item
- `description` - One sentence about what it does
- `status` - Start with `"draft"`, change to `"active"` when it's working
- `tools` - Which services it uses (e.g. `["n8n", "slack", "google-sheets"]`)
- `schedule` - When it runs
- `inputs` / `outputs` - What data goes in and comes out

### Step 5: Build in n8n

1. Create the workflow in n8n
2. Test it thoroughly
3. Export the workflow: three dots menu > Export
4. Save the exported JSON to `config/n8n/` using the naming format: `n8n-workflow-{name}.json`

### Step 6: Update Status

Once everything is tested and working:
1. Change `"status": "draft"` to `"status": "active"` in config.json
2. Update `"last_updated"` with today's date

### Step 7: Save to GitHub

```bash
git add .
git commit -m "Add: your-item-name agent/automation/workflow"
git push
```

## Adding a New Tool

If your new item uses a tool that isn't set up yet:

1. Create a folder in `config/` for the new tool (e.g. `config/meltwater/`)
2. Add a `README.md` with setup instructions
3. Add the API key to `.env` (and add the key name to `.env.example`)
4. Reference the tool in your item's `config.json` tools array

## Examples of Items You Might Add

- `agents/sentiment-analyzer` - Analyse tone of media coverage
- `agents/social-listener` - Monitor social media for brand mentions
- `automations/newsletter-builder` - Compile weekly PR newsletter
- `automations/crisis-alert` - Urgent notifications for negative coverage
- `workflows/crisis-comms` - Crisis communication response process
- `workflows/investor-relations` - IR announcement workflow
- `workflows/social-campaign` - Social media campaign management
