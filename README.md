# 🎯 Multi-Repository ORT Management (Unified)

**Complete solution for orchestrating and monitoring ORT (OSS Review Toolkit) analysis across multiple GitHub repositories - all in one place.**

[![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-blue?logo=github-actions)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Advanced Features](#advanced-features)

---

## 🎯 Overview

This **unified repository** combines two powerful workflows into a single deployment:

1. **🚀 Orchestrator** - Triggers ORT analysis across multiple repositories
2. **📊 Dashboard** - Collects results and displays them in a beautiful web interface

**Why unified?**
- ✅ Single repository to maintain
- ✅ Simplified deployment (one-time setup)
- ✅ Synchronized configuration
- ✅ Easier repository list management
- ✅ Shared PAT token

**Perfect for:**
- Organizations with 5+ repositories needing license compliance monitoring
- DevOps teams coordinating security scans
- Compliance officers requiring executive dashboards
- Teams wanting centralized ORT management

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│  Multi-Repo ORT Management Repository      │
│  (This single unified repo)                │
│                                             │
│  ┌────────────────────────────────────┐   │
│  │  Workflow 1: Orchestrator          │   │
│  │  • Runs at 2 AM UTC daily          │   │
│  │  • Triggers ORT scans in all repos │   │
│  │  • Parallel execution (3 at a time)│   │
│  └──────────────┬─────────────────────┘   │
│                 │                           │
│                 ▼                           │
│         [Target Repos Run ORT]             │
│         (~15-30 minutes)                   │
│                 │                           │
│                 ▼                           │
│  ┌────────────────────────────────────┐   │
│  │  Workflow 2: Dashboard             │   │
│  │  • Runs at 3 AM UTC daily          │   │
│  │  • Collects ORT results via API    │   │
│  │  • Generates beautiful HTML        │   │
│  │  • Deploys to GitHub Pages         │   │
│  └────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘
                     │
                     ▼
         ┌──────────────────────┐
         │  GitHub Pages Site   │
         │  Dashboard visible   │
         │  to all stakeholders │
         └──────────────────────┘
```

### **Workflow Timing**

```
Daily Schedule:
02:00 UTC ─► Orchestrator triggers ORT scans
02:00-02:30 ─► Target repos execute ORT analysis
03:00 UTC ─► Dashboard collects results & deploys
03:15 UTC ─► Dashboard live with latest data
```

---

## 🚀 Quick Start

### **Step 1: Create Unified Repository**

```bash
# Create a new repository on GitHub
# Name: ort-management (or license-compliance-hub)
# Initialize with README
```

### **Step 2: Copy Workflows**

```bash
# Clone this directory structure to your new repo
cd /path/to/your/ort-management-repo

# Copy both workflows
mkdir -p .github/workflows
cp multi-repo-unified/.github/workflows/*.yml .github/workflows/
```

**Your repository structure should look like:**
```
ort-management/
├── .github/
│   └── workflows/
│       ├── 1-trigger-ort-analysis.yml
│       └── 2-generate-dashboard.yml
├── config/
│   └── repositories.json          ← 🌟 Single config file!
└── README.md
```

### **Step 3: Configure Target Repositories**

**✨ NEW: Single Configuration File!**

Edit **ONE file only**: `config/repositories.json`

```json
{
  "repositories": [
    "your-org/repo1",
    "your-org/repo2",
    "your-org/repo3"
  ],
  "workflow_config": {
    "ort_workflow_name": "action_ort_llm_workflow_deploy.yml",
    "target_branch": "main",
    "max_parallel": 3,
    "trigger_delay_seconds": 10
  },
  "dashboard_config": {
    "page_title": "Multi-Repository ORT Dashboard",
    "organization_name": "Your Organization"
  }
}
```

**That's it!** Both workflows automatically read from this file.

📖 **See [CONFIG_GUIDE.md](CONFIG_GUIDE.md) for detailed configuration options.**

### **Step 4: Create PAT Token**

1. Go to **GitHub Settings** → **Developer settings** → **Personal Access Tokens** → **Fine-grained tokens**
2. Click **Generate new token**
3. **Token name:** `ort-management-access`
4. **Expiration:** 90 days (recommended)
5. **Repository access:**
   - ✅ Select **All repositories** (for orchestrator + dashboard access)
   - OR select specific repos you want to monitor
6. **Permissions:**
   - ✅ **Actions:** Read and write (to trigger workflows)
   - ✅ **Contents:** Read-only (to read workflow files)
   - ✅ **Metadata:** Read-only (required)
7. Click **Generate token** and **copy it immediately**

### **Step 5: Add Token to Repository**

1. Go to your **ort-management repository** → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. **Name:** `PAT_TOKEN` (must be exactly this name)
4. **Value:** Paste your token
5. Click **Add secret**

### **Step 6: Enable GitHub Pages**

1. Go to **Repository Settings** → **Pages**
2. **Source:** Deploy from a branch
3. **Branch:** Select `gh-pages` (will be auto-created on first run)
4. **Folder:** / (root)
5. Click **Save**

### **Step 7: Verify Target Repositories**

Ensure each target repository has:
```bash
.github/workflows/action_ort_llm_workflow_deploy.yml
```

If your ORT workflow has a different name, update `config/repositories.json`:
```json
"workflow_config": {
  "ort_workflow_name": "your-ort-workflow-name.yml",
  ...
}
```

### **Step 8: Test the System**

**Test Orchestrator:**
1. Go to **Actions** tab
2. Select **"1. Trigger ORT Analysis (Multi-Repo)"**
3. Click **Run workflow** → **Run workflow**
4. Watch logs to verify all repos are triggered

**Test Dashboard:**
1. Wait for orchestrator to complete (~5 minutes)
2. Go to **Actions** tab
3. Select **"2. Generate ORT Dashboard (Multi-Repo)"**
4. Click **Run workflow** → **Run workflow**
5. Once complete, visit your dashboard URL

**Dashboard URL format:**
```
https://<your-username>.github.io/<ort-management-repo-name>/
```

Example: `https://arkawick.github.io/ort-management/`

---

## ⚙️ Configuration

### **Repository List Management**

**✨ Single Configuration File!**

Edit **ONE file only**: `config/repositories.json`

**Example: Adding a new repository**

1. **Edit** `config/repositories.json`
   ```json
   {
     "repositories": [
       "arkawick/scipy",
       "arkawick/numpy",
       "arkawick/pandas"  ← ADD THIS
     ],
     ...
   }
   ```

2. **Validate** JSON syntax
   ```bash
   cat config/repositories.json | jq .
   ```

3. **Commit and push**
   ```bash
   git add config/repositories.json
   git commit -m "Add pandas repository to ORT monitoring"
   git push
   ```

**That's it!** Both workflows automatically read the updated list.

📖 **See [CONFIG_GUIDE.md](CONFIG_GUIDE.md) for more examples.**

### **Execution Schedule**

**Orchestrator** (`1-trigger-ort-analysis.yml`, line 6):
```yaml
schedule:
  - cron: '0 2 * * *'  # Daily at 2 AM UTC
  # Options:
  # - cron: '0 */6 * * *'  # Every 6 hours
  # - cron: '0 0 * * 1'    # Weekly on Monday
  # - cron: '0 0 1 * *'    # Monthly on 1st
```

**Dashboard** (`2-generate-dashboard.yml`, line 6):
```yaml
schedule:
  - cron: '0 3 * * *'  # Daily at 3 AM UTC (1 hour after orchestrator)
  # Must run AFTER orchestrator + ORT completion time
  # Recommended: 1-2 hours after orchestrator
```

⚠️ **Important:** Dashboard must run after ORT scans complete!

### **Concurrency Control**

Adjust parallel repo execution in `config/repositories.json`:
```json
"workflow_config": {
  "max_parallel": 3  // Number of repos to trigger simultaneously
  // Options:
  // - 1: Sequential (slow but safe)
  // - 3: Balanced (recommended)
  // - 5-10: Fast (requires high API rate limits)
```

### **Target Branch**

Change target branch for ORT workflows in `config/repositories.json`:
```json
"workflow_config": {
  "target_branch": "main"
  // Or: "master", "develop", "production"
}
```

---

## 🔍 How It Works

### **Complete Flow**

```
┌─────────────────────────────────────┐
│  1. SCHEDULED TRIGGER (2 AM UTC)   │
│     OR Manual Run                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  2. ORCHESTRATOR WORKFLOW          │
│  ┌────────────────────────────┐    │
│  │ Matrix expands to jobs:    │    │
│  │  - Job 1: scipy            │    │
│  │  - Job 2: numpy            │    │
│  │  - Job 3: pandas           │    │
│  └────────────────────────────┘    │
│  Triggers run in parallel (max 3)  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  3. TARGET REPOS EXECUTE ORT       │
│  ┌──────┐  ┌──────┐  ┌──────┐     │
│  │scipy │  │numpy │  │pandas│     │
│  │ ORT  │  │ ORT  │  │ ORT  │     │
│  │runs  │  │runs  │  │runs  │     │
│  └──┬───┘  └──┬───┘  └──┬───┘     │
│     │         │         │          │
│     └─────────┴─────────┘          │
│      Results stored in repos       │
└──────────────┬──────────────────────┘
               │
               │ Wait ~1 hour
               ▼
┌─────────────────────────────────────┐
│  4. SCHEDULED TRIGGER (3 AM UTC)   │
│     OR Manual Run                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  5. DASHBOARD WORKFLOW             │
│  ┌────────────────────────────┐    │
│  │ Fetch latest run status    │    │
│  │ via GitHub API for each:   │    │
│  │  - scipy ✅ Success        │    │
│  │  - numpy ✅ Success        │    │
│  │  - pandas ⚠️ Warnings      │    │
│  └────────────────────────────┘    │
│  Generate JSON + HTML dashboard    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  6. DEPLOY TO GITHUB PAGES         │
│  Dashboard live at:                │
│  https://yourorg.github.io/ort/    │
└─────────────────────────────────────┘
```

### **Why Two Separate Workflows?**

1. **Different Timing Requirements**
   - Orchestrator needs to trigger immediately
   - Dashboard needs to wait for ORT completion

2. **Independent Execution**
   - Can trigger orchestrator without rebuilding dashboard
   - Can refresh dashboard without retriggering scans

3. **Different Failure Modes**
   - Orchestrator failure doesn't block dashboard
   - Dashboard failure doesn't re-trigger scans

4. **Manual Flexibility**
   - Trigger scans on-demand (orchestrator only)
   - Update dashboard on-demand (dashboard only)
   - Different schedules for different needs

---

## 🎬 Usage

### **Scenario 1: Automatic Daily Monitoring**

**Setup:** Default configuration (already done in Quick Start)

**What happens:**
- **2:00 AM UTC:** Orchestrator triggers all repo scans
- **2:00-2:30 AM:** Target repos run ORT analysis
- **3:00 AM UTC:** Dashboard collects results
- **3:15 AM UTC:** Dashboard updated and live

**User action required:** None! Check dashboard anytime.

---

### **Scenario 2: Manual Scan of All Repos**

**When:** Before important releases, after major dependency updates

**Steps:**
1. Go to **Actions** tab
2. Select **"1. Trigger ORT Analysis (Multi-Repo)"**
3. Click **Run workflow** → **Run workflow**
4. Wait 20-30 minutes for scans to complete
5. Go back to **Actions** tab
6. Select **"2. Generate ORT Dashboard (Multi-Repo)"**
7. Click **Run workflow** → **Run workflow**
8. Check dashboard after ~2 minutes

---

### **Scenario 3: Scan Specific Repositories Only**

**When:** After changes to specific projects

**Steps:**
1. Go to **Actions** tab
2. Select **"1. Trigger ORT Analysis (Multi-Repo)"**
3. Click **Run workflow**
4. **repositories:** Enter `scipy,numpy` (comma-separated)
5. Click **Run workflow**
6. Only specified repos will be scanned
7. Wait and refresh dashboard as above

---

### **Scenario 4: Dashboard Refresh Only**

**When:** Dashboard data is stale but scans are recent

**Steps:**
1. Go to **Actions** tab
2. Select **"2. Generate ORT Dashboard (Multi-Repo)"**
3. Click **Run workflow** → **Run workflow**
4. Dashboard updates in ~2 minutes with latest data

---

### **Scenario 5: API-Based Triggering**

**When:** Integration with external systems (CI/CD, monitoring)

**Trigger orchestrator:**
```bash
curl -X POST \
  -H "Authorization: token YOUR_PAT_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/YOUR_ORG/ort-management/actions/workflows/1-trigger-ort-analysis.yml/dispatches \
  -d '{"ref":"main"}'
```

**Trigger dashboard:**
```bash
curl -X POST \
  -H "Authorization: token YOUR_PAT_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/YOUR_ORG/ort-management/actions/workflows/2-generate-dashboard.yml/dispatches \
  -d '{"ref":"main"}'
```

---

## 🔥 Troubleshooting

### **Issue 1: "Configuration file not found"**

**Symptom:**
- Workflow fails with "config/repositories.json: No such file or directory"

**Solution:**
Verify config file exists and is committed:
```bash
# Check if file exists
ls config/repositories.json

# Validate JSON syntax
cat config/repositories.json | jq .

# Check git status
git status

# Add and commit if needed
git add config/repositories.json
git commit -m "Add repository configuration"
git push
```

### **Issue 2: "404 - Workflow not found"**

**Symptom:**
```
❌ Failed to trigger owner/repo: Not Found
```

**Solution:**
1. Verify target repo has ORT workflow:
   ```bash
   # Check if file exists
   https://github.com/owner/repo/blob/main/.github/workflows/action_ort_llm_workflow_deploy.yml
   ```

2. Update workflow name in `config/repositories.json`:
   ```json
   "workflow_config": {
     "ort_workflow_name": "your-actual-workflow-name.yml"
   }
   ```

### **Issue 3: "403 - Forbidden"**

**Symptom:**
```
❌ Failed to trigger owner/repo: Forbidden
```

**Solution:**
1. Check PAT token permissions:
   - Settings → Developer settings → PAT
   - Verify **Actions: Read and write** is enabled

2. Verify PAT token repository access:
   - Check target repos are included in token scope

3. Regenerate token if needed and update secret:
   - ort-management → Settings → Secrets → PAT_TOKEN

### **Issue 4: "Dashboard shows old data"**

**Symptom:**
- Dashboard not updating after scans

**Solutions:**
1. **Clear GitHub Pages cache:**
   ```
   Visit: https://yourorg.github.io/ort-management/?cache-bust=12345
   ```

2. **Manually trigger dashboard:**
   - Actions → "2. Generate ORT Dashboard" → Run workflow

3. **Check workflow logs:**
   - Actions → Latest dashboard run → Check for errors

### **Issue 5: "Rate limit exceeded"**

**Symptom:**
```
❌ API rate limit exceeded
```

**Solutions:**
1. **Reduce concurrency** (`1-trigger-ort-analysis.yml`, line 28):
   ```yaml
   max-parallel: 2  # Down from 3
   ```

2. **Increase delay between triggers** (line 81):
   ```yaml
   run: sleep 20  # Up from 10
   ```

3. **Space out schedules:**
   ```yaml
   # Orchestrator
   cron: '0 2 * * *'

   # Dashboard
   cron: '0 4 * * *'  # 2 hours later instead of 1
   ```

### **Issue 6: "GitHub Pages not deploying"**

**Symptom:**
- Workflow succeeds but dashboard URL is 404

**Solutions:**
1. **Enable GitHub Pages:**
   - Settings → Pages → Source: `gh-pages` branch

2. **Check deployment permissions:**
   - Settings → Actions → General → Workflow permissions
   - Enable "Read and write permissions"

3. **Wait 2-3 minutes:**
   - GitHub Pages can take time to propagate

4. **Check workflow output:**
   - Look for deployment URL in workflow summary

---

## 🚀 Advanced Features

### **Feature 1: Custom Dashboard Branding**

Edit `2-generate-dashboard.yml` around line 150:

```html
<h1>
  🏢 Your Company Name - ORT Dashboard
</h1>
<p class="subtitle">Custom subtitle here</p>
```

### **Feature 2: Slack Notifications**

Add to **END** of `1-trigger-ort-analysis.yml`:

```yaml
  - name: Notify Slack
    if: always()
    run: |
      curl -X POST ${{ secrets.SLACK_WEBHOOK_URL }} \
        -H 'Content-Type: application/json' \
        -d '{"text":"ORT scans triggered for all repositories"}'
```

Add to **END** of `2-generate-dashboard.yml`:

```yaml
  - name: Notify Slack with Dashboard Link
    if: always()
    run: |
      curl -X POST ${{ secrets.SLACK_WEBHOOK_URL }} \
        -H 'Content-Type: application/json' \
        -d '{"text":"📊 Dashboard updated: ${{ steps.deployment.outputs.page_url }}"}'
```

### **Feature 3: Email Notifications on Failures**

Add to orchestrator workflow:

```yaml
  - name: Email on Failure
    if: failure()
    uses: dawidd6/action-send-mail@v3
    with:
      server_address: smtp.gmail.com
      server_port: 465
      username: ${{ secrets.EMAIL_USERNAME }}
      password: ${{ secrets.EMAIL_PASSWORD }}
      subject: ORT Orchestrator Failed
      to: compliance@yourcompany.com
      from: github-actions@yourcompany.com
      body: Check failed workflows at ${{ github.server_url }}/${{ github.repository }}/actions
```

### **Feature 4: Conditional Execution**

Only run on weekdays:

```yaml
# Add to orchestrator, before trigger step
- name: Check if weekday
  id: weekday
  run: |
    DAY=$(date +%u)
    if [ $DAY -le 5 ]; then
      echo "run=true" >> $GITHUB_OUTPUT
    else
      echo "run=false" >> $GITHUB_OUTPUT
    fi

- name: Trigger ORT workflow
  if: steps.weekday.outputs.run == 'true'
  uses: actions/github-script@v7
  # ... rest of config
```

### **Feature 5: Multi-Environment Support**

Trigger different branches for different environments:

```yaml
# Add to workflow inputs
workflow_dispatch:
  inputs:
    environment:
      description: 'Target environment'
      required: false
      type: choice
      options:
        - development
        - staging
        - production

# Use in trigger
ref: ${{ inputs.environment || 'main' }}
```

---

## 📊 Best Practices

### **✅ DO**

1. **Validate JSON after editing** `config/repositories.json` (use `jq .`)
2. **Use descriptive commit messages** when adding/removing repos
3. **Test with 1-2 repos** before scaling to 10+
4. **Monitor API rate limits** in PAT token settings
5. **Schedule orchestrator 1-2 hours before dashboard**
6. **Document any deviations** from default configuration
7. **Set PAT token expiration reminders** (90 days)
8. **Use version control** for config file changes

### **❌ DON'T**

1. **Don't run dashboard immediately after orchestrator** (scans need time)
2. **Don't use overly aggressive concurrency** (max-parallel: 10+)
3. **Don't skip JSON validation** after editing config file
4. **Don't hardcode secrets** in workflow or config files
5. **Don't disable fail-safe mode** (fail-fast: true)
6. **Don't ignore rate limit errors** (they indicate misconfiguration)
7. **Don't add comments in JSON** (use commit messages instead)

---

## 📚 Related Documentation

- [Individual Repository ORT Workflow](../README.md)
- [Policy Configuration Guide](../docs/POLICY_GUIDE.md)
- [Deployment Guide](../DEPLOYMENT_GUIDE.md)
- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

---

## 🆘 Getting Help

**Quick Checklist:**
- [ ] PAT token has correct permissions (Actions: Read and write)
- [ ] PAT token has access to all target repositories
- [ ] Target repos have ORT workflows with correct names
- [ ] `config/repositories.json` exists and has valid JSON syntax
- [ ] Config file is committed and pushed to repository
- [ ] GitHub Pages is enabled on `gh-pages` branch
- [ ] Workflows are enabled (not disabled by GitHub)

**Common Error Patterns:**
- `404` → Workflow file or repository not found
- `403` → Insufficient PAT permissions
- `422` → Invalid workflow inputs
- `429` → API rate limit exceeded

**Still stuck?**
- Check [GitHub Actions status page](https://www.githubstatus.com/)
- Review workflow run logs in Actions tab
- Test with single repository first
- Verify PAT token hasn't expired

---

## ✅ Quick Verification Checklist

After deployment, verify:

- [ ] **Orchestrator runs successfully**
  - Actions tab shows green checkmark
  - All target repos show triggered workflows

- [ ] **Dashboard deploys successfully**
  - Actions tab shows green checkmark
  - Deployment URL is accessible

- [ ] **Dashboard shows correct data**
  - All repositories listed
  - Status badges show correctly
  - Links to reports work

- [ ] **Scheduled execution works**
  - Wait for next scheduled run (or test with manual trigger)
  - Both workflows execute in sequence

---

## 🎉 You're All Set!

Your unified multi-repository ORT management system is now configured with:

- ✅ Automated orchestration of ORT scans
- ✅ Beautiful centralized dashboard
- ✅ Single repository to maintain
- ✅ Synchronized configuration
- ✅ Flexible manual and automatic execution
- ✅ GitHub Pages deployment

**Time invested:** ~30 minutes
**Repositories managed:** Unlimited
**Compliance visibility:** 24/7
**Manual work saved:** Hours per week

---

**Made with ❤️ for DevOps and Compliance teams**

*Last Updated: 2025-01-27*
