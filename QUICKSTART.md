# Quick Start Guide

Get your Docker images built and published in 30 minutes!

## Prerequisites

- Docker installed locally
- GitHub account (already have: vmoens)
- This repository set up (already done!)

## Step 1: Enable GitHub Container Registry (2 minutes)

1. Go to https://github.com/settings/packages
2. Ensure "Improved container support" is enabled
3. Make sure packages can be public

## Step 2: Build Locally First (10 minutes)

Test building images locally before pushing to registry:

```bash
cd /Users/vmoens/repos/torchrl-docker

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

## Step 3: Push to GitHub (5 minutes)

```bash
# Login to GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u vmoens --password-stdin

# Or use GitHub CLI
gh auth token | docker login ghcr.io -u vmoens --password-stdin

# Push the images
./build.sh base --cuda-version 12.4.0 --python-version 3.11 --push
./build.sh nightly --cuda-version 12.4.0 --python-version 3.11 --push
```

## Step 4: Set Up GitHub Actions (5 minutes)

```bash
# Commit and push to GitHub
git add .
git commit -m "Initial Docker image setup"
git push origin main

# The workflow will automatically build images weekly
# You can also trigger manually from GitHub Actions tab
```

## Step 5: Use in TorchRL CI (5 minutes)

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
```bash
# Create a GitHub personal access token with `write:packages` scope
# Then login:
echo YOUR_TOKEN | docker login ghcr.io -u vmoens --password-stdin
```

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

