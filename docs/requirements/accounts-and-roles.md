# Accounts & Roles — 3xtrology

> Status: **DRAFT**
> Scope: Both **AWS-side** operator roles (who can deploy/change infra)
> and **app-side** end-user roles (who can do what in the product).
> Phase 1 ships a minimal subset; Phase 2–3 expand it.

---

## A. AWS / Operator roles (infrastructure side)

### Phase 1 (now)

| Role | Who | Capabilities |
|---|---|---|
| **Account Owner / Engineer Admin** | Founder / first engineer (you) | Full admin on the AWS account. Can run IaC, deploy, rotate secrets, manage IAM. Break-glass access. |
| **CI Deploy Role** | GitHub Actions (assumed via OIDC) | Scoped IAM role: deploy CDK stacks, push to ECR, update App Runner, run DB migrations. **No console login.** |

That's it for Phase 1. One human, one automated principal.

### Phase 2

| Role | Capabilities |
|---|---|
| **Engineer Admin** (multiple) | Same as Phase-1 owner. SSO-backed. |
| **Engineer Developer** | Deploy to **dev/staging**. Read prod. No write to prod IAM/secrets. |
| **Read-Only Auditor** | Read everything (logs, configs, billing). Write nothing. |
| **Billing Admin** | Manage AWS billing & cost alerts. No infra writes. |

### Phase 3 (mature)

Add:
- **On-call Responder** — temporary elevated access via break-glass
  process (time-bound, audited).
- **Data Operator** — restricted access to RDS for support tasks; no
  IAM/infra writes.
- **Security Reviewer** — read all + manage GuardDuty/SecurityHub.

### Operator-role principles

- AR-O1 Humans authenticate via SSO (AWS IAM Identity Center) once
  Phase 2 begins. No IAM users with long-lived keys, ever.
- AR-O2 All deploys to prod go through CI. Humans deploying directly
  to prod is a Phase-1-only allowance, removed in Phase 2.
- AR-O3 Every privileged action is logged (CloudTrail) and retained.

---

## B. App / End-user roles (product side)

### Phase 1 (now)

| Role | Capabilities |
|---|---|
| **User** | Register, log in, manage own profile, save other-person profiles, generate astrology + 八字 reports for any profile they own, upload screenshots tied to their profiles. |

Single role. Keep it boring.

### Phase 2

| Role | Capabilities |
|---|---|
| **User** | (as above) |
| **Premium User** | Higher AI quota, advanced reports, relationship analysis (FR-6). |
| **Support Operator** | Read-only access to a user's profile *with that user's consent token* — for troubleshooting. Cannot see raw birth data without consent. |
| **Content Editor** | Edit the astrology/八字 **reference tables** (`ref_western`, `ref_bazi`) through an admin UI. Cannot see user data. |

### Phase 3 (mature)

Add:
- **Astrology Expert / Reviewer** — can publish curated interpretations
  and review AI-generated narratives.
- **Community Moderator** (if social features ship) — moderate shared
  content; cannot see private birth data.
- **Org Admin** (if B2B/coach tier ships) — manage a team of users
  under one org account; see only what users in the org share.
- **Tenant / Org** entity model — for coach-and-client style usage.

### End-user-role principles

- AR-U1 Least privilege: a role gets data access *only* to what its job
  needs. Content Editor never sees user PII.
- AR-U2 Role changes are audit-logged.
- AR-U3 Cross-role access (e.g., Support reading a user's profile) is
  **consent-gated** and time-bound.
- AR-U4 The default role on signup is `User`. Promotions require an
  explicit action by an Engineer Admin or via a productized flow
  (e.g., Stripe webhook → Premium).

---

## C. Identity & permission storage

- AR-C1 AWS-side identities: **IAM Identity Center** (SSO) for humans,
  **IAM roles** for services and CI.
- AR-C2 App-side identities: **Cognito User Pool** (default
  recommendation). Role stored as a Cognito **group** + mirrored in the
  app DB for fast joins.
- AR-C3 Authorization checks live in the backend, never in the
  frontend alone. Frontend may *hide* UI; backend *enforces*.
