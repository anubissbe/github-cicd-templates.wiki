# 🔄 Migration Guide

## Migration Scenarios

### Scenario 1: From Failing Universal CI/CD

If you're using the original Universal CI/CD Pipeline that's failing with startup errors:

**Step 1: Backup existing workflow**
```bash
# Create backup
cp .github/workflows/universal-cicd.yml .github/workflows/universal-cicd.yml.backup

# Or rename it
mv .github/workflows/universal-cicd.yml .github/workflows/universal-cicd.old
```

**Step 2: Replace with optimized version**
```bash
# Download optimized template
curl -o .github/workflows/universal-cicd.yml \
  https://raw.githubusercontent.com/anubissbe/github-cicd-templates/main/.github/workflows/universal-pipeline-optimized.yml
```

**Step 3: Commit and test**
```bash
git add .github/workflows/universal-cicd.yml
git commit -m "ci: migrate to optimized pipeline to fix startup failures"
git push
```

### Scenario 2: From Custom Workflows

If you have custom CI/CD workflows:

**Step 1: Analyze current setup**
```bash
# List all workflows
ls -la .github/workflows/

# Check job count
grep -c "^ *[a-zA-Z_-]*:$" .github/workflows/*.yml

# If > 7 jobs, you need optimization
```

**Step 2: Map to optimized structure**

| Your Jobs | Map To | Notes |
|-----------|---------|-------|
| checkout, setup | `setup` | Combine initialization |
| lint, format, analyze | `quality-security` | Combine analysis |
| test, test-unit, test-integration | `testing` | Combine testing |
| compile, build, package | `build` | Keep as is |
| docker-build, containerize | `docker` | Conditional |
| deploy, release | `deploy` | Main branch only |
| *(add cleanup)* | `cleanup` | **Required!** |

**Step 3: Gradual migration**
```yaml
# Start with hybrid approach
name: Migration Phase
on: push
jobs:
  # Use optimized template for core
  include:
    uses: anubissbe/github-cicd-templates/.github/workflows/universal-pipeline-optimized.yml@main
  
  # Keep custom job temporarily
  custom-analysis:
    needs: [include]
    runs-on: [self-hosted, linux, docker]
    steps:
      - run: echo "Custom logic here"
```

### Scenario 3: From No CI/CD

Starting fresh with no existing pipeline:

**Step 1: Create structure**
```bash
mkdir -p .github/workflows
```

**Step 2: Add optimized pipeline**
```bash
curl -o .github/workflows/ci.yml \
  https://raw.githubusercontent.com/anubissbe/github-cicd-templates/main/.github/workflows/universal-pipeline-optimized.yml
```

**Step 3: Configure project**
```bash
# Add test script to package.json
npm pkg set scripts.test="jest"

# Or for Python
echo "pytest" >> requirements.txt
```

## Pre-Migration Checklist

- [ ] **Backup existing workflows**
- [ ] **Document custom steps** that need preservation
- [ ] **Check runner labels** match: `[self-hosted, linux, docker]`
- [ ] **Verify Docker** is installed on runners
- [ ] **Configure secrets** (CODECOV_TOKEN, SONAR_TOKEN)
- [ ] **Test on branch** before affecting main

## Migration Patterns

### Pattern 1: Big Bang Migration

**When to use:** Pipelines are completely broken

```bash
# Remove all old workflows
rm .github/workflows/*.yml

# Add optimized pipeline
curl -o .github/workflows/ci.yml [template-url]

# Force push
git add -A
git commit -m "ci: complete pipeline replacement"
git push
```

### Pattern 2: Gradual Migration

**When to use:** Some workflows still working

```bash
# Phase 1: Add optimized for new branches
cp universal-pipeline-optimized.yml .github/workflows/ci-new.yml
# Edit to run only on feature branches

# Phase 2: Test thoroughly
# Create feature branch and verify

# Phase 3: Replace main pipeline
mv ci-new.yml ci.yml
rm old-ci.yml
```

