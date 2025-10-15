# Quick Start Guide

Get your Docker images built and published in 30 minutes!

## Prerequisites

- Docker installed locally
- GitHub account
- This repository set up

## Step 1: Enable GitHub Container Registry (2 minutes)

1. Go to https://github.com/settings/packages
2. Ensure "Improved container support" is enabled
3. Make sure packages can be public

## Step 2: Build Locally First (10 minutes)

Test building images locally before pushing to registry:

```bash
cd /path/to/torchrl-docker

# Build base image
./build.sh base --cuda-version 12.4.0 --python-version 3.11

# Test it
docker run -it ghcr.io/vmoens/torchrl-ci:base-cuda12.4-py3.11 bash
# Inside container: verify uv, git, etc.

# Build nightly image
./build.sh nightly --cuda-version 12.4.0 --python-version 3.11

# Test it
./test_image.sh ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-latest
```

## Step 3: Create GitHub Token (2 minutes)

You need a Personal Access Token (PAT) to push images to GitHub Container Registry.

### Create Token:
1. Go to https://github.com/settings/tokens/new
2. **Note**: "TorchRL Docker Images"
3. **Expiration**: 90 days (or "No expiration" if you prefer)
4. **Select scopes**:
   - ✅ `write:packages` - Upload packages to GitHub Packages
   - ✅ `read:packages` - Download packages (auto-included)
   - ✅ `delete:packages` - (Optional) Delete packages if needed
5. Click "Generate token"
6. **Copy the token immediately** (you won't see it again!)

### Save Token:
```bash
# Save to environment variable
export GITHUB_TOKEN="ghp_your_token_here"

# Or save to file (more secure)
echo "ghp_your_token_here" > ~/.github_token
chmod 600 ~/.github_token
```

## Step 4: Push to GitHub (5 minutes)

```bash
# Login to GitHub Container Registry
# Option 1: Using environment variable
echo $GITHUB_TOKEN | docker login ghcr.io -u $USERNAME --password-stdin

# Option 2: Using saved token file
cat ~/.github_token | docker login ghcr.io -u $USERNAME --password-stdin

# Option 3: Using GitHub CLI (easiest if installed)
gh auth token | docker login ghcr.io -u $USERNAME --password-stdin

# Push the images
./build.sh base --cuda-version 12.4.0 --python-version 3.11 --push
./build.sh nightly --cuda-version 12.4.0 --python-version 3.11 --push
```

**Note**: Replace `$USERNAME` with your GitHub username.

## Step 5: Set Up GitHub Actions (5 minutes)

```bash
# Commit and push to GitHub
git add .
git commit -m "Initial Docker image setup"
git push origin main

# The workflow will automatically build images weekly
# You can also trigger manually from GitHub Actions tab
```

## Step 6: Use in TorchRL CI (5 minutes)

Now update the TorchRL repository workflows to use your images!

In `pytorch/rl/.github/workflows/test-linux.yml`:

```yaml
jobs:
  tests-cpu:
    uses: pytorch/test-infra/.github/workflows/linux_job_v2.yml@main
    with:
      # OLD: docker-image: "nvidia/cuda:12.2.0-devel-ubuntu22.04"
      # NEW:
      docker-image: "ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-latest"
      script: |
        # Simplified script - most deps pre-installed
        source /opt/venv/bin/activate
        uv pip install -e . --no-build-isolation
        pytest test/
```

## Verify It Works

1. Check packages at: https://github.com/vmoens?tab=packages
2. Pull and test: `docker pull ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-latest`
3. Monitor CI runs in TorchRL to see time savings!

## Expected Results

- **Setup time**: 15-28 min → 3-6 min ✅
- **Total job time**: 45-68 min → 33-46 min ✅
- **Monthly savings**: ~425 runner hours ✅
- **Cost**: $0 (free!) ✅

## Troubleshooting

### Can't push to registry

**Error**: `unauthorized: unauthenticated`

**Solution**: Create a Personal Access Token with correct scopes:
```bash
# 1. Create token at: https://github.com/settings/tokens/new
#    Required scopes: write:packages, read:packages
#
# 2. Login with token:
echo YOUR_TOKEN | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

**Error**: `denied: permission_denied`

**Solution**: 
- Verify token has `write:packages` scope
- Check package visibility settings
- Ensure username matches token owner

### Build fails
```bash
# Build without cache to start fresh
./build.sh base --cuda-version 12.4.0 --python-version 3.11 --no-cache
```

### Image too large
- Base images: ~3 GB (normal)
- Nightly/Stable: ~8 GB (normal for ML workloads)
- All free on GitHub Container Registry!

## Next Steps

1. **Build more variants**: Different Python/CUDA versions
2. **Enable automation**: Weekly cron builds
3. **Update TorchRL**: Use images in all workflows
4. **Monitor**: Track CI time improvements

## Maintenance

**Weekly** (automated):
- Nightly images rebuilt automatically every Sunday

**As needed**:
- Update Dockerfiles when dependencies change
- Build new variants for different configurations

That's it! You're all set up. 🎉

