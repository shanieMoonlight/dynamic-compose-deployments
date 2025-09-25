# Copilot Instructions

This is a **Docker deployment orchestration repository** for the "movies" application stack, designed around dynamic image resolution and template-based Docker Compose generation.

## Architecture Overview

The core pattern is **template-driven deployment**: Docker Compose files are generated from templates by substituting image placeholders with the latest resolved image references (preferring digests over tags for immutability).

### Key Components

- **`.github/actions/render-compose/`** - Custom GitHub Action that renders `docker-compose.yml` from templates
- **`.github/templates/movies/`** - Contains `docker-compose.template.yml` and `services.json` configuration
- **`.github/scripts/get-latest-tag.sh`** - Resolves latest Docker image tags/digests from Docker Hub
- **`.github/workflows/`** - Multiple deployment triggers (manual, automated on new images)

### Data Flow

1. `services.json` defines services with `{name, repo, placeholder}` mappings
2. `get-latest-tag.sh` queries Docker Hub API to find latest tags (preferring timestamp format `yyyyMMdd_HHMMSS`)
3. Template placeholders like `IMAGE_PLACEHOLDER_movies-api` get replaced with resolved image references
4. Final `docker-compose.yml` is deployed via SSH to remote host

## Critical Patterns

### Image Resolution Strategy
- **Digest-first**: Script attempts to resolve Docker Content-Digest for immutable deployments
- **Timestamp preference**: Selects tags matching `[0-9]{8}_[0-9]{6}` pattern over semantic versions
- **Authentication**: Supports Docker Hub credentials for private repos and higher rate limits

### Workflow Architecture
- **Reusable workflow pattern**: `movies-deploy-reusable.yml` is the core deployment logic
- **Multiple triggers**: Manual dispatch, repository dispatch on new images
- **State persistence**: Creates `state/*.json` files tracking resolved images for debugging

### Template System
```yaml
# .github/templates/movies/docker-compose.template.yml
services:
  movies-api:
    image: IMAGE_PLACEHOLDER_movies-api  # Gets replaced by render-compose action
```

```json
# .github/templates/movies/services.json  
{
  "services": [
    {"name": "movies-api", "repo": "shaneyboy/movies-api", "placeholder": "IMAGE_PLACEHOLDER_movies-api"}
  ]
}
```

## Development Workflows

### Manual Deployment
```bash
# Trigger via GitHub UI or:
gh workflow run "Movies - Deploy Manual"
```

### Adding New Services
1. Add service entry to `.github/templates/movies/services.json`
2. Add corresponding placeholder in `.github/templates/movies/docker-compose.template.yml`
3. The render-compose action handles the rest automatically

### Testing Image Resolution Locally
```bash
# Test the tag resolution script
DOCKER_USERNAME="user" DOCKERHUB_TOKEN="token" ./.github/scripts/get-latest-tag.sh shaneyboy/movies-api
```

### Required Secrets
- `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` - For Docker Hub API access
- `DEPLOY_HOST` / `DEPLOY_USER` / `DEPLOY_SSH_KEY` - For remote deployment via SSH

## Project-Specific Conventions

- **No hardcoded image tags** - All images resolved dynamically at deployment time
- **SSH-based deployment** - Direct docker-compose commands on remote host via SSH
- **State tracking** - Each deployment creates JSON files showing exactly which images were used
- **Error handling** - Scripts use `set -euo pipefail` and comprehensive validation
- **Modular design** - Template system allows easy addition of new application stacks beyond "movies"

The repository structure suggests this is designed to be a **centralized deployment hub** that can orchestrate multiple application stacks using the same template-driven pattern.