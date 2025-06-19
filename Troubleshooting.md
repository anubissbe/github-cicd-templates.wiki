# 🔧 Troubleshooting Guide

## Quick Diagnosis

### Symptoms Checker

| Symptom | Duration | Status | Likely Cause | Solution |
|---------|----------|--------|--------------|----------|
| Immediate failure | 1 second | `startup_failure` | Wrong template | Use optimized template |
| Queued forever | Hours | `queued` | Runner offline/busy | Check runner status |
| Fails at setup | 2-5 min | `failure` | Detection error | Check project structure |
| Fails at testing | 10-20 min | `failure` | Test issues | Check test logs |
| Slow execution | 60+ min | `in_progress` | Resource constraints | Optimize or add runners |

## Common Issues & Solutions

### 1. Startup Failures Still Occurring

**Problem:** Pipeline fails in 1 second with `startup_failure`

**Diagnosis:**
```bash
# Check workflow file
cat .github/workflows/*.yml | grep "name:"

# Should see: "🚀 Universal CI/CD Pipeline"
# NOT: "CI/CD Pipeline" (old version)
```

**Solutions:**

1. **Verify correct template:**
   ```bash
   # Remove old workflows
   rm .github/workflows/ci.yml
   rm .github/workflows/test.yml
   
   # Download optimized template
   curl -o .github/workflows/ci-cd.yml \
     https://raw.githubusercontent.com/anubissbe/github-cicd-templates/main/.github/workflows/universal-pipeline-optimized.yml
   ```

2. **Check runner labels:**
   ```bash
   gh api repos/$GITHUB_REPOSITORY/actions/runners
   ```
   Must include: `self-hosted`, `linux`, `docker`

3. **Verify Docker is running:**
   ```bash
   # On runner machine
   sudo systemctl status docker
   sudo systemctl restart docker
   ```

### 2. Jobs Queued Indefinitely

**Problem:** Jobs stay in `queued` state for hours

**This is actually good!** It means the optimization worked, but runners are busy.

**Solutions:**

1. **Check runner status:**
   ```bash
   gh api repos/$GITHUB_REPOSITORY/actions/runners | jq '.runners[] | {name, status, busy}'
   ```

2. **View queued jobs:**
   ```bash
   gh run list --status queued
   ```

3. **Cancel stuck jobs:**
   ```bash
   # Cancel all queued
   gh run list --status queued --json databaseId -q '.[].databaseId' | xargs -n1 gh run cancel
   ```

4. **Add more runners:**
   - See [Self-Hosted Runners](Self-Hosted-Runners) guide

### 3. Quality/Security Job Failures

**Problem:** Linting or security checks fail

**Note:** These use `continue-on-error: true` by default

**Solutions:**

1. **Check if legitimate issues:**
   ```bash
   # View specific step logs
   gh run view --log | grep -A 10 "Linting"
   ```

2. **Make critical if needed:**
   ```yaml
   quality-security:
     continue-on-error: false  # Changed from true
   ```

3. **Disable specific checks:**
   ```yaml
   - name: 🔍 Run linting
     run: npm run lint || echo "Linting disabled"
   ```

### 4. Testing Failures

**Problem:** Tests fail or can't connect to services

**Common causes:**
- Database connection issues
- Missing environment variables
- Flaky tests

**Solutions:**

1. **Check service health:**
   ```yaml
   - name: 🔍 Check Services
     run: |
       pg_isready -h localhost -p 5432
       redis-cli -h localhost -p 6379 ping
   ```

2. **Add environment variables:**
   ```yaml
   env:
     DATABASE_URL: postgresql://test_user:test_password@localhost:5432/test_db
     REDIS_URL: redis://localhost:6379
     NODE_ENV: test
   ```

3. **Debug test environment:**
   ```yaml
   - name: 🐛 Debug Environment
     run: |
       env | grep -E "(DATABASE|REDIS|NODE_ENV)"
       npm list || pip list
   ```

### 5. Build Failures

**Problem:** Build step fails

**Solutions:**

1. **Check build dependencies:**
   ```yaml
   - name: 📦 Install ALL Dependencies
     run: npm ci --production=false  # Include dev deps
   ```

2. **Increase memory:**
   ```yaml
   - name: 🏗️ Build with more memory
     env:
       NODE_OPTIONS: "--max-old-space-size=4096"
     run: npm run build
   ```

3. **Clear caches:**
   ```yaml
   - name: 🧹 Clear caches
     run: |
       npm cache clean --force
       rm -rf node_modules
       npm ci
   ```

