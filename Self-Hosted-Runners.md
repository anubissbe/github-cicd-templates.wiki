# 🏃 Self-Hosted Runners Guide

## Overview

Self-hosted runners are crucial for the optimized CI/CD templates. This guide covers setup, optimization, and management.

## Runner Requirements

### Minimum Specifications

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| CPU | 2 cores | 4+ cores | More cores = more parallel jobs |
| RAM | 4GB | 8-16GB | Critical for preventing startup failures |
| Storage | 20GB SSD | 50GB+ SSD | Fast I/O improves build times |
| OS | Ubuntu 20.04 | Ubuntu 22.04 | Latest LTS recommended |
| Docker | 20.10+ | Latest stable | Required for containers |

### Software Requirements

```bash
# Essential packages
sudo apt-get update
sudo apt-get install -y \
  docker.io \
  docker-compose \
  git \
  curl \
  jq \
  build-essential

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

## Runner Installation

### Step 1: Create Runner on GitHub

```bash
# Navigate to repository settings
# Settings → Actions → Runners → New self-hosted runner

# Or use gh CLI
gh api repos/$GITHUB_REPOSITORY/actions/runners/registration-token
```

### Step 2: Download and Configure

```bash
# Create runner directory
mkdir -p ~/actions-runner && cd ~/actions-runner

# Download latest runner
curl -o actions-runner-linux-x64-2.311.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-x64-2.311.0.tar.gz

# Extract
tar xzf ./actions-runner-linux-x64-2.311.0.tar.gz

# Configure
./config.sh --url https://github.com/anubissbe/YOUR_REPO \
  --token YOUR_RUNNER_TOKEN \
  --labels self-hosted,linux,docker \
  --name runner-$(hostname) \
  --work _work
```

### Step 3: Install as Service

```bash
# Install service
sudo ./svc.sh install

# Start service
sudo ./svc.sh start

# Enable on boot
sudo systemctl enable actions.runner.*.service
```

## Runner Optimization

### 1. Docker Configuration

```bash
# /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ],
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 64000,
      "Soft": 64000
    }
  }
}

# Restart Docker
sudo systemctl restart docker
```

### 2. System Limits

```bash
# /etc/security/limits.conf
* soft nofile 64000
* hard nofile 64000
* soft nproc 32000
* hard nproc 32000

# /etc/sysctl.conf
fs.file-max = 100000
vm.max_map_count = 262144
net.core.somaxconn = 1024
```

### 3. Cleanup Automation

```bash
# Create cleanup script
cat > ~/runner-cleanup.sh << 'EOF'
#!/bin/bash
# Runner cleanup script

# Clean Docker
docker system prune -af --filter "until=24h"
docker volume prune -f

# Clean runner work directory
find ~/actions-runner/_work -type d -name ".git" -exec rm -rf {} + 2>/dev/null
find ~/actions-runner/_work -type d -name "node_modules" -exec rm -rf {} + 2>/dev/null
find ~/actions-runner/_work -type d -name "__pycache__" -exec rm -rf {} + 2>/dev/null

# Clean temp
rm -rf /tmp/runner-*

# Log cleanup
echo "$(date): Cleanup completed" >> ~/runner-cleanup.log
EOF

chmod +x ~/runner-cleanup.sh

# Add to crontab
(crontab -l 2>/dev/null; echo "0 2 * * * ~/runner-cleanup.sh") | crontab -
```

## Multiple Runners Setup

### Why Multiple Runners?

- Parallel job execution
- Redundancy
- Workload distribution
- Prevent queueing

### Configuration Strategy

```bash
# Runner 1: General purpose
./config.sh --labels self-hosted,linux,docker,general

# Runner 2: Heavy workloads
./config.sh --labels self-hosted,linux,docker,heavy

# Runner 3: Light workloads
./config.sh --labels self-hosted,linux,docker,light
```

### Workflow Usage

```yaml
jobs:
  light-job:
    runs-on: [self-hosted, linux, docker, light]
    
  heavy-job:
    runs-on: [self-hosted, linux, docker, heavy]
    
  any-job:
    runs-on: [self-hosted, linux, docker]  # Any available
```

## Monitoring & Maintenance

### Health Checks

```bash
#!/bin/bash
# runner-health.sh

# Check runner service
systemctl is-active actions.runner.*.service || echo "Runner service down!"

# Check Docker
docker info > /dev/null 2>&1 || echo "Docker not responding!"

