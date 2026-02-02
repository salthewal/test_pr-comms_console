# Content Approval

## What It Does

Manages the lifecycle of PR content from first draft through review to final publication. Ensures content is reviewed before it goes out.

## Why It Matters

Even as a solo PR lead, having a structured review process catches errors and improves quality. When your team grows, this becomes essential for maintaining brand consistency and getting sign-off from stakeholders.

## Steps

1. **Draft**: Content is created (manually or via the content-generator agent)
2. **Self-Review**: You review the draft in Google Docs
3. **Approve**: Mark as approved (or loop back to draft for revisions)
4. **Publish/Send**: Approved content moves to distribution or publishing

### When your team grows, steps expand to:

1. **Draft**: Author creates content
2. **Editor Review**: Editor checks for quality and brand voice
3. **Legal Review**: Legal checks for compliance (if needed)
4. **Leadership Approval**: CEO or director signs off
5. **Publish/Send**: Approved content is distributed

## Setup Instructions

1. Create a content tracking Google Sheet or use Google Docs with status labels
2. Edit `config.json` to match your review process
3. Import the n8n workflow
4. Test with a sample piece of content

## Configuration

- `steps` - Your review stages (add more as your team grows)
- `approvals.stages` - Who reviews at each stage
- `approvals.notifications` - Slack alerts for review requests

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Content stuck in review | Check if the reviewer has been notified via Slack |
| Notifications not sending | Verify Slack webhook and channel name in config |
