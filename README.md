# Prow on Kind - Setup Guide

This guide covers deploying, starting, stopping, and managing a local Prow instance running on Kind (Kubernetes in Docker).

**What is Prow?** Prow is a Kubernetes-based CI/CD system originally built for Kubernetes project itself. It provides:
- Automated testing on GitHub pull requests
- ChatOps commands (`/test`, `/lgtm`, `/approve`, etc.)
- Automatic PR merging with Tide
- Job execution in Kubernetes pods
- Extensible plugin system

**What is Kind?** Kind (Kubernetes IN Docker) runs a Kubernetes cluster inside Docker containers, perfect for local development and testing.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Initial Setup (One-time)](#initial-setup-one-time)
- [Starting Prow](#starting-prow)
- [Stopping/Pausing Prow](#stoppingpausing-prow)
- [Common Operations](#common-operations)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)

## Prerequisites

- Docker
- kubectl
- kind
- ngrok (authenticated with `ngrok config add-authtoken YOUR_TOKEN`)
- jq (for JSON parsing)

## Initial Setup (One time)

### 1. Create GitHub App

1. Go to: https://github.com/settings/apps → **New GitHub App**
2. Fill in:
   - **GitHub App name**: Your choice (e.g., `my-prow`)
   - **Homepage URL**: `http://localhost` (temporary)
   - **Webhook URL**: `http://localhost` (will update later)
   - **Webhook secret**: Generate with `openssl rand -hex 20` and save this value
3. Set **Repository permissions**:
   - Checks: Read & write
   - Commit statuses: Read & write
   - Contents: Read
   - Issues: Read & write
   - Metadata: Read-only
   - Pull requests: Read & write
4. **Subscribe to events**:
   - ✅ Check run
   - ✅ Check suite
   - ✅ Issue comment
   - ✅ Pull request
   - ✅ Pull request review
   - ✅ Pull request review comment
   - ✅ Push
   - ✅ Status
5. Click **Create GitHub App**
6. **Generate private key**: Click "Generate a private key" and save the `.pem` file
7. Note your **App ID** (shown at top of page)

### 2. Install GitHub App on Repository

1. Go to your GitHub App → **Install App** tab
2. Install on your account
3. Select the repository you want to use with Prow
4. Click **Install**

### 3. Prepare Credentials

```bash
# Create a directory for credentials (DO NOT commit this!)
mkdir -p ~/prow-credentials
cd ~/prow-credentials

# Save your GitHub App private key here
mv ~/Downloads/your-app.*.private-key.pem github-app-key.pem

# Save HMAC secret (use the value from GitHub App webhook secret)
echo "YOUR_WEBHOOK_SECRET_FROM_STEP_1" > hmac-secret

# Option 1: Use .env file (recommended)
# Copy the example and fill in your values
cp .env.example .env
# Edit .env with your actual values
# Then load it:
source .env

# Option 2: Set environment variables manually
# (add to ~/.bashrc or ~/.zshrc for persistence)
export GITHUB_APP_KEY_PATH="$HOME/prow-credentials/github-app-key.pem"
export GITHUB_APP_ID="YOUR_APP_ID_FROM_STEP_7"
export HMAC_SECRET_PATH="$HOME/prow-credentials/hmac-secret"
export PROW_REPO="your-org/your-repo"
export MINIO_ROOT_USER="minio"
export MINIO_ROOT_PASSWORD=$(openssl rand -hex 16)
export LOCAL_IP="localhost"
```

### 4. Deploy Prow to Kind

Once you have credentials set up, deploy Prow:

```bash
# Create Kind cluster
kind create cluster --name prow

# Create cluster role binding
kubectl create clusterrolebinding cluster-admin-binding-"${USER}" \
  --clusterrole=cluster-admin --user="${USER}"

# Create namespaces
kubectl create namespace prow
kubectl create namespace test-pods

# Apply ProwJob CRD
kubectl apply --server-side=true -f config/prow/cluster/prowjob-crd/prowjob_customresourcedefinition.yaml

# Create secrets in prow namespace
kubectl create secret generic -n prow github-token \
  --from-file=cert="${GITHUB_APP_KEY_PATH}" \
  --from-literal=appid="${GITHUB_APP_ID}"

kubectl create secret generic -n prow hmac-token \
  --from-file=hmac="${HMAC_SECRET_PATH}"

# Create secrets in test-pods namespace
kubectl create secret generic -n test-pods github-token \
  --from-file=cert="${GITHUB_APP_KEY_PATH}" \
  --from-literal=appid="${GITHUB_APP_ID}"

# Deploy Prow using starter-s3-kind.yaml (after updating placeholders)
# Edit config/prow/cluster/starter/starter-s3-kind.yaml to replace:
# - $GITHUB_REPO with your repo
# - $GITHUB_APP_ID with your App ID
# - $MINIO_ROOT_USER and $MINIO_ROOT_PASSWORD with your choice
# - $LOCAL_IP with localhost

# Or use envsubst to replace placeholders
export MINIO_ROOT_USER="minio"
export MINIO_ROOT_PASSWORD=$(openssl rand -hex 16)
export LOCAL_IP="localhost"

# Apply the configuration
envsubst < config/prow/cluster/starter/starter-s3-kind.yaml | \
  sed "s/\$GITHUB_TOKEN/PLACEHOLDER/g" | \
  sed "s/\$HMAC_TOKEN/PLACEHOLDER/g" | \
  kubectl apply -f -

# Wait for all pods to be ready
kubectl wait --for=condition=Ready pods --all -n prow --timeout=300s
```

## Starting Prow

### 1. Start the Kind Cluster

```bash
# If cluster doesn't exist, create it
kind create cluster --name prow

# If cluster exists but is stopped
docker start prow-control-plane

# Wait for cluster to be ready
kubectl wait --for=condition=Ready nodes --all --timeout=60s
```

### 2. Verify Prow is Running

```bash
# Check all pods are running
kubectl get pods -n prow

# All pods should be in Running state:
# - crier
# - deck
# - ghproxy
# - hook
# - horologium
# - minio
# - prow-controller-manager
# - sinker
# - statusreconciler
# - tide
```

### 3. Start Port Forward

```bash
# Forward hook service to local port
kubectl port-forward -n prow svc/hook 30001:8888 > /tmp/port-forward.log 2>&1 &

# Save the process ID if needed
echo $! > /tmp/port-forward.pid
```

### 4. Start ngrok

```bash
# Start ngrok tunnel
nohup ngrok http 30001 > /tmp/ngrok.log 2>&1 &

# Wait a few seconds for ngrok to start
sleep 5

# Get the public URL
curl -s http://localhost:4040/api/tunnels | jq -r '.tunnels[] | select(.proto == "https") | .public_url'
```

### 5. Update GitHub App Webhook

1. Copy the ngrok HTTPS URL from above
2. Go to: https://github.com/settings/apps
3. Click on your GitHub App
4. Update **Webhook URL** to: `https://YOUR_NGROK_URL/hook`
5. Verify **Webhook secret** matches the HMAC token you generated (contents of your HMAC secret file)
6. Click **Save changes**

### 6. Access Prow Dashboard

Open in browser: http://localhost:30002

## Stopping/Pausing Prow

### Option 1: Stop External Access Only (Recommended)

```bash
# Stop ngrok
pkill ngrok

# Stop port-forward
pkill -f "kubectl port-forward"
```

Prow continues running internally. Fast to resume.

### Option 2: Pause Everything

```bash
# Stop ngrok and port-forward
pkill ngrok
pkill -f "kubectl port-forward"

# Stop the Kind cluster container
docker stop prow-control-plane
```

Saves resources. Takes ~30 seconds to resume.

### Option 3: Delete Cluster (Complete Removal)

```bash
# Delete the Kind cluster
kind delete cluster --name prow

# This removes everything - you'll need to redeploy from scratch
```

## Resuming Prow

### If you used Option 1 (stopped ngrok/port-forward):

```bash
# Start port-forward
kubectl port-forward -n prow svc/hook 30001:8888 > /tmp/port-forward.log 2>&1 &

# Start ngrok
nohup ngrok http 30001 > /tmp/ngrok.log 2>&1 &
sleep 5

# Get new ngrok URL and update GitHub App webhook
curl -s http://localhost:4040/api/tunnels | jq -r '.tunnels[] | select(.proto == "https") | .public_url'
```

### If you used Option 2 (stopped cluster container):

```bash
# Start the cluster container
docker start prow-control-plane

# Wait for cluster to be ready
sleep 30
kubectl wait --for=condition=Ready nodes --all --timeout=120s

# Check all pods are running
kubectl get pods -n prow

# Start port-forward
kubectl port-forward -n prow svc/hook 30001:8888 > /tmp/port-forward.log 2>&1 &

# Start ngrok
nohup ngrok http 30001 > /tmp/ngrok.log 2>&1 &
sleep 5

# Get new ngrok URL and update GitHub App webhook
curl -s http://localhost:4040/api/tunnels | jq -r '.tunnels[] | select(.proto == "https") | .public_url'
```

## Common Operations

### View Prow Dashboard

```bash
# Open in browser
open http://localhost:30002
```

### View MinIO Console (Logs Storage)

```bash
# Access at http://localhost:30003
# Credentials: Set during deployment (default in starter-s3-kind.yaml)
# Check credentials with: kubectl get secret -n prow minio-root-creds -o jsonpath='{.data.user}' | base64 -d
```

### Check Recent Jobs

```bash
kubectl get prowjobs -n prow --sort-by=.metadata.creationTimestamp | tail -10
```

### View Job Logs

```bash
# List test pods
kubectl get pods -n test-pods

# View logs for a specific job
kubectl logs -n test-pods <pod-name> -c test
```

### Trigger Manual Test on PR

Comment on your PR with these commands:
- `/test all` - Run all tests
- `/retest` - Rerun failed tests
- `/test <job-name>` - Run specific test

### Other PR Commands

- `/lgtm` - Add LGTM label
- `/approve` - Approve PR
- `/hold` - Add hold label to prevent merge
- `/unhold` - Remove hold label
- `/assign @username` - Assign PR
- `/cat` - Get a cat picture

### Update Prow Configuration

```bash
# Edit config
kubectl edit configmap config -n prow

# Edit plugins
kubectl edit configmap plugins -n prow

# Edit job config
kubectl edit configmap job-config -n prow

# Restart deployments to pick up changes
kubectl rollout restart deployment -n prow
```

### Clean Up Old Test Pods

```bash
# Sinker cleans these automatically, but to manually clean:
kubectl delete pods -n test-pods --field-selector status.phase=Succeeded
kubectl delete pods -n test-pods --field-selector status.phase=Failed
```

## Troubleshooting

### Webhooks Not Working

```bash
# Check if ngrok is running
curl -s http://localhost:4040/api/tunnels

# Check recent webhook requests
curl -s http://localhost:4040/api/requests/http | jq -r '.requests[0:3]'

# Check hook logs
kubectl logs -n prow deployment/hook --tail=50

# Verify GitHub App webhook URL matches ngrok URL
```

### Pods Not Starting

```bash
# Check pod status
kubectl get pods -n prow
kubectl get pods -n test-pods

# Describe pod for errors
kubectl describe pod <pod-name> -n <namespace>

# Check logs
kubectl logs <pod-name> -n <namespace>
```

### Job Stuck in Pending

```bash
# Check ProwJob status
kubectl get prowjob <job-name> -n prow -o yaml

# Check if pod was created
kubectl get pods -n test-pods -l prow.k8s.io/id=<job-id>

# Check prow-controller-manager logs
kubectl logs -n prow deployment/prow-controller-manager --tail=50
```

### Port Already in Use

```bash
# Kill existing port-forward
pkill -f "kubectl port-forward"

# Find process using port 30001
lsof -ti:30001 | xargs kill -9
```

## Architecture

```
GitHub → ngrok (public) → localhost:30001 → port-forward → hook service (prow namespace)
                                                                  ↓
                                                          prow-controller-manager
                                                                  ↓
                                                          creates pods (test-pods namespace)
                                                                  ↓
                                                          crier reports status back to GitHub
```

## Important Notes

- **ngrok URL changes** every time you restart it - remember to update GitHub App webhook
- **github-token secret** must exist in both `prow` and `test-pods` namespaces
- **s3-credentials secret** must exist in both `prow` and `test-pods` namespaces
- **MinIO credentials**: Configured via `minio-root-creds` secret in deployment
- **Periodic jobs** run automatically (echo-test runs every 1 minute)

## Quick Reference

| Component | Access | Notes |
|-----------|--------|-------|
| Dashboard | http://localhost:30002 | View jobs and status |
| MinIO Console | http://localhost:30003 | View logs (check credentials in minio-root-creds secret) |
| Webhook | https://YOUR_NGROK_URL/hook | Update in GitHub App |
| Hook Service | kubectl port-forward -n prow svc/hook 30001:8888 | Required for webhooks |

## Files Created/Modified

- `/tmp/ngrok.log` - ngrok output
- `/tmp/port-forward.log` - port-forward output
- `/tmp/port-forward.pid` - port-forward process ID
- `~/prow-credentials/` - **KEEP PRIVATE! Add to .gitignore**
- ConfigMaps in `prow` namespace: config, plugins, job-config
- Secrets in `prow` namespace: github-token, hmac-token, s3-credentials, minio-root-creds
- Secrets in `test-pods` namespace: github-token, s3-credentials

## Security Best Practices

**⚠️ IMPORTANT: Never commit these to version control:**

```bash
# Add to your .gitignore
echo "prow-credentials/" >> .gitignore
echo "*.pem" >> .gitignore
echo "**/hmac-secret" >> .gitignore
echo ".env" >> .gitignore
```

**Sensitive data locations:**
- GitHub App private key (`.pem` file)
- HMAC secret file
- Any files in `~/prow-credentials/`
- Kubernetes secrets (stored in cluster, not in files)

**For production deployments:**
- Use a secret management system (e.g., HashiCorp Vault, AWS Secrets Manager)
- Enable RBAC and limit access to Prow namespaces
- Use a proper ingress controller instead of ngrok
- Set up TLS certificates for external endpoints
- Regularly rotate credentials
- Use separate GitHub Apps for different environments
