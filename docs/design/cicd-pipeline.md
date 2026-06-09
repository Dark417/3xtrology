# CI/CD Pipeline — 3xtrology

> Status: **DRAFT**
> Tool: **GitHub Actions**, authenticating to AWS via **OIDC** (no
> long-lived keys). Deploys via **AWS CDK**.

This doc describes the **steady-state** pipeline that runs after the
one-time bootstrap in `provisioning-bootstrap.md` is done.

---

## Branch & environment mapping

| Branch | Auto-deploys to | Approval |
|---|---|---|
| feature branches (`claude/*`, `feat/*`) | nothing | — |
| PR open against `main` | **dev** (ephemeral or shared dev) | none |
| merge to `main` | **staging** | none |
| tag `vX.Y.Z` on `main` | **prod** | **manual approval gate** |

Prod always requires a human to click "approve" in the GitHub
Environments UI. No exceptions in Phase 1.

## Workflows (`.github/workflows/`)

### 1. `ci.yml` — runs on every PR

- Checkout
- Setup runtimes (Node, Python as needed)
- Lint (eslint, ruff)
- Type-check (tsc, mypy)
- Unit tests (backend + frontend + CDK)
- **CDK synth + `cdk diff`** against the dev env account — posts the
  diff as a PR comment. This is the IaC review surface.

No deploys here. PRs are read-only against AWS.

### 2. `deploy-dev.yml` — runs on PR labeled `deploy-dev`

- Assumes `GitHubDeployRole` in the dev account via OIDC.
- Builds and pushes the backend container to ECR.
- `cdk deploy --all` to dev.
- Runs DB migrations.
- Runs smoke tests against the dev URL.
- Posts the result as a PR comment.

Lets reviewers see a real running version before merging.

### 3. `deploy-staging.yml` — runs on push to `main`

- Same shape as `deploy-dev.yml`, against the staging account.
- Adds: integration test suite run against staging URL.
- Failure → automatic rollback (App Runner pins previous revision; CDK
  rollback for infra).

### 4. `deploy-prod.yml` — runs on tag `v*.*.*`

- Uses GitHub Environment `prod` → **required reviewer** = Engineer
  Admin.
- After approval: same shape as staging deploy.
- Adds: pre-deploy DB migration in a separate job so it can be retried
  independently.
- Adds: post-deploy synthetic check; on failure, alarm fires and the
  pipeline marks the deploy as failed (but doesn't auto-rollback in
  prod — humans decide, since data may have changed).

### 5. `nightly.yml` — runs on schedule

- `cdk diff` across all environments → opens an issue if drift detected.
- Dependency vulnerability scan (npm audit, pip-audit, Trivy on
  container).
- Cost report (AWS Cost Explorer query) → posts to repo discussions.

---

## Pipeline anatomy of a typical change

```
  developer
     │
     ▼
  feature branch ── PR ──┐
                          │   ci.yml: lint+test+cdk diff (always)
                          │
                          ├── (optional) label `deploy-dev`
                          │      → deploy-dev.yml runs
                          │
                          ▼
                       merge to main
                          │   deploy-staging.yml runs
                          ▼
                       smoke + integ tests on staging
                          │
                          ▼
                       Engineer cuts tag v1.4.0
                          │   deploy-prod.yml runs
                          ▼
                       awaits manual approval
                          │
                          ▼
                       prod deploy → synthetic check
```

## CDK Pipelines (Phase-2 upgrade)

Once stable, migrate to **CDK Pipelines** (self-mutating pipeline that
lives in CodePipeline + CodeBuild *inside* AWS). Benefits:
- Pipeline-as-code with the rest of the infra.
- Pipeline updates itself when its own source changes.
- Stronger isolation than GitHub Actions (no third-party in the path).

Trade-off: more AWS-specific, slower iteration than GitHub Actions.
Keep GitHub Actions for **Phase 1**; reconsider at Phase 2.

## Required GitHub repo settings

- Branch protection on `main`: PR required, status checks required
  (`ci.yml`), no force-push, no direct push.
- Environments: `dev` (no reviewer), `staging` (no reviewer),
  `prod` (required reviewer = Engineer Admin).
- Repository variables: `AWS_DEPLOY_ROLE_ARN_{DEV,STAGING,PROD}`,
  `AWS_REGION`.
- No repository secrets containing AWS keys. (OIDC eliminates them.)

## Rollback strategy

| Layer | Mechanism |
|---|---|
| App container | App Runner pins previous image; redeploy old tag = instant rollback |
| Frontend | CloudFront serves previous S3 version; S3 bucket has versioning enabled |
| Schema migrations | Forward-only; destructive changes use expand → migrate → contract across 3 deploys |
| Infra | `cdk deploy` previous git commit |

## Anti-patterns (don't do)

- Console click-deploys to prod "just this once."
- Sharing long-lived IAM user keys with CI.
- Squashing the `cdk diff` step "to save time."
- Cross-environment resource sharing (one bucket for dev+staging).
- Pipeline scripts living outside version control.
