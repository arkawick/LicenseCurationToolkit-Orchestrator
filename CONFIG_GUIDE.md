# Configuration Guide - Single Source of Truth

## 🎯 Overview

**You now only need to edit ONE file to configure everything!**

All repository lists and settings are centralized in:
```
config/repositories.json
```

Both workflows (orchestrator and dashboard) read from this single configuration file.

---

## 📝 Configuration File Structure

```json
{
  "repositories": [
    "owner/repo1",
    "owner/repo2",
    "owner/repo3"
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

---

## ⚙️ Configuration Options

### **1. Repository List**

```json
"repositories": [
  "arkawick/scipy",
  "arkawick/numpy",
  "arkawick/pandas"
]
```

**Format:** Always use `owner/repository` format

**To add a repository:**
```json
"repositories": [
  "arkawick/scipy",
  "arkawick/numpy",
  "arkawick/pandas",
  + "arkawick/matplotlib"  // ← Add here
]
```

**To remove a repository:**
```json
"repositories": [
  "arkawick/scipy",
  - "arkawick/numpy",  // ← Remove this line (or comment out)
  "arkawick/pandas"
]
```

---

### **2. Workflow Configuration**

```json
"workflow_config": {
  "ort_workflow_name": "action_ort_llm_workflow_deploy.yml",
  "target_branch": "main",
  "max_parallel": 3,
  "trigger_delay_seconds": 10
}
```

| Field | Description | Default | Examples |
|-------|-------------|---------|----------|
| `ort_workflow_name` | ORT workflow filename in target repos | `action_ort_llm_workflow_deploy.yml` | `ort-scan.yml`, `compliance.yml` |
| `target_branch` | Branch to trigger workflow on | `main` | `master`, `develop`, `production` |
| `max_parallel` | Max concurrent repo triggers | `3` | `1` (slow), `5` (fast), `10` (very fast) |
| `trigger_delay_seconds` | Delay between triggers | `10` | `15`, `20` (safer for rate limits) |

---

### **3. Dashboard Configuration**

```json
"dashboard_config": {
  "page_title": "Multi-Repository ORT Dashboard",
  "organization_name": "Your Organization"
}
```

| Field | Description | Default | Example |
|-------|-------------|---------|---------|
| `page_title` | Dashboard page title | `Multi-Repository ORT Dashboard` | `Acme Corp License Compliance` |
| `organization_name` | Organization name shown in dashboard | `Your Organization` | `Acme Corporation` |

---

## 🚀 Quick Configuration Examples

### **Example 1: Small Team (3 repos)**

```json
{
  "repositories": [
    "mycompany/frontend",
    "mycompany/backend",
    "mycompany/mobile-app"
  ],
  "workflow_config": {
    "ort_workflow_name": "action_ort_llm_workflow_deploy.yml",
    "target_branch": "main",
    "max_parallel": 3,
    "trigger_delay_seconds": 10
  },
  "dashboard_config": {
    "page_title": "MyCompany ORT Dashboard",
    "organization_name": "MyCompany Inc."
  }
}
```

---

### **Example 2: Medium Team (10 repos)**

```json
{
  "repositories": [
    "techcorp/auth-service",
    "techcorp/api-gateway",
    "techcorp/user-service",
    "techcorp/payment-service",
    "techcorp/notification-service",
    "techcorp/analytics-service",
    "techcorp/web-app",
    "techcorp/mobile-ios",
    "techcorp/mobile-android",
    "techcorp/admin-panel"
  ],
  "workflow_config": {
    "ort_workflow_name": "action_ort_llm_workflow_deploy.yml",
    "target_branch": "main",
    "max_parallel": 5,
    "trigger_delay_seconds": 15
  },
  "dashboard_config": {
    "page_title": "TechCorp License Compliance Dashboard",
    "organization_name": "TechCorp LLC"
  }
}
```

---

### **Example 3: Enterprise (20+ repos)**

```json
{
  "repositories": [
    "bigcorp/api-core",
    "bigcorp/auth-server",
    "bigcorp/data-pipeline",
    // ... 17 more repos
  ],
  "workflow_config": {
    "ort_workflow_name": "compliance-scan.yml",
    "target_branch": "production",
    "max_parallel": 3,
    "trigger_delay_seconds": 20
  },
  "dashboard_config": {
    "page_title": "BigCorp Enterprise Compliance Dashboard",
    "organization_name": "BigCorp International"
  }
}
```

---

## ✅ Validation

After editing `config/repositories.json`, validate the JSON syntax:

```bash
# Validate JSON syntax
cat config/repositories.json | jq .