### Pattern 3: Side-by-Side Testing

**When to use:** Need to compare performance

```yaml
# In .github/workflows/comparison.yml
name: Pipeline Comparison
on: push

jobs:
  old-pipeline:
    uses: ./.github/workflows/old-ci.yml
    
  new-pipeline:
    uses: ./.github/workflows/optimized-ci.yml
    
  compare:
    needs: [old-pipeline, new-pipeline]
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Old: ${{ needs.old-pipeline.result }}"
          echo "New: ${{ needs.new-pipeline.result }}"
```

## Configuration Mapping

### Secrets Migration

| Old Secret Name | New Secret Name | Action |
|-----------------|-----------------|--------|
| CI_TOKEN | GITHUB_TOKEN | Built-in, no action |
| CODECOV | CODECOV_TOKEN | Rename |
| SONAR | SONAR_TOKEN | Rename |
| NPM_AUTH | NPM_TOKEN | Rename |
| PYPI_PASS | PYPI_API_TOKEN | Rename & update |

### Environment Variables

```yaml
# Old format
env:
  NODE_ENV: production
  DEBUG: false

# New format (in jobs that need it)
jobs:
  testing:
    env:
      NODE_ENV: test  # Job-specific
```

### Runner Labels

```yaml
# Old
runs-on: self-hosted

# New (must be specific)
runs-on: [self-hosted, linux, docker]
```

## Post-Migration Verification

### 1. Check Execution

```bash
# Watch the first run
gh run watch

# Check status
gh run list --limit 1
```

**Success indicators:**
- Status: NOT "startup_failure"
- Duration: > 1 minute
- Jobs: Actually executing

### 2. Verify Features

- [ ] Tests running correctly
- [ ] Coverage uploading
- [ ] Docker building (if applicable)
- [ ] Deployment working (main branch)
- [ ] Cleanup executing

### 3. Performance Check

```bash
# Compare execution times
gh run list --workflow=ci.yml --json databaseId,duration \
  | jq '.[] | {id: .databaseId, minutes: (.duration/60)}'
```

## Rollback Plan

If migration fails:

```bash
# Quick rollback
mv .github/workflows/ci.yml.backup .github/workflows/ci.yml
git add .github/workflows/ci.yml
git commit -m "ci: rollback to previous pipeline"
git push

# Investigate issues
gh run view --log
```

## Common Migration Issues

### Issue: "No such file or directory"

**Cause:** Paths changed between workflows

**Fix:**
```yaml
# Use checkout first
- uses: actions/checkout@v4
- run: ls -la  # Verify structure
```

### Issue: "Secret not found"

**Cause:** Secret names changed

**Fix:**
1. Check repository settings
2. Add missing secrets
3. Or update workflow to use correct names

### Issue: "Container conflicts"

**Cause:** Old containers still running

**Fix:**
```bash
# On runner
docker stop $(docker ps -aq)
docker system prune -af
```

## Migration Timeline

**Typical migration timeline:**

| Day | Task |
|-----|------|
| Day 1 | Backup, download template, test on feature branch |
| Day 2 | Configure secrets, adjust for project needs |
| Day 3 | Deploy to main branch, monitor execution |
| Day 4 | Fine-tune performance, add customizations |
| Day 5 | Document changes, train team |

## Success Stories

### Case 1: JarvisAI Project
- **Before:** 100% startup failures
- **After:** Successful execution in 25 minutes
- **Migration time:** 1 hour

### Case 2: 20+ Repository Organization
- **Before:** Complete CI/CD outage
- **After:** All pipelines running
- **Migration time:** 1 day for all repos

## Next Steps

After successful migration:

1. [Configure for optimal performance](Configuration)
2. [Set up monitoring](Monitoring)
3. [Add advanced features](Performance-Tuning)
4. [Train your team](Best-Practices)

---

**Need help?** Post in [Discussions](https://github.com/anubissbe/github-cicd-templates/discussions) with your migration scenario.