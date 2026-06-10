# AWS Architecture — 3xtrology

> Status: **DRAFT**
> Target style: **serverless-leaning SaaS**, easy to stand up for a
> prototype, scales without re-architecting for a mature product.

## Picked stack (recommendations, open to revision)

| Layer | Choice | Why |
|---|---|---|
| IaC | **AWS CDK (TypeScript)** | Pure code, type-safe, testable, AI-friendly |
| Frontend hosting | **CloudFront + S3** (SPA) | Cheap, scale-to-zero, global |
| Backend API | **AWS App Runner** (container) | Git-push-to-deploy feel, no cluster to manage, scales to zero in dev |
| Relational DB | **Aurora Serverless v2 (Postgres)** | Postgres compatibility, scales 0.5→N ACU automatically |
| Object storage | **S3** (private bucket, signed URLs) | Screenshots, exports, backups |
| Auth | **Cognito User Pool** | Native, cheap, OIDC, group-based roles |
| AI — primary | **Bedrock** (Claude via Bedrock) | In-VPC, IAM-scoped, no extra secret to manage |
| AI — overflow | **Claude API** (direct) | For features/models not yet on Bedrock |
| Secrets | **Secrets Manager** + **SSM Parameter Store** | KMS-encrypted, IaC-referenced |
| Observability | **CloudWatch Logs + Metrics**, X-Ray for traces | Default AWS path; swap to Datadog later if needed |
| Edge / DNS | **Route 53 + ACM + CloudFront** | Standard |
| CI/CD | **GitHub Actions** → AWS via **OIDC** | No long-lived keys |

## Architecture diagram (textual)

```
                    ┌──────────────────────┐
                    │   Route 53 (DNS)     │
                    └──────────┬───────────┘
                               │
                  ┌────────────┴────────────┐
                  │       CloudFront         │
                  └────┬────────────────┬────┘
                       │                │
              ┌────────▼──────┐  ┌──────▼─────────┐
              │  S3 (SPA)     │  │  App Runner    │
              │  static site  │  │  backend API   │
              └───────────────┘  └──────┬─────────┘
                                        │
            ┌───────────────┬───────────┼──────────────┬────────────┐
            ▼               ▼           ▼              ▼            ▼
       ┌─────────┐    ┌──────────┐ ┌─────────┐  ┌──────────┐  ┌──────────┐
       │ Cognito │    │ Aurora   │ │   S3    │  │ Bedrock  │  │ Claude   │
       │ (auth)  │    │ Postgres │ │ uploads │  │ (Claude) │  │ API      │
       │         │    │ Serv. v2 │ │ bucket  │  │          │  │ (direct) │
       └─────────┘    └──────────┘ └─────────┘  └──────────┘  └──────────┘
                                                      ▲
                                                      │ IAM role, no key
                          GitHub Actions ─ OIDC ──────┘
                                  │
                                  ▼
                       (deploys all of the above via CDK)
```

## Network

- One VPC per environment.
- Two private subnets (RDS, App Runner VPC connector).
- Two public subnets (NAT/ALB if needed; App Runner doesn't strictly
  require them).
- App Runner reaches Aurora via **VPC connector** (private).
- All egress to Bedrock/Claude API goes through a NAT gateway (or
  VPC endpoint for Bedrock where available).

## Stacks (CDK layout)

Split the CDK app into composable stacks so each can deploy
independently:

```
infra/
  bin/
    app.ts                 ← entry point, wires stacks per env
  lib/
    network-stack.ts       ← VPC, subnets, security groups
    data-stack.ts          ← Aurora Serverless v2, S3 buckets, secrets
    auth-stack.ts          ← Cognito User Pool + groups
    api-stack.ts           ← App Runner service, IAM role for Bedrock/S3
    frontend-stack.ts      ← S3 + CloudFront + ACM cert
    observability-stack.ts ← CW dashboards, alarms, log retention
    ci-stack.ts            ← GitHub OIDC provider + deploy role
  config/
    dev.ts | staging.ts | prod.ts
```

## Cost posture (prototype)

- Aurora Serverless v2 min ACU = 0.5 in dev/staging.
- App Runner min instances = 0 in dev, 1 in prod.
- CloudFront + S3 ≈ pennies until real traffic.
- Bedrock & Claude API are pay-per-token — gated by app-side quota.
- Estimated idle prototype cost: **~$30–60/month** (mostly Aurora min
  ACU, NAT gateway hours, Route 53 hosted zone). NAT can be replaced
  with VPC endpoints to cut further.

## Out of scope (Phase 1)

- Multi-region, DR, blue/green at infra layer, WAF rules beyond
  CloudFront defaults, dedicated bastion.
