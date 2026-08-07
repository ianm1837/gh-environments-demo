# gh-environments-demo

Sandbox for GitHub Actions **environments** and manual approval gates.

`.github/workflows/release.yml` runs three jobs:

| Job | Environment | Gate |
|---|---|---|
| `build` | none | none |
| `deploy-staging` | `staging` | none, deploys automatically |
| `deploy-production` | `production` | required reviewer, the run pauses |

Each environment holds its own `DEPLOY_TOKEN` secret and `TARGET_HOST` variable.
The same workflow file reads `secrets.DEPLOY_TOKEN` in both deploy jobs and gets a
different value in each, because the value is scoped to the job's environment.

Start a run:

```bash
gh workflow run release.yml -f version=1.2.3
```

Approve the paused production job:

```bash
gh run view --web
```
