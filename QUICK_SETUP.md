# Quick Setup Guide - Multi-Repo ORT Management (Unified)

> Get your multi-repository ORT monitoring up and running in 20 minutes

---

## ⚡ Prerequisites

- [ ] GitHub account with repository creation permissions
- [ ] At least 2 repositories with ORT workflows to monitor
- [ ] Ability to create Personal Access Tokens (PAT)

---

## 🚀 Step-by-Step Setup (20 minutes)

### 1️⃣ Create Repository (2 minutes)

```bash
# On GitHub:
# 1. Click "New Repository"
# 2. Name: "ort-management" (or your preferred name)
# 3. Visibility: Public or Private (your choice)
# 4. ✅ Initialize with README
# 5. Click "Create repository"
```

---

### 2️⃣ Copy Workflow Files (3 minutes)

```bash
# Clone the new repository
git clone https://github.com/YOUR_ORG/ort-management.git
cd ort-management

# Create workflow directory
mkdir -p .github/workflows

# Copy both workflow files from this directory
# - 1-trigger-ort-analysis.yml
# - 2-generate-dashboard.yml
# to .github/workflows/
```

**Expected structure:**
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

---

### 3️⃣ Configure Repository Lists (2 minutes)

**✨ NEW: Single Configuration File!**

Edit **ONE file only:** `config/repositories.json`

```json
{
  "repositories": [
    "YOUR_ORG/repo1",
    "YOUR_ORG/repo2",
    "YOUR_ORG/repo3"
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

**Validate JSON syntax:**
```bash
cat config/repositories.json | jq .
```

**That's it!** Both workflows automatically read from this file.

📖 **See [CONFIG_GUIDE.md](CONFIG_GUIDE.md) for detailed options.**

---

### 4️⃣ Create PAT Token (5 minutes)

1. **Go to:** https://github.com/settings/tokens?type=beta
2. **Click:** "Generate new token"
3. **Configure:**
   - **Name:** `ort-management-access`
   - **Expiration:** 90 days
   - **Repository access:**
     - Option A: All repositories (easiest)
     - Option B: Select specific repos (more secure)
   - **Permissions:**
     - ✅ **Actions:** Read and write
     - ✅ **Contents:** Read-only
     - ✅ **Metadata:** Read-only
4. **Click:** "Generate token"
5. **Copy token immediately** (you won't see it again!)

---

### 5️⃣ Add Token to Repository (2 minutes)

1. **Go to:** `https://github.com/YOUR_ORG/ort-management/settings/secrets/actions`
2. **Click:** "New repository secret"
3. **Name:** `PAT_TOKEN` (exactly this name!)
4. **Value:** Paste your token from step 4
5. **Click:** "Add secret"

---

### 6️⃣ Enable GitHub Pages (2 minutes)

1. **Go to:** `https://github.com/YOUR_ORG/ort-management/settings/pages`
2. **Source:** Deploy from a branch
3. **Branch:** `gh-pages` (select from dropdown)
   - If `gh-pages` doesn't exist yet, it will be created on first workflow run
4. **Folder:** `/ (root)`
5. **Click:** "Save"

---

### 7️⃣ Commit and Push (1 minute)

```bash
# Add workflow files
git add .github/workflows/

# Commit
git commit -m "Setup multi-repo ORT management

- Add orchestrator workflow (triggers ORT scans)
- Add dashboard workflow (collects and displays results)
- Configure for repos: repo1, repo2, repo3"

# Push
git push origin main
```

---

### 8️⃣ Test Orchestrator (2 minutes)

1. **Go to:** `https://github.com/YOUR_ORG/ort-management/actions`
2. **Select:** "1. Trigger ORT Analysis (Multi-Repo)"
3. **Click:** "Run workflow" button (top right)
4. **Leave input empty** (to trigger all repos)
5. **Click:** "Run workflow" (green button)

**Watch the logs:**
- Should see: "✅ Successfully triggered for owner/repo"
- For each repository in your list

**If you see errors:**
- `404` → Check workflow file name in target repos
- `403` → Check PAT token permissions

---

### 9️⃣ Wait for ORT Scans (15-30 minutes)

The orchestrator triggered ORT workflows in your target repositories.

**Check progress:**
1. Go to each target repository
2. Click **Actions** tab
3. You should see a new workflow run starting

**Wait for:**
- All ORT workflows to complete
- Usually takes 15-30 minutes depending on project size

---

### 🔟 Test Dashboard (2 minutes)

