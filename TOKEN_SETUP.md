# GitHub Token Setup for Container Registry

Quick guide for setting up authentication to push Docker images to GitHub Container Registry.

## Required Token Scopes

To push images to `ghcr.io`, you need a GitHub Personal Access Token (PAT) with these scopes:

### Essential Scopes:
- ✅ **`write:packages`** - Upload packages to GitHub Container Registry
- ✅ **`read:packages`** - Download packages from GitHub Container Registry

### Optional Scopes:
- **`delete:packages`** - Delete packages (useful for cleanup)
- **`repo`** - Only if you want the token to access private repositories

## Step-by-Step: Create Token

### 1. Navigate to Token Creation
Go to: https://github.com/settings/tokens/new

Or manually:
- Click your profile picture → Settings
- Scroll down to "Developer settings" (bottom left)
- Click "Personal access tokens" → "Tokens (classic)"
- Click "Generate new token" → "Generate new token (classic)"

### 2. Configure Token

**Note (name)**: `TorchRL Docker Images`

**Expiration**: 
- Recommended: 90 days (more secure)
- Alternative: No expiration (convenient, less secure)

**Select scopes**:
```
☐ repo
☐ workflow
☐ write:packages    ← ✅ CHECK THIS
  ☐ read:packages   ← Automatically included
☐ delete:packages   ← ✅ CHECK THIS (optional)
☐ admin:org
☐ admin:public_key
...
```

### 3. Generate and Copy Token

1. Scroll down and click "Generate token"
2. **IMMEDIATELY COPY THE TOKEN** - You won't see it again!
   - Token format: `ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
3. Store it securely (see below)

## Storing Your Token

### Option 1: Environment Variable (Temporary)
```bash
# For current session only
export GITHUB_TOKEN="ghp_your_token_here"

# Verify
echo $GITHUB_TOKEN
```

### Option 2: File (Persistent)
```bash
# Save to file
echo "ghp_your_token_here" > ~/.github_token

# Secure the file
chmod 600 ~/.github_token

# Use it
cat ~/.github_token | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

### Option 3: Password Manager (Most Secure)
Store in 1Password, LastPass, etc. and copy when needed.

### Option 4: GitHub CLI (Easiest)
```bash
# Install GitHub CLI (if not installed)
brew install gh  # macOS
# or: sudo apt install gh  # Linux

# Authenticate once
gh auth login

# Use anytime
gh auth token | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

## Using the Token

### Login to GitHub Container Registry

```bash
# Method 1: Environment variable
echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_USERNAME --password-stdin

# Method 2: From file
cat ~/.github_token | docker login ghcr.io -u YOUR_USERNAME --password-stdin

# Method 3: GitHub CLI
gh auth token | docker login ghcr.io -u YOUR_USERNAME --password-stdin

# Method 4: Interactive (not recommended for scripts)
docker login ghcr.io -u YOUR_USERNAME
# Then paste token when prompted for password
```

**Replace `YOUR_USERNAME`** with your GitHub username!

### Verify Login
```bash
docker pull ghcr.io/YOUR_USERNAME/torchrl-ci:nightly-cuda12.4-py3.11-latest || echo "Not built yet"
```

## Troubleshooting

### Error: "unauthorized: unauthenticated"

**Cause**: Not logged in or token expired

**Solution**:
```bash
# Check if logged in
docker logout ghcr.io

# Login again
echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

### Error: "denied: permission_denied"

**Cause**: Token missing `write:packages` scope

**Solution**:
1. Go to https://github.com/settings/tokens
2. Click on your token
3. Check that `write:packages` is selected
4. If not, regenerate token with correct scopes

### Error: "no basic auth credentials"

**Cause**: Token not passed correctly

**Solution**:
```bash
# Make sure to pipe the token
echo "ghp_your_token" | docker login ghcr.io -u YOUR_USERNAME --password-stdin

# NOT this (won't work):
docker login ghcr.io -u YOUR_USERNAME -p $GITHUB_TOKEN
```

### Package Not Found After Push

**Cause**: Package visibility is private

**Solution**:
1. Go to https://github.com/YOUR_USERNAME?tab=packages
2. Click on the package
3. Click "Package settings" (bottom right)
4. Scroll down to "Danger Zone"
5. Click "Change visibility" → "Public"

## GitHub Actions (No Token Needed!)

The provided workflow (`.github/workflows/build-images.yml`) automatically uses `GITHUB_TOKEN` with the right permissions. No setup needed!

```yaml
permissions:
  contents: read
  packages: write  # ← This gives push access
```

## Security Best Practices

### ✅ DO:
- Use tokens with minimal required scopes
- Set expiration dates (90 days recommended)
- Store tokens securely (password manager, encrypted file)
- Rotate tokens regularly
- Use different tokens for different purposes

### ❌ DON'T:
- Commit tokens to git repositories
- Share tokens via email/Slack
- Use tokens with `repo` scope unless needed
- Store tokens in plain text files in project directories
- Use the same token for everything

## Token Permissions Summary

| Scope | Required? | Purpose |
|-------|-----------|---------|
| `write:packages` | **YES** | Push images to registry |
| `read:packages` | **YES** | Pull images (auto-included) |
| `delete:packages` | Optional | Delete old images |
| `repo` | NO | Not needed for public images |
| `workflow` | NO | Only for workflow modifications |

## Quick Reference

### Create Token
```
https://github.com/settings/tokens/new
→ Scopes: write:packages, read:packages
→ Generate token
→ Copy token (ghp_xxx...)
```

### Login
```bash
echo "ghp_xxx..." | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

### Push
```bash
docker push ghcr.io/YOUR_USERNAME/torchrl-ci:TAG
```

---

**Need Help?**
- GitHub Docs: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- Token Settings: https://github.com/settings/tokens

