# Observability — 3xtrology

> Status: **DRAFT**
> Goal: when something breaks, we know within 5 minutes and have enough
> data to fix it without SSHing into a box.

## Pillars

| Pillar | Tool (Phase 1) | Tool (Phase 2+) |
|---|---|---|
| Logs | CloudWatch Logs | + log-based metrics, retention tiers |
| Metrics | CloudWatch Metrics | + custom dashboards per service |
| Traces | AWS X-Ray | OpenTelemetry → X-Ray (keep portability) |
| Errors | CloudWatch + Sentry (free tier) | Sentry paid |
| Cost | AWS Cost Explorer, weekly report | + per-feature attribution tags |
| Uptime | CloudWatch synthetics (1 canary) | Multi-region canaries |

## Logging

- **Structured JSON only.** No `print`; backend uses `structlog`.
- Every log line has: `ts`, `level`, `request_id`, `user_id` (if auth'd
  — hashed, not email), `route`, `latency_ms`, `event`.
- Sensitive fields **never** logged: passwords, raw birth_date,
  screenshot text, AI prompt bodies. Log the *shape* (e.g.,
  `prompt_tokens=4123`), not the content.
- Log levels: `DEBUG` (dev only), `INFO` (default), `WARN`, `ERROR`.
- Retention: dev = 7d, staging = 14d, prod = 30d (extend per
  compliance later).

## Metrics — what we always want to see

### Service health
- API request rate, error rate, p50/p95/p99 latency, per route.
- DB connection pool utilization, slow query count.
- App Runner CPU/memory/restarts.

### Business
- Profiles created per day.
- Charts generated per day (Western, BaZi, synastry).
- Screenshot uploads per day, bytes stored.
- AI calls per model + per use case + per tier (free/premium).
- AI cost per day (Bedrock + Anthropic).
- Cache hit rate on `report_cache` and on Anthropic prompt cache.

### User journey
- Signup → first chart latency.
- Login → list profiles latency.
- "Empty state" rate (signed-in users with 0 profiles for > 24h).

## Tracing

- Every external call wrapped: DB query, S3 op, Bedrock invoke,
  Anthropic API call, Cognito.
- Trace ID propagated from CloudFront → App Runner → backend logs →
  AI call (where supported).
- Sampling: 10% in prod, 100% on errors.

## Alarms (CloudWatch)

| Alarm | Threshold | Action |
|---|---|---|
| 5xx rate | > 1% for 5 min | Page on-call |
| p95 latency, `/chart/natal` | > 5 s for 10 min | Page on-call |
| DB CPU | > 80% for 15 min | Page |
| AI spend | > 80% of monthly budget | Notify (not page) |
| App Runner restart loop | > 3 restarts in 10 min | Page |
| Synthetic canary | 2 consecutive failures | Page |
| Cost anomaly | > 2σ of 30d baseline | Notify |

Paging Phase 1 = email to `engineer_admin`. Phase 2 = PagerDuty.

## Dashboards

- **Ops** dashboard: latency, error rate, restarts, DB.
- **Cost** dashboard: per-day Bedrock/Anthropic/RDS/App Runner/S3.
- **Product** dashboard: signups, profiles, charts, screenshots,
  retention.
- **AI quality** dashboard: eval scores over time, cache hit rate.

Dashboards are code (CDK constructs), not console clicks.

## SLOs (proposed for Phase 2)

| Service | SLI | SLO |
|---|---|---|
| API availability | 2xx + 4xx-not-server / total | 99.5% monthly |
| Chart latency | p95 of `/chart/natal` | < 3 s |
| AI narration | success rate | 99% |
| Deploy reliability | successful staging deploys / total | 95% |

Burn-rate alerts wired once SLOs are formalized.

## Cost observability

- Tag everything: `Project=3xtrology`, `Env`, `Component`.
- Weekly cost report posted via the nightly workflow.
- Per-user AI cost attribution: log token counts + model with
  `user_id_hash`; aggregate daily into a `usage_daily` table.
- This feeds quota + (later) per-customer billing.

## Out of scope (Phase 1)

- APM beyond X-Ray.
- Full SLO/SLI engineering with error budgets.
- Distributed tracing through the frontend.
