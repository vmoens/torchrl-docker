# TorchRL Docker Images

Pre-built Docker images for [TorchRL](https://github.com/pytorch/rl) CI/CD to dramatically speed up continuous integration workflows.

## 🚀 Quick Start

Use these images in your GitHub Actions workflows:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install TorchRL
        run: |
          source /opt/venv/bin/activate
          pip install -e .
      - name: Run tests
        run: pytest test/
```

## 📦 Available Images

### Base Images
- `ghcr.io/vmoens/torchrl-ci:base-cuda12.4-py3.11`
- `ghcr.io/vmoens/torchrl-ci:base-cuda11.8-py3.9`

### Nightly Images (PyTorch Nightly)
- `ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-latest`
- `ghcr.io/vmoens/torchrl-ci:nightly-cuda12.4-py3.11-20250115`
- `ghcr.io/vmoens/torchrl-ci:nightly-cpu-py3.9-latest`

### Stable Images (PyTorch Stable)
- `ghcr.io/vmoens/torchrl-ci:stable-cuda12.4-py3.10`
- `ghcr.io/vmoens/torchrl-ci:stable-cuda11.8-py3.10`

## 💰 Cost

**FREE!** 
- GitHub Container Registry is free for public packages
- Storage: Unlimited
- Bandwidth: Unlimited

[Source: GitHub Docs](https://docs.github.com/en/billing/concepts/product-billing/github-packages)

## ⚡ Performance Impact

Using these pre-built images reduces CI setup time by **80%**:

| Phase | Before | After | Savings |
|-------|--------|-------|---------|
| Setup | 15-28 min | 3-6 min | **12-22 min** |
| Total Job | 45-68 min | 33-46 min | **27-32%** |

## 🏗️ What's Pre-installed

Each image includes:
- ✅ CUDA toolkit and drivers
- ✅ System dependencies (OpenGL, GLFW, build tools)
- ✅ Python environment with uv package manager
- ✅ PyTorch (nightly or stable)
- ✅ tensordict
- ✅ Test dependencies (pytest, hypothesis, etc.)
- ✅ RL environments (gymnasium, dm_control, mujoco)
- ✅ ML utilities (transformers, ray, wandb)

Only TorchRL itself needs to be installed (2-4 min).

## 🛠️ Building Locally

### Prerequisites
- Docker installed
- GitHub token with `write:packages` scope ([setup guide](TOKEN_SETUP.md))

### Build Commands
```bash
# Build base image
./build.sh base --cuda-version 12.4.0 --python-version 3.11

# Build nightly image
./build.sh nightly --cuda-version 12.4.0 --python-version 3.11

# Login to registry
gh auth token | docker login ghcr.io -u YOUR_USERNAME --password-stdin

# Build and push
./build.sh nightly --cuda-version 12.4.0 --python-version 3.11 --push
```

See [TOKEN_SETUP.md](TOKEN_SETUP.md) for detailed authentication instructions.

## 🔄 Update Schedule

- **Nightly images**: Rebuilt every Sunday at 2 AM UTC
- **Stable images**: Rebuilt when PyTorch releases
- **Base images**: Updated as needed for system dependencies

## 📚 Image Layers

```
nvidia/cuda:12.4.0-devel-ubuntu22.04
  ↓
base (3 GB)
  ├─ System packages
  ├─ uv package manager
  └─ Environment setup
     ↓
nightly/stable (8 GB)
  ├─ Python environment
  ├─ PyTorch
  ├─ tensordict
  └─ Test dependencies
```

## 🔗 Links

- **TorchRL Repository**: https://github.com/pytorch/rl
- **Container Registry**: https://github.com/vmoens?tab=packages
- **Issues**: https://github.com/vmoens/torchrl-docker/issues

## 📄 License

MIT License - see [LICENSE](LICENSE) file.

## 🤝 Contributing

Contributions welcome! Please open an issue or PR.

## 📮 Contact

- **GitHub**: [@vmoens](https://github.com/vmoens)
- **TorchRL**: [@pytorch/rl](https://github.com/pytorch/rl)

