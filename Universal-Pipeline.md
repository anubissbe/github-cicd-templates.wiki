# 🚀 Universal Pipeline Documentation

The Universal Pipeline is our recommended CI/CD template that auto-detects project types and optimizes execution accordingly.

## Overview

**File:** `universal-pipeline-optimized.yml`  
**Purpose:** Eliminate startup failures while supporting multiple languages and frameworks  
**Compatibility:** All project types (Node.js, Python, Go, Docker, etc.)

## Features

### Auto-Detection Capabilities

The pipeline automatically detects:

- **Languages**: JavaScript/TypeScript, Python, Go, Java, .NET
- **Frameworks**: React, Vue, Express, Django, FastAPI, Flask
- **Tools**: Docker, Kubernetes, Terraform
- **Package Managers**: npm, yarn, pip, poetry, cargo

### Smart Execution

- ✅ Only runs relevant jobs
- ✅ Skips unnecessary steps
- ✅ Optimizes based on project structure
- ✅ Conditional tool installation

## Pipeline Structure

### 1. Setup & Detection (5 min)

**Purpose:** Analyze project and set execution strategy

```yaml
setup:
  outputs:
    project-type: ${{ steps.detect.outputs.project-type }}
    language: ${{ steps.detect.outputs.language }}
    has-frontend: ${{ steps.detect.outputs.has-frontend }}
    has-backend: ${{ steps.detect.outputs.has-backend }}
    has-docker: ${{ steps.detect.outputs.has-docker }}
```

**Detection Logic:**
- Checks for `package.json` → JavaScript/Node.js
- Checks for `requirements.txt` → Python
- Checks for `Dockerfile` → Docker support
- Checks for framework indicators

### 2. Quality & Security (15 min)

**Purpose:** Combined linting and security scanning

**JavaScript Tools:**
- ESLint (code quality)
- Prettier (formatting)
- TypeScript checker
- npm audit (dependencies)

**Python Tools:**
- Black (formatting)
- isort (imports)
- Flake8 (linting)
- Bandit (security)
- mypy (type checking)

**Security Scanning:**
- CodeQL analysis
- Trivy vulnerability scanning
- Dependency checking

### 3. Testing (20 min)

**Purpose:** Run all tests with proper environment

**Features:**
- Auto-detects test framework
- Provides test databases (PostgreSQL, Redis)
- Generates coverage reports
- Uploads to CodeCov

**Test Commands:**
```bash
# JavaScript
npm test -- --coverage
npm run test:unit
jest

# Python
pytest --cov=.
python manage.py test
python -m unittest
```

### 4. Build (15 min)

**Purpose:** Create production artifacts

**Supports:**
- TypeScript compilation
- React/Vue bundling
- Python wheel generation
- Go binary compilation
- Docker image building

### 5. Docker Build (15 min, conditional)

**Purpose:** Container image creation

**Only runs if:** `Dockerfile` exists

**Features:**
- Multi-platform builds (amd64, arm64)
- Layer caching
- Security scanning
- Registry push

### 6. Deploy (10 min, conditional)

**Purpose:** Deploy to production

**Only runs on:** Main branch

**Customizable for:**
- Kubernetes deployments
- Cloud platforms (AWS, GCP, Azure)
- Traditional servers (SSH/FTP)
- PaaS (Heroku, Vercel)

### 7. Cleanup (5 min)

**Purpose:** Prevent resource accumulation

**Critical for self-hosted runners:**
```bash
# Docker cleanup
docker system prune -f

# Workspace cleanup
rm -rf node_modules/.cache
rm -rf .pytest_cache

# Remove artifacts
rm -rf dist build out
```

## Configuration

### Environment Variables

```yaml
env:
  NODE_VERSION: '20'      # Node.js LTS
  PYTHON_VERSION: '3.11'  # Python stable
  REGISTRY: ghcr.io       # Container registry
  IMAGE_NAME: ${{ github.repository }}
```

### Required Secrets

| Secret | Purpose | Required For |
|--------|---------|--------------|
| `CODECOV_TOKEN` | Coverage tracking | All projects |
| `SONAR_TOKEN` | Code analysis | All projects |
| `PYPI_API_TOKEN` | Package publishing | Python packages |
| `NPM_TOKEN` | Package publishing | npm packages |

### Runner Requirements

```yaml
runs-on: [self-hosted, linux, docker]
```

**Minimum specs:**
- 2 CPU cores
- 4GB RAM
- Docker installed
- 20GB free disk

## Customization Guide

### Adding Language Support

```yaml
# In setup job
- name: 🔍 Detect Rust project
  run: |
    if [ -f "Cargo.toml" ]; then
      echo "language=rust" >> $GITHUB_OUTPUT
      echo "build-command=cargo build --release" >> $GITHUB_OUTPUT
    fi
```

### Modifying Job Behavior

```yaml
# Make testing mandatory (remove continue-on-error)
testing:
  name: 🧪 Testing
  continue-on-error: false  # Changed from true
```

### Adding Custom Steps

```yaml
# Add after build step
- name: 📊 Custom Analysis
  run: |
    ./scripts/custom-analysis.sh
```

## Performance Optimization

### Caching Strategy

**Node.js:**
```yaml
cache: 'npm'  # Automatic npm caching
```

**Python:**
```yaml
cache: 'pip'  # Automatic pip caching
```

**Docker:**
```yaml
cache-from: type=gha
cache-to: type=gha,mode=max
```

### Parallel Execution

Jobs run in this order:
1. Setup (required first)
2. Quality & Testing (parallel)
3. Build & Docker (parallel if applicable)
4. Deploy (if main branch)
5. Cleanup (always last)

## Troubleshooting

### Common Issues

**Pipeline still fails at startup?**
- Verify using `universal-pipeline-optimized.yml`
- Check runner labels match
- Ensure Docker is running

**Tests failing?**
- Check database connection strings
- Verify test dependencies installed
- Look for environment variables

**Build taking too long?**
- Check cache effectiveness
- Consider increasing timeouts
- Review build optimization

### Debug Mode

Enable debug output:
```yaml
- name: 🐛 Debug Information
  env:
    ACTIONS_STEP_DEBUG: true
  run: |
    echo "Project: ${{ needs.setup.outputs.project-type }}"
    echo "Language: ${{ needs.setup.outputs.language }}"
```

## Examples

### Node.js React App

Detected configuration:
- Language: javascript
- Project type: react
- Has frontend: true
- Build command: npm run build

### Python Django API

Detected configuration:
- Language: python
- Project type: django
- Has backend: true
- Test command: python manage.py test

### Full-Stack Application

Detected configuration:
- Language: javascript
- Has frontend: true (./frontend)
- Has backend: true (./backend)
- Has Docker: true

## Migration from Standard Pipeline

```bash
# Backup existing
mv .github/workflows/ci.yml .github/workflows/ci.yml.old

# Copy optimized
cp universal-pipeline-optimized.yml .github/workflows/ci.yml

# Test
git commit -m "ci: migrate to optimized pipeline"
git push
```

## Best Practices

1. **Use the universal pipeline** for all projects
2. **Configure secrets** before first run
3. **Monitor first execution** carefully
4. **Customize minimally** to maintain optimization
5. **Keep cleanup job** to prevent resource issues

---

**Next Steps:**
- [Configure for your project](Configuration)
- [Add monitoring](Monitoring)
- [Optimize further](Performance-Tuning)