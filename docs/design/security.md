# Security Design — 3xtrology

> Status: **DRAFT**
> Scope: app-layer security + threat model. Infra-layer security lives
> in `aws-architecture.md` and `infrastructure.md`.

## Threat model (STRIDE-ish, abbreviated)

| Threat | Asset | Mitigation |
|---|---|---|
| Unauthorized read of another user's profiles | Birth data, screenshots | Cognito JWT auth + owner-scoped queries; integration test enforces 403 |
| Stolen JWT | User session | Short token TTL (1h); refresh via Cognito; revoke on password change |
| SQL injection | Postgres | SQLAlchemy parameterized queries only; no raw string SQL |
| SSRF via geocoder URL | Backend → internet | Use AWS Location Service (no user-controlled URLs) |
| Prompt injection via screenshot text or paste-and-parse input | LLM, downstream actions | Treat all user/screenshot text as untrusted; the model has only read-only tools; never let model output execute code |
| Exfiltration of ref tables | Business data | ref tables aren't secret — interpretations are commodity. Skip. |
| Exfiltration of birth data via AI logs | PII | Disable vendor logging; Bedrock in-region only; redact dates → tuples before logging |
| Malicious file upload (XSS via SVG, ZIP bomb) | S3 / clients | Only image content-types allowed; size cap 10 MB; scan extension + magic bytes; serve via signed URL with `Content-Disposition: attachment` |
| Cross-tenant cache poisoning | report_cache | `params_hash` includes `owner_user_id` and `profile_id`; cache key is per-profile |
| Account takeover | User account | Cognito enforces MFA option; password policy ≥ 12 chars; rate-limit login |
| Replay/forgery on Stripe webhook | Billing | Verify Stripe signature; idempotency keys; reject events > 5 min old |

## AuthN / AuthZ

- **AuthN**: Cognito User Pool. From MVP 2, JWT-only on the API. No
  cookies for the API layer (SPA sends Authorization header).
- **AuthZ**: every endpoint resolves the caller's `user_id` from the
  JWT and joins on `owner_user_id` server-side. Frontend hides UI;
  backend enforces.
- **Service-to-service**: IAM roles (App Runner → S3, Bedrock,
  Secrets Manager). No service shares an IAM principal with humans.
- **Admin endpoints**: gated by Cognito group membership
  (`content_editor`, `engineer_admin`), checked server-side.

## Secrets

- All in AWS Secrets Manager / SSM Parameter Store.
- Backend reads at startup; no plaintext on disk after.
- `.env.example` in repo lists variable names; `.env` is gitignored.
- Repo scan in CI (trufflehog or similar) blocks PRs with detected
  secrets.

## Encryption

- **At rest**: RDS encrypted (KMS), S3 bucket encrypted (SSE-S3 minimum,
  SSE-KMS for screenshots).
- **In transit**: TLS 1.2+ everywhere. HSTS on CloudFront. Internal
  VPC traffic also over TLS where the service supports it (RDS yes).
- **Field-level** (Phase 3): encrypt `birth_time` + `birth_date` with a
  KMS-derived key per user, so a DB dump alone isn't enough.

## Privacy

- Data minimization: we don't ask for legal names, exact addresses, or
  phone numbers. Birth place is **city-level**, not street.
- Screenshot raw text never logged to vendor logs (see
  `ai-integration.md`).
- Deletion (F-113): purges users, profiles (hard delete), report_cache,
  screenshots (S3 objects + extractions), Cognito user. Audit log of
  the deletion is retained 90 days, then purged.
- Export (F-112): JSON dump emailed via signed S3 URL, expires 7 days.

## Content safety

- LLM responses filtered through a "no medical/legal/financial advice"
  rubric. Astrology is entertainment-flavored; we don't predict death,
  diagnose, or give legal advice.
- Screenshot extraction may surface third-party content (the other
  person in the chat). We flag and don't store identifiable third-party
  data beyond what's needed for the analysis result.

## CI / supply chain

- Dependabot (or Renovate) for dependency updates.
- `pip-audit`, `npm audit`, `trivy` on container in CI.
- Container base image pinned by digest; rebuild weekly.
- Branch protection on `main`: required reviews, required status checks,
  signed commits encouraged (not required Phase 1).

## Incident response (Phase 2+)

- On-call rotation (one person Phase 2, two Phase 3).
- Severity levels SEV1–SEV3 with response SLAs.
- Postmortem template in `docs/runbooks/`.

## Out of scope (Phase 1)

- Full SOC 2 / ISO 27001 — Phase 3 / MVP 5.
- WAF tuning beyond CloudFront defaults — Phase 2.
- Bug bounty — Phase 3.