### 6. Docker Build Issues

**Problem:** Docker build fails or is skipped

**Solutions:**

1. **Verify Dockerfile exists:**
   ```bash
   ls -la Dockerfile*
   ```

2. **Check Docker daemon:**
   ```yaml
   - name: 🐳 Check Docker
     run: |
       docker version
       docker info
   ```

3. **Debug build:**
   ```yaml
   - name: 🏗️ Build with debug
     run: |
       DOCKER_BUILDKIT=1 docker build --progress=plain .
   ```

### 7. Cleanup Job Issues

**Problem:** Cleanup fails or doesn't run

**Critical:** Cleanup must always run!

**Solutions:**

1. **Ensure always condition:**
   ```yaml
   cleanup:
     if: always()  # MUST have this
   ```

2. **Manual cleanup:**
   ```bash
   # On runner machine
   docker system prune -af --volumes
   rm -rf /tmp/runner-*
   ```

3. **Add more aggressive cleanup:**
   ```yaml
   - name: 🧹 Aggressive cleanup
     run: |
       docker system prune -af --volumes
       find . -name "node_modules" -type d -prune -exec rm -rf {} +
       find . -name "__pycache__" -type d -prune -exec rm -rf {} +
   ```

## Performance Issues

### Slow Pipeline Execution

**Normal execution times:**
- Setup: 2-5 minutes
- Quality: 5-15 minutes  
- Testing: 10-30 minutes
- Build: 5-20 minutes
- Total: 20-60 minutes

**If slower, try:**

1. **Enable caching:**
   ```yaml
   - uses: actions/setup-node@v4
     with:
       cache: 'npm'
       cache-dependency-path: '**/package-lock.json'
   ```

2. **Parallel test execution:**
   ```yaml
   - name: 🧪 Parallel tests
     run: |
       npm test -- --maxWorkers=4
       # or
       pytest -n auto
   ```

3. **Skip unnecessary steps:**
   ```yaml
   - name: 🏗️ Conditional build
     if: needs.setup.outputs.build-needed == 'true'
   ```

## Advanced Debugging

### Enable Debug Logging

1. **Repository secret:**
   ```
   ACTIONS_STEP_DEBUG = true
   ```

2. **In workflow:**
   ```yaml
   - name: 🐛 Debug
     env:
       ACTIONS_STEP_DEBUG: true
     run: |
       echo "::debug::Debug mode enabled"
   ```

### Runner Diagnostics

```bash
# On runner machine
cd /path/to/runner
./run.sh --diagnostics

# Check logs
tail -f _diag/*.log
```

### Workflow Replay

```bash
# Re-run with debug
gh run rerun --debug <run-id>

# Download logs
gh run download <run-id>
```

## Emergency Procedures

### All Pipelines Failing

1. **Revert to minimal pipeline:**
   ```yaml
   name: Emergency CI
   on: push
   jobs:
     test:
       runs-on: [self-hosted, linux, docker]
       timeout-minutes: 10
       steps:
         - uses: actions/checkout@v4
         - run: echo "Emergency mode"
   ```

2. **Check infrastructure:**
   - Runner machine health
   - Docker daemon status
   - Disk space available
   - Network connectivity

3. **Contact support:**
   - [GitHub Issues](https://github.com/anubissbe/github-cicd-templates/issues)
   - [Discussions](https://github.com/anubissbe/github-cicd-templates/discussions)

### Runner Completely Broken

1. **Remove and re-add runner:**
   ```bash
   # On runner machine
   ./config.sh remove
   ./config.sh  # Re-configure
   ```

2. **Reset Docker:**
   ```bash
   sudo systemctl stop docker
   sudo rm -rf /var/lib/docker
   sudo systemctl start docker
   ```

3. **Fresh runner install:**
   - See [Self-Hosted Runners](Self-Hosted-Runners) guide

## Preventive Measures

1. **Monitor runner health:**
   ```bash
   # Cron job
   */5 * * * * docker system df && df -h
   ```

2. **Auto-cleanup script:**
   ```bash
   #!/bin/bash
   # Daily cleanup
   docker system prune -af --volumes
   find /tmp -name "runner-*" -mtime +1 -exec rm -rf {} +
   ```

3. **Resource alerts:**
   - Disk space < 10GB
   - Memory usage > 80%
   - Docker daemon issues

---

**Still having issues?** 
- Check [Error Reference](Error-Reference) for specific error codes
- Post in [Discussions](https://github.com/anubissbe/github-cicd-templates/discussions)
- Review [Architecture](Architecture) for deeper understanding