1. **Go to:** `https://github.com/YOUR_ORG/ort-management/actions`
2. **Select:** "2. Generate ORT Dashboard (Multi-Repo)"
3. **Click:** "Run workflow" → "Run workflow"
4. **Wait:** ~2 minutes for completion

**Check deployment:**
1. Click on the completed workflow run
2. Look for "Deploy to GitHub Pages" step
3. Copy the deployment URL

**Visit dashboard:**
```
https://YOUR_ORG.github.io/ort-management/
```

---

## ✅ Verification Checklist

After setup, verify:

- [ ] **Orchestrator workflow exists and runs**
  - Actions tab shows "1. Trigger ORT Analysis"
  - Manual trigger succeeds
  - Logs show "✅ Successfully triggered" for all repos

- [ ] **Target repositories show triggered workflows**
  - Each repo's Actions tab shows new ORT run
  - Triggered by PAT token (not manual)

- [ ] **Dashboard workflow exists and runs**
  - Actions tab shows "2. Generate ORT Dashboard"
  - Manual trigger succeeds
  - Deployment step completes

- [ ] **Dashboard is accessible**
  - URL: `https://YOUR_ORG.github.io/ort-management/`
  - Shows all your repositories
  - Status badges display correctly
  - Links to reports work

- [ ] **Scheduled execution is configured**
  - Orchestrator runs at 2 AM UTC daily
  - Dashboard runs at 3 AM UTC daily

---

## 🎯 What You've Accomplished

You now have:
- ✅ **Automated orchestration** triggering ORT scans daily
- ✅ **Centralized dashboard** showing compliance status
- ✅ **Single repository** managing everything
- ✅ **Manual trigger capability** for on-demand scans
- ✅ **Beautiful web interface** for stakeholders

---

## 📅 Next Steps

### Immediate (Today)
1. ✅ Share dashboard URL with team
2. ✅ Bookmark dashboard for daily checks
3. ✅ Document PAT token expiration date (90 days)

### This Week
1. Monitor first few automated runs (2 AM / 3 AM UTC)
2. Verify scheduled execution works correctly
3. Add any additional repositories to monitor

### This Month
1. Set calendar reminder for PAT token renewal (75 days)
2. Review and adjust schedules if needed
3. Configure notifications (Slack/email) if desired

---

## 🔥 Common First-Run Issues

### Issue: "404 - Workflow not found"

**Cause:** Target repo doesn't have ORT workflow or wrong name

**Fix:**
```yaml
# Edit 1-trigger-ort-analysis.yml, line 59
workflow_id: 'action_ort_llm_workflow_deploy.yml'
# Change to match your actual workflow filename
```

---

### Issue: "403 - Forbidden"

**Cause:** PAT token missing permissions

**Fix:**
1. Go to: https://github.com/settings/tokens
2. Edit your token
3. Enable "Actions: Read and write"
4. Save
5. Update secret in ort-management repo

---

### Issue: "Invalid JSON syntax"

**Cause:** Syntax error in config/repositories.json

**Fix:**
```bash
# Validate JSON:
cat config/repositories.json | jq .

# Common errors:
# - Missing comma between items
# - Trailing comma after last item
# - Unquoted strings
# - Comments (JSON doesn't support //)
```

---

### Issue: "Dashboard shows 404"

**Cause:** GitHub Pages not enabled or still deploying

**Fix:**
1. Settings → Pages → Enable if needed
2. Wait 2-3 minutes after workflow completes
3. Try: `https://YOUR_ORG.github.io/ort-management/?v=2`

---

## 🆘 Need Help?

**Documentation:**
- [Full README](README.md) - Complete guide
- [Troubleshooting](README.md#troubleshooting) - Common issues

**Check These First:**
1. PAT token permissions (Actions: Read and write)
2. PAT token hasn't expired (90 days)
3. Target repos have ORT workflows
4. Repository lists match in all 3 locations
5. GitHub Pages is enabled

**Still Stuck?**
- Check workflow logs in Actions tab
- Verify target repo workflows exist
- Test with single repository first

---

## 🎉 Success!

You've successfully deployed a unified multi-repository ORT management system!

**Dashboard URL:** `https://YOUR_ORG.github.io/ort-management/`

**Time invested:** 20 minutes
**Future time saved:** Hours per week
**Compliance visibility:** 24/7

---

**Made with ❤️ for busy DevOps teams**

*Last Updated: 2025-01-27*
