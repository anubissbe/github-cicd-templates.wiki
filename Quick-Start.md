# 🚀 Quick Start Guide

Get your CI/CD pipeline working in under 5 minutes!

## Prerequisites

- GitHub repository with code
- Self-hosted runners configured with labels: `[self-hosted, linux, docker]`
- Basic understanding of GitHub Actions

## Step 1: Download the Template

```bash
# Navigate to your repository
cd your-repo

# Create workflows directory
mkdir -p .github/workflows

# Download the optimized universal pipeline
curl -o .github/workflows/ci-cd.yml \
  https://raw.githubusercontent.com/anubissbe/github-cicd-templates/main/.github/workflows/universal-pipeline-optimized.yml
```

## Step 2: Configure Secrets

Add these secrets in your repository settings (`Settings → Secrets and variables → Actions`):

| Secret | Required | Purpose | Get From |
|--------|----------|---------|----------|
| `CODECOV_TOKEN` | Recommended | Code coverage tracking | https://codecov.io |
| `SONAR_TOKEN` | Recommended | Code quality analysis | https://sonarcloud.io |
| `PYPI_API_TOKEN` | Python only | Package publishing | https://pypi.org |

### Quick Secret Setup Script

```bash
# Use our automated script (requires gh CLI)
curl -o configure-secrets.sh \
  https://raw.githubusercontent.com/anubissbe/github-cicd-templates/main/scripts/configure-secrets.sh

chmod +x configure-secrets.sh
./configure-secrets.sh
```

## Step 3: Commit and Push

```bash
git add .github/workflows/ci-cd.yml
git commit -m "ci: add optimized CI/CD pipeline"
git push
```

## Step 4: Verify Success

Check your Actions tab. You should see:

✅ **Good Signs:**
- Status: "queued" or "in_progress"
- Execution time: 5-60 minutes
- Jobs completing with success/failure

❌ **Bad Signs (old behavior):**
- Status: "startup_failure"
- Execution time: 1 second
- No actual job execution

## Step 5: Monitor First Run

```bash
# Watch the pipeline
gh run watch

# View detailed logs
gh run view --log
```

## Common First-Run Issues

### Pipeline Still Fails at Startup?

1. **Verify you're using the optimized template**
   ```bash
   grep "Universal CI/CD Pipeline" .github/workflows/ci-cd.yml
   ```

2. **Check runner is online**
   ```bash
   gh api repos/$GITHUB_REPOSITORY/actions/runners
   ```

3. **Ensure correct runner labels**
   - Must include: `self-hosted`, `linux`, `docker`

### Jobs Queued Forever?

This means the optimization worked! But your runners might be busy:
- Check runner status
- Consider adding more runners
- Wait for current jobs to complete

## Next Steps

- [Configure for your language](Configuration)
- [Understand the architecture](Architecture)
- [Add more optimizations](Performance-Tuning)

## Need Help?

- 📚 Read the [Problem & Solution](Problem-Solution) page
- 🔍 Check [Troubleshooting](Troubleshooting)
- 💬 Ask in [Discussions](https://github.com/anubissbe/github-cicd-templates/discussions)

---

**🎉 Congratulations!** You've eliminated startup failures and optimized your CI/CD pipeline!