# Automation Repository

This repository contains GitHub Actions workflows for automating tasks across the ameriglide organization.

## Scheduled PR Merges

The `scheduled-merges.yml` workflow runs daily at 2 AM EST and can be triggered manually.

### Manual Usage

1. Go to Actions tab in this repository
2. Select "Scheduled PR Merges" workflow
3. Click "Run workflow"
4. Enter:
   - Repository name (e.g., "beejax")
   - PR number
   - Merge method (squash/merge/rebase)

### Required Setup

1. Create a Personal Access Token or GitHub App with permissions:
   - `contents: write`
   - `pull_requests: write` 
   - `metadata: read`

2. Add the token as `ORG_AUTOMATION_TOKEN` secret in this repository's settings

### Example Usage

To merge PR #34 in the beejax repository:
- Repository: `beejax`
- PR Number: `34`
- Merge Method: `squash`