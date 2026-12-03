# Cloudflare Workers Builds Deployment Sync

Sync [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) results to [GitHub Deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/view-deployment-history).

This action records deployment results without performing builds or deployments itself.

## Usage

Add the following workflow to your repository's default branch.

```yaml
name: Record deployment

on:
  check_run:
    types: [completed]

permissions:
  deployments: write

jobs:
  record:
    # Cloudflare Workers and Pages GitHub App ID
    if: github.event.check_run.app.id == 85455
    runs-on: ubuntu-latest
    steps:
      - uses: snow-actions/cloudflare-workers-builds-deployment-sync@v1.0.0
```

The job filters check runs by the [Cloudflare Workers and Pages GitHub App](https://github.com/apps/cloudflare-workers-and-pages) ID (`85455`) to avoid starting a runner for unrelated checks.

No additional secrets or Cloudflare API tokens are required.

For secure and reproducible action dependency resolution, use a [workflow dependency lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles).

## Inputs

All inputs are optional.

| Input | Description | Default |
| --- | --- | --- |
| `worker-name` | Name of the Worker to sync. | All Workers |
| `production-branch` | Production branch configured in Workers Builds. | Repository default branch |
| `production-url` | URL of the production deployment. | Repository homepage |
| `production-environment` | GitHub deployment environment name for production builds. | `production` |
| `preview-environment` | GitHub deployment environment name for preview builds. | `preview` |

### Custom configuration

```yaml
- uses: snow-actions/cloudflare-workers-builds-deployment-sync@v1.0.0
  with:
    worker-name: my-worker
    production-branch: release
    production-url: https://example.com/
    production-environment: Production
    preview-environment: Preview
```

### Disabling preview deployments

Set `preview-environment` to an empty string to skip syncing preview builds.

```yaml
- uses: snow-actions/cloudflare-workers-builds-deployment-sync@v1.0.0
  with:
    preview-environment: ''
```

Similarly, set `production-environment` to an empty string to skip syncing production builds.

These settings do not affect Cloudflare Workers Builds itself.

## Behavior

The action processes completed check runs from Cloudflare Workers Builds and creates a GitHub deployment for the commit associated with each check run.

### Environments

| Branch | Environment | Production | Transient |
| --- | --- | --- | --- |
| Production branch | `production-environment` | Yes | No |
| Other branches | `preview-environment` | No | Yes |

The production branch determines the deployment type regardless of the environment name.

Deployments from multiple Workers share the same environments unless configured otherwise.

### Deployment statuses

| Check run conclusion | Deployment state |
| --- | --- |
| `success` | `success` |
| `failure` | `failure` |
| `timed_out` | `failure` |

Other check run conclusions are ignored.

Each processed check run creates a new deployment record.

### Deployment URLs

- Production: the `production-url` input or the repository homepage.
- Preview: the Preview Alias URL reported in the check run summary.

If no environment URL is available, it is omitted.

The deployment log URL points to the Cloudflare Workers Builds details page.
