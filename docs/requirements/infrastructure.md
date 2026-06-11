# Infrastructure Requirements — 3xtrology

> Status: **DRAFT**
> Scope: AWS cloud infrastructure for the 3xtrology web app.
> Approach: **Infrastructure as Code only**. No console click-ops for
> anything in the production path. The AWS Console is for *reading*
> (debugging, dashboards); writes happen through IaC + CI/CD.

## 1. Workloads to host

| ID | Component | Type |
|---|---|---|
| IR-1.1 | Frontend (web UI) | Static site (SPA) or SSR app |
| IR-1.2 | Backend API | Containerized HTTP service |
| IR-1.3 | Relational database | Managed Postgres |
| IR-1.4 | Document storage | Object store (user-uploaded screenshots, chart PDFs) |
| IR-1.5 | AI inference | AWS **Bedrock** (Claude models) |
| IR-1.6 | External AI | Anthropic **Claude API** (direct, where Bedrock isn't enough) |
| IR-1.7 | Auth | Managed identity provider |
| IR-1.8 | Background jobs (later) | Queue + worker |

## 2. Environments

- IR-2.1 Three logical environments: **dev**, **staging**, **prod**.
- IR-2.2 Each environment lives in its own AWS account *or* its own
  isolated VPC + resource prefix. Decision deferred — see open
  questions.
- IR-2.3 Environments are produced from the **same IaC code** with
  different parameter sets. No environment-specific branches in IaC.

## 3. Non-functional infra requirements

- IR-3.1 **Pure code IaC.** AWS CDK (TypeScript) is the chosen tool.
  Justification: type-safe, testable, friendly to AI-assisted
  development, first-class AWS support. Alternative considered:
  Terraform (open if multi-cloud becomes a requirement).
- IR-3.2 **No secrets in code or git.** All secrets in AWS Secrets
  Manager or SSM Parameter Store, referenced by ARN from IaC.
- IR-3.3 **No long-lived AWS keys in CI.** GitHub Actions authenticates
  to AWS via **OIDC + IAM role assumption**.
- IR-3.4 **Tagged everything.** `Project=3xtrology`, `Env=<env>`,
  `Owner=<team>`, `CostCenter=<x>`.
- IR-3.5 **Reproducible.** A fresh AWS account can be brought to a
  running staging environment by running the bootstrap + deploy
  scripts. No undocumented manual steps.
- IR-3.6 **Cost-conscious for prototype.** Default to serverless /
  scale-to-zero where reasonable (App Runner, Aurora Serverless v2,
  S3, Bedrock pay-per-token). Reserved capacity is a Phase-3 concern.
- IR-3.7 **Observable.** CloudWatch logs + metrics for every service.
  Structured JSON logging from the backend.

## 4. Data classification

| Data | Sensitivity | Storage |
|---|---|---|
| Birth data (date/time/place) | Personal — high | RDS, encrypted at rest |
| Screenshots uploaded by users | Personal — high | S3, encrypted, private bucket, signed-URL access |
| Auth credentials | Critical | Cognito / managed IdP |
| AI prompt/response logs | Sensitive | CloudWatch, restricted retention |
| Reference astrology tables | Public | RDS (same DB, separate schema) |

## 5. Compliance & retention (Phase 2+)

- IR-5.1 User can request export and deletion of their data
  (GDPR-aligned).
- IR-5.2 Backups retained 30 days (prod), 7 days (staging), 0 (dev).
- IR-5.3 PII encrypted at rest (KMS-managed keys) and in transit (TLS
  everywhere).

## 6. Open questions

- Single AWS account with env-isolated VPCs, **or** AWS Organizations
  with one account per env? (Cost vs blast-radius tradeoff.)
- Cognito vs Auth0 vs custom JWT? Default recommendation: **Cognito**
  (native, cheap, OIDC-compatible).
- Frontend hosting: CloudFront + S3 (SPA) vs App Runner (SSR)? Depends
  on frontend stack choice (still open in `architecture.md`).
- Bedrock region availability for chosen Claude model.
