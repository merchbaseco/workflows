# workflows

Shared GitHub Actions for Merchbase services on the Mac mini.

`deploy-service.yml` first runs a `trigger-guard` job that holds no secrets. It fails, and every later job is skipped, unless the caller was started by `workflow_dispatch` or by a `workflow_run` whose triggering run came from a `push` to the caller's own repository. A `workflow_run` `branches: [main]` filter matches any head branch named `main`, fork pull requests included, so the filter alone does not keep production secrets away from pull request runs.

It then updates a checkout that already exists on the runner. A shallow repo is unshallowed once. It then refreshes `origin/main` and refuses any SHA that is not an ancestor of `origin/main`, including when `explicit_ref` is true. A descendant SHA is fast-forwarded. Any other SHA is applied with `git reset --keep` when `explicit_ref` is true, and skipped otherwise. Health URLs must then return `"status":"ok"` and `"revision":"<sha>"`.

The deploy job runs in the caller repository's `production` environment. Give that environment a deployment-branch policy of `main` only and store `GH_DEPLOY_AGENT_PRODUCTION_OP_TOKEN` there as an environment secret, not as a repository secret. Pull-request jobs then cannot read the token. The job fails before it touches the checkout when the environment has no token. Pass the token by name (`GH_DEPLOY_AGENT_PRODUCTION_OP_TOKEN: ${{ secrets.GH_DEPLOY_AGENT_PRODUCTION_OP_TOKEN }}`) rather than `secrets: inherit`. GitHub accepts the name even when the secret exists only in the environment, and the deploy job receives the environment's value. The caller grants `contents: read` and `packages: read`. The deploy job maps the token to `DEPLOY_AGENT_PRODUCTION_OP_TOKEN` and exposes `github.token` as `MERCHBASE_GITHUB_NPM_TOKEN` to the install and deploy commands.

This workflow does not publish packages. MerchBase no longer publishes to npm.

## Caller

The concurrency group is `<repo>-production`.

```yaml
name: Deploy
on:
  workflow_run:
    workflows: [Quality]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      ref: { description: SHA on main to deploy. Set this to roll back., required: false, type: string }
permissions: { contents: read, packages: read }
concurrency: { group: my-service-production, cancel-in-progress: false }
jobs:
  resolve:
    if: github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    outputs:
      sha: ${{ steps.target.outputs.sha }}
      explicit_ref: ${{ steps.target.outputs.explicit_ref }}
    steps:
      - id: target
        env:
          REF: ${{ github.event.inputs.ref }}
          SHA: ${{ github.event_name == 'workflow_dispatch' && github.sha || github.event.workflow_run.head_sha }}
        run: |
          set -euo pipefail
          sha="${REF:-$SHA}"; explicit_ref=false; [ -z "$REF" ] || explicit_ref=true
          printf '%s' "$sha" | grep -Eq '^[0-9a-f]{40}$' || { echo "Target must be a 40-character lowercase SHA." >&2; exit 1; }
          printf 'sha=%s\nexplicit_ref=%s\n' "$sha" "$explicit_ref" >> "$GITHUB_OUTPUT"
  deploy:
    needs: resolve
    uses: merchbaseco/workflows/.github/workflows/deploy-service.yml@v1
    secrets:
      GH_DEPLOY_AGENT_PRODUCTION_OP_TOKEN: ${{ secrets.GH_DEPLOY_AGENT_PRODUCTION_OP_TOKEN }}
    with:
      sha: ${{ needs.resolve.outputs.sha }}
      explicit_ref: ${{ needs.resolve.outputs.explicit_ref == 'true' }}
      production_checkout: /Users/me/srv/my-service
      deploy_command: bun run deploy
      # Liveness only: /health/live or /api/live. Never strict /api/health.
      # /api/health reports data freshness and can be degraded right after a deploy or downtime.
      health_urls: https://my-service.example/health/live https://my-service.example/api/live
```

## Inputs

| Input | Default | Role |
| --- | --- | --- |
| `sha` | required | 40-character lowercase commit from the caller |
| `explicit_ref` | `false` | Allow a SHA that is not a descendant of the checkout |
| `production_checkout` | required | Absolute path of the git checkout on the runner |
| `deploy_command` | required | Command run in that checkout after install |
| `install_command` | `bun install --frozen-lockfile` | Install before deploy |
| `health_urls` | required | Space-separated liveness URLs (`/health/live` or `/api/live`). Each body must include `"status":"ok"` and `"revision":"<sha>"`. Never strict `/api/health`: it reports data freshness and can be degraded right after a deploy or downtime even though the deploy is fine |
| `health_timeout_seconds` | `180` | Stop polling after this many seconds |
| `runner` | `self-hosted` | `runs-on` for the deploy job |