# Check disk space
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
  echo "Disk usage critical: ${DISK_USAGE}%"
fi

# Check memory
FREE_MEM=$(free -m | awk 'NR==2 {print $4}')
if [ $FREE_MEM -lt 1000 ]; then
  echo "Low memory: ${FREE_MEM}MB free"
fi
```

### Monitoring Setup

```bash
# Install monitoring tools
sudo apt-get install -y htop iotop nethogs

# Prometheus node exporter (optional)
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xzf node_exporter-*.tar.gz
sudo cp node_exporter-*/node_exporter /usr/local/bin/
```

### Log Management

```bash
# Runner logs location
/var/log/syslog          # System logs
~/actions-runner/_diag/  # Runner diagnostics
/var/log/docker/         # Docker logs

# Log rotation
cat > /etc/logrotate.d/github-runner << EOF
/home/*/actions-runner/_diag/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
EOF
```

## Troubleshooting Runners

### Runner Offline

```bash
# Check service status
sudo systemctl status actions.runner.*.service

# Restart service
sudo systemctl restart actions.runner.*.service

# Check logs
journalctl -u actions.runner.*.service -n 100
```

### Runner Not Picking Up Jobs

1. **Verify labels:**
   ```bash
   cd ~/actions-runner
   cat .runner
   ```

2. **Check connectivity:**
   ```bash
   curl -I https://api.github.com
   ```

3. **Re-configure:**
   ```bash
   ./config.sh remove
   ./config.sh  # Re-run configuration
   ```

### High Resource Usage

```bash
# Find resource-heavy containers
docker stats --no-stream

# Kill stuck containers
docker kill $(docker ps -q)

# Clean everything
docker system prune -af --volumes
```

## Security Best Practices

### 1. Dedicated User

```bash
# Create runner user
sudo useradd -m -s /bin/bash runner
sudo usermod -aG docker runner

# Switch to runner user
sudo su - runner
```

### 2. Network Isolation

```bash
# Firewall rules
sudo ufw allow 22/tcp  # SSH
sudo ufw allow from 192.168.1.0/24  # Local network only
sudo ufw enable
```

### 3. Secret Management

- Never store secrets on runner
- Use GitHub secrets
- Rotate runner tokens regularly

### 4. Updates

```bash
# Auto-update script
cat > ~/update-runner.sh << 'EOF'
#!/bin/bash
cd ~/actions-runner
./bin/Runner.Listener --check
EOF

chmod +x ~/update-runner.sh
```

## Scaling Strategies

### Horizontal Scaling

Add more runners across machines:

```bash
# Machine 1: runners 1-2
# Machine 2: runners 3-4
# Machine 3: runners 5-6
```

### Vertical Scaling

Upgrade existing runner machines:
- More CPU cores
- Additional RAM
- Faster storage (NVMe)

### Auto-scaling (Advanced)

Using Kubernetes:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: github-runner
spec:
  replicas: 3
  selector:
    matchLabels:
      app: github-runner
  template:
    metadata:
      labels:
        app: github-runner
    spec:
      containers:
      - name: runner
        image: myorg/github-runner:latest
        env:
        - name: GITHUB_TOKEN
          valueFrom:
            secretKeyRef:
              name: github-secrets
              key: token
```

## Performance Tuning

### 1. Build Cache

```bash
# Docker buildx for better caching
docker buildx create --use --name mybuilder
docker buildx inspect --bootstrap
```

### 2. Parallel Execution

```yaml
# In workflow
strategy:
  matrix:
    runner: [1, 2, 3]
runs-on: [self-hosted, linux, docker, runner-${{ matrix.runner }}]
```

### 3. Resource Allocation

```bash
# Limit runner resources
cd ~/actions-runner
./config.sh --runnergroup "limited" --work "_work"

# In Docker
docker run --cpus="2.0" --memory="4g"
```

## Disaster Recovery

### Backup Runner Configuration

```bash
# Backup script
tar -czf runner-backup-$(date +%Y%m%d).tar.gz \
  ~/actions-runner/.runner \
  ~/actions-runner/.credentials \
  ~/actions-runner/.path
```

### Quick Recovery

```bash
# Restore from backup
tar -xzf runner-backup-*.tar.gz -C ~/

# Restart service
sudo systemctl restart actions.runner.*.service
```

---

**Next Steps:**
- Review [Architecture](Architecture) for runner role
- Check [Troubleshooting](Troubleshooting) for common issues
- Implement [Monitoring](Monitoring) for runner health