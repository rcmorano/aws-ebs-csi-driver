# Docker Build and Push Workflow

## Overview
The `docker-build-push.yaml` GitHub Actions workflow automatically builds and pushes Docker images for the AWS EBS CSI Driver to GitHub Container Registry (ghcr.io).

## Features

### Multi-Platform Support
The workflow builds images for the following platforms:
- **Linux AMD64** (Amazon Linux 2023)
- **Linux ARM64** (Amazon Linux 2023)
- **Windows AMD64** (LTSC 2019)
- **Windows AMD64** (LTSC 2022)

### Triggers
The workflow runs on:
- **Push to main/master branch**: Builds and pushes images with branch name and commit SHA tags
- **Pull Requests**: Builds images only (no push) for validation
- **Tag Push (v*)**: Builds and pushes images with semantic version tags
- **Manual Dispatch**: Can be triggered manually from GitHub Actions UI

### Image Tagging Strategy
Images are tagged with:
- Commit SHA (e.g., `sha-abc123`)
- Branch name (e.g., `main`)
- Version tags for releases (e.g., `v1.55.0`, `1.55`)
- `latest` tag for the default branch
- Platform-specific tags (e.g., `v1.55.0-linux-amd64-al2023`)

### Multi-Arch Manifest
After building all platform-specific images, the workflow creates a multi-arch manifest that allows users to pull the appropriate image for their platform automatically.

## Usage

### Pulling Images
```bash
# Pull the latest image (multi-arch manifest)
docker pull ghcr.io/OWNER/REPO:latest

# Pull a specific version
docker pull ghcr.io/OWNER/REPO:v1.55.0

# Pull a platform-specific image
docker pull ghcr.io/OWNER/REPO:v1.55.0-linux-amd64-al2023
```

Replace `OWNER/REPO` with your actual GitHub repository path (e.g., `rcmorano/aws-ebs-csi-driver`).

### Permissions
The workflow requires:
- `contents: read` - To checkout the repository
- `packages: write` - To push images to GitHub Container Registry

## Workflow Jobs

### 1. build-and-push
Builds Docker images for all platforms in parallel using a matrix strategy. Each platform-specific image is built and pushed to the registry with a unique tag.

**Steps:**
1. Checkout code
2. Set up QEMU (for Linux cross-platform builds)
3. Set up Docker Buildx
4. Login to GitHub Container Registry
5. Extract metadata for tagging
6. Build and push platform-specific image

### 2. create-manifest
Creates and pushes a multi-arch manifest after all platform images are built.

**Steps:**
1. Checkout code
2. Set up Docker Buildx
3. Login to GitHub Container Registry
4. Create manifest list combining all platform images
5. Push unified manifest
6. Optionally create and push `latest` tag for default branch

## Configuration

### Environment Variables
- `REGISTRY`: GitHub Container Registry URL (ghcr.io)
- `IMAGE_NAME`: Full repository name (automatically set to `${{ github.repository }}`)

### Build Arguments
- `VERSION`: The version being built (from git tag or commit SHA)

### Cache
The workflow uses GitHub Actions cache to speed up subsequent builds:
- `cache-from: type=gha` - Load cache from GitHub Actions cache
- `cache-to: type=gha,mode=max` - Save cache to GitHub Actions cache

## Viewing Built Images
Images are visible in the GitHub Container Registry at:
```
https://github.com/OWNER/REPO/pkgs/container/REPO
```

## Notes
- Pull requests only build images without pushing them (for validation)
- Windows images require Windows containers runtime to run
- The manifest list enables automatic platform selection when pulling images
- Each platform-specific image is tagged separately for direct access if needed
- The workflow uses GitHub's built-in GITHUB_TOKEN for authentication

## Troubleshooting

### Build Failures
- Check the workflow logs in the Actions tab
- Verify the Dockerfile targets match the matrix configuration
- Ensure all required base images are accessible

### Authentication Issues
- The workflow uses GITHUB_TOKEN which is automatically provided
- Ensure the repository has packages write permission enabled
- Check that the workflow has the correct permissions in the YAML

### Manifest Creation Failures
- Ensure all platform-specific builds completed successfully
- Verify the image tags match exactly in the manifest creation step
- Check Docker manifest command syntax

## Related Documentation
- [Docker Installation](install.md)
- [Driver Options](options.md)
- [Dockerfile](../Dockerfile)