# If valid, you'll see formatted JSON output
# If invalid, you'll see an error message
```

**Common JSON errors:**
- ❌ Missing comma between items
- ❌ Trailing comma after last item
- ❌ Quotes not properly closed
- ❌ Comments (JSON doesn't support comments)

---

## 🔄 Making Changes

### **Adding a New Repository**

1. **Edit** `config/repositories.json`
   ```json
   "repositories": [
     "owner/repo1",
     "owner/repo2",
     + "owner/new-repo"  // Add this line
   ]
   ```

2. **Validate** JSON syntax
   ```bash
   cat config/repositories.json | jq .
   ```

3. **Commit and push**
   ```bash
   git add config/repositories.json
   git commit -m "Add new-repo to ORT monitoring"
   git push
   ```

4. **Next scheduled run** will include the new repo automatically

---

### **Changing Workflow Settings**

1. **Edit** `config/repositories.json`
   ```json
   "workflow_config": {
     "ort_workflow_name": "action_ort_llm_workflow_deploy.yml",
     "target_branch": "main",
     - "max_parallel": 3,
     + "max_parallel": 5,  // Increase concurrency
     "trigger_delay_seconds": 10
   }
   ```

2. **Commit and push**
   ```bash
   git add config/repositories.json
   git commit -m "Increase max_parallel to 5 for faster execution"
   git push
   ```

3. **Next run** will use new settings

---

### **Updating Dashboard Branding**

1. **Edit** `config/repositories.json`
   ```json
   "dashboard_config": {
     - "page_title": "Multi-Repository ORT Dashboard",
     + "page_title": "Acme Corp Compliance Dashboard",
     - "organization_name": "Your Organization"
     + "organization_name": "Acme Corporation"
   }
   ```

2. **Commit and push**

3. **Manually trigger dashboard** to see changes immediately:
   - Actions → "2. Generate ORT Dashboard" → Run workflow

---

## 🔍 How It Works

### **Workflow Flow**

```
1. Workflow starts
   ↓
2. Checks out repository (includes config/)
   ↓
3. Reads config/repositories.json
   ↓
4. Parses JSON using jq
   ↓
5. Uses values for:
   - Matrix strategy (parallel execution)
   - API calls (trigger workflows)
   - Dashboard generation
   ↓
6. Executes workflow with config values
```

### **What Changed from Original Design**

**Before (3 locations):**
```yaml
# Location 1: Orchestrator matrix
matrix:
  repository:
    - owner/repo1
    - owner/repo2

# Location 2: Orchestrator summary
repos=(
  "owner/repo1"
  "owner/repo2"
)

# Location 3: Dashboard collection
const repos = [
  'owner/repo1',
  'owner/repo2'
];
```

**After (1 location):**
```json
// config/repositories.json
{
  "repositories": [
    "owner/repo1",
    "owner/repo2"
  ]
}
```

All three workflows now read from this single file!

---

## 📊 Best Practices

### **✅ DO**

1. **Validate JSON** after every edit
   ```bash
   jq . config/repositories.json
   ```

2. **Use version control**
   - Commit after every change
   - Use descriptive commit messages
   - Track who changed what and when

3. **Test with small changes first**
   - Add 1-2 repos at a time
   - Adjust settings incrementally
   - Verify before scaling up

4. **Keep repository list organized**
   - Alphabetical order
   - Group by team/product if many repos
   - Use consistent formatting

5. **Document major changes**
   - Add comments in commit messages
   - Update team documentation
   - Notify stakeholders

### **❌ DON'T**

1. **Don't add comments in JSON**
   ```json
   // ❌ WRONG - JSON doesn't support comments
   "repositories": [
     "owner/repo1",  // Main app
     "owner/repo2"   // API server
   ]
   ```

2. **Don't use trailing commas**
   ```json
   "repositories": [
     "owner/repo1",
     "owner/repo2",  // ❌ WRONG - trailing comma
   ]
   ```

3. **Don't use single quotes**
   ```json
   'repositories': [  // ❌ WRONG - use double quotes
     'owner/repo1'    // ❌ WRONG
   ]
   ```

4. **Don't skip validation**
   - Always validate before committing
   - Invalid JSON breaks both workflows

5. **Don't change multiple settings at once**
   - Change one thing at a time
   - Test and verify
   - Then change the next thing

---

## 🛠️ Troubleshooting

### **Issue: "jq: error parsing JSON"**

**Cause:** Invalid JSON syntax

**Fix:**
1. Check for missing commas
2. Check for trailing commas
3. Verify all quotes are closed
4. Use online JSON validator: https://jsonlint.com/

---

### **Issue: "Repository not found in config"**

**Cause:** Config file not committed or pushed

**Fix:**
```bash
# Verify file exists
ls config/repositories.json

# Check git status
git status

# Add and commit if needed
git add config/repositories.json
git commit -m "Update repository configuration"
git push
```

---

### **Issue: "Workflow still using old values"**

**Cause:** Cached workflow run or config not updated

**Fix:**
1. Verify config file has latest changes:
   ```bash
   cat config/repositories.json
   ```

2. Check the workflow run logs:
   - Look for "Load repository configuration" step
   - Verify it shows your new values

3. Manually trigger new run:
   - Actions → Select workflow → Run workflow

---

## 📚 Related Documentation

- [README.md](README.md) - Complete setup guide
- [QUICK_SETUP.md](QUICK_SETUP.md) - Fast track setup
- [CONFIGURATION_TEMPLATE.md](CONFIGURATION_TEMPLATE.md) - Planning template (now optional!)

---

## 🎉 Benefits of Single Config

| Aspect | Before (3 locations) | After (1 location) |
|--------|---------------------|-------------------|
| **Maintenance** | Update 3 places | Update 1 place ✅ |
| **Sync risk** | High (easy to forget) | None ✅ |
| **Validation** | Manual verification | Automatic (JSON) ✅ |
| **Version control** | Multiple files | Single file ✅ |
| **Testing** | Hard to verify sync | Easy (just edit one file) ✅ |
| **Onboarding** | Complex to explain | Simple to understand ✅ |

---

**That's it! Edit one file, commit, push, and you're done.** 🚀

*Last Updated: 2025-01-27*
