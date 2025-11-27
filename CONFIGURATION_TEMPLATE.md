# Configuration Template

> Fill out this template before editing workflow files to ensure consistency

---

## 📝 Your Configuration

### Basic Information

| Field | Your Value | Example |
|-------|------------|---------|
| **GitHub Organization/User** | `_______________` | `arkawick` |
| **Management Repo Name** | `_______________` | `ort-management` |
| **PAT Token Name** | `_______________` | `ort-management-access` |

---

### Target Repositories

List all repositories you want to monitor (owner/repo format):

```
1. _______________/_______________
2. _______________/_______________
3. _______________/_______________
4. _______________/_______________
5. _______________/_______________
6. _______________/_______________
7. _______________/_______________
8. _______________/_______________
```

**Example:**
```
1. arkawick/scipy
2. arkawick/numpy
3. arkawick/pandas
```

---

### ORT Workflow Configuration

| Field | Your Value | Default |
|-------|------------|---------|
| **ORT Workflow Filename** | `_______________` | `action_ort_llm_workflow_deploy.yml` |
| **Target Branch** | `_______________` | `main` |

---

### Schedule Configuration

| Workflow | Time (UTC) | Your Value | Default |
|----------|------------|------------|---------|
| **Orchestrator** | `___ : ___` | | `02:00` |
| **Dashboard** | `___ : ___` | | `03:00` |

**Important:** Dashboard must run at least 1 hour after orchestrator!

---

### Execution Settings

| Setting | Your Value | Default | Notes |
|---------|------------|---------|-------|
| **Max Parallel Repos** | `___` | `3` | How many repos to trigger simultaneously |
| **Delay Between Triggers** | `___ sec` | `10` | Delay to avoid rate limiting |

---

## 📋 Configuration Checklist

Before editing workflow files:

- [ ] Filled out all fields above
- [ ] Listed at least 2 target repositories
- [ ] Verified ORT workflow filename in target repos
- [ ] Confirmed target branch name (main vs master)
- [ ] Set dashboard time at least 1 hour after orchestrator
- [ ] Chosen appropriate max-parallel value

---

## 🔧 Apply Configuration

Use the values above to edit these locations:

### File: `.github/workflows/1-trigger-ort-analysis.yml`

**Line 6:** Schedule
```yaml
cron: '0 HH * * *'  # Replace HH with your orchestrator hour
```

**Lines 19-22:** Matrix repositories
```yaml
matrix:
  repository:
    - ORG/REPO1
    - ORG/REPO2
    - ORG/REPO3
    # ... add all your repos
```

**Line 28:** Concurrency
```yaml
max-parallel: N  # Your max parallel value
```

**Line 59:** Workflow filename
```yaml
workflow_id: 'YOUR_WORKFLOW_NAME.yml'
```

**Line 60:** Target branch
```yaml
ref: 'YOUR_BRANCH'
```

**Line 81:** Delay
```yaml
run: sleep NN  # Your delay value
```

**Lines 98-101:** Summary repos
```bash
repos=(
  "ORG/REPO1"
  "ORG/REPO2"
  "ORG/REPO3"
  # ... add all your repos
)
```

---

### File: `.github/workflows/2-generate-dashboard.yml`

**Line 6:** Schedule
```yaml
cron: '0 HH * * *'  # Replace HH with your dashboard hour
```

**Lines 35-38:** Dashboard repos
```javascript
const repos = [
  'ORG/REPO1',
  'ORG/REPO2',
  'ORG/REPO3'
  // ... add all your repos
];
```

---

## ✅ Validation

After editing, verify:

```bash
# Count repositories in each location
echo "Orchestrator matrix:"
grep -A 20 "matrix:" .github/workflows/1-trigger-ort-analysis.yml | grep "-" | wc -l

echo "Orchestrator summary:"
grep -A 20 "repos=(" .github/workflows/1-trigger-ort-analysis.yml | grep "\"" | wc -l

echo "Dashboard:"
grep -A 20 "const repos" .github/workflows/2-generate-dashboard.yml | grep "'" | wc -l
```

All three counts should be the same!

---

## 📦 Configuration Examples

### Example 1: Small Team (3 repos)

```
Organization: mycompany
Repos:
  - mycompany/frontend
  - mycompany/backend
  - mycompany/mobile

Schedule:
  - Orchestrator: 02:00 UTC
  - Dashboard: 03:00 UTC

Settings:
  - Max parallel: 3 (all at once)
  - Delay: 10 seconds
  - Workflow: ort-analysis.yml
  - Branch: main
```

---

### Example 2: Medium Team (10 repos)

```
Organization: techcorp
Repos:
  - techcorp/auth-service
  - techcorp/api-gateway
  - techcorp/user-service
  - techcorp/payment-service
  - techcorp/notification-service
  - techcorp/analytics-service
  - techcorp/web-app
  - techcorp/mobile-ios
  - techcorp/mobile-android
  - techcorp/admin-panel

Schedule:
  - Orchestrator: 01:00 UTC (earlier start)
  - Dashboard: 03:00 UTC (2 hours later)

Settings:
  - Max parallel: 5 (faster)
  - Delay: 15 seconds (safer)
  - Workflow: action_ort_llm_workflow_deploy.yml
  - Branch: main
```

---

### Example 3: Large Enterprise (20+ repos)

```
Organization: bigcorp
Repos:
  - [20+ repositories listed]

Schedule:
  - Orchestrator: 00:00 UTC (midnight)
  - Dashboard: 04:00 UTC (4 hours later for safety)

Settings:
  - Max parallel: 3 (conservative for rate limits)
  - Delay: 20 seconds (extra safe)
  - Workflow: compliance-scan.yml
  - Branch: production
```

---

## 🎯 Best Practices

### Repository Lists
- ✅ Use consistent formatting (`owner/repo`)
- ✅ Keep alphabetical order (easier to maintain)
- ✅ Comment out repos temporarily instead of deleting
- ❌ Don't mix formats (e.g., full URLs)

### Scheduling
- ✅ Run orchestrator during low-activity hours
- ✅ Allow 1-2 hours between orchestrator and dashboard
- ✅ Consider timezone of your team
- ❌ Don't run dashboard immediately after orchestrator

### Concurrency
- ✅ Start conservative (max-parallel: 3)
- ✅ Increase gradually if no rate limit errors
- ✅ Monitor API usage in GitHub settings
- ❌ Don't exceed max-parallel: 10 unless necessary

---

## 🔄 Updating Configuration

When adding new repositories:

1. **Update this template first**
2. **Apply to all 3 locations in workflows**
3. **Commit with clear message:**
   ```bash
   git commit -m "Add new-repo to ORT monitoring"
   ```
4. **Verify in next scheduled run**

When removing repositories:

1. **Comment out instead of delete (for history):**
   ```yaml
   # - oldorg/deprecated-repo  # Removed 2025-01-27
   ```
2. **Update all 3 locations**
3. **Commit with reason:**
   ```bash
   git commit -m "Remove deprecated-repo from monitoring (archived)"
   ```

---

## 📅 Maintenance Schedule

### Weekly
- [ ] Check dashboard for any failed scans
- [ ] Review workflow run logs for errors

### Monthly
- [ ] Verify repository list is current
- [ ] Check PAT token expiration date
- [ ] Review and optimize schedules if needed

### Quarterly
- [ ] Renew PAT token (90-day expiration)
- [ ] Review and update repository list
- [ ] Audit access permissions

---

**Template Version:** 1.0
**Last Updated:** 2025-01-27
