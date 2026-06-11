# TASKS — 3xtrology

> Actionable task list, broken down from features in `DESIGN.md` and
> phased per `PLAN.md`. Each task has a stable **T-ID**, a status, the
> related F-ID(s), and an MVP target.
>
> Status legend: `TODO` · `WIP` · `BLOCKED` · `DONE`
>
> Convention: open a PR per task (or small task group). PR description
> references the T-ID(s) it closes.

---

## MVP 0 — Local prototype

### Foundations

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-001 | ~~Decide astrology library~~ → **pyswisseph approved** (see `docs/design/astrology-engine.md`) | F-20 | DONE |
| T-002 | ~~Decide BaZi library~~ → **lunar-python approved** | F-40 | DONE |
| T-009 | Purchase Swiss Ephemeris Professional License + legal review of SaaS tier — **MVP-2 launch blocker** | F-20 | BLOCKED (due before MVP 2) |
| T-003 | Scaffold Python backend (FastAPI) project structure under `backend/` | — | TODO |
| T-004 | Scaffold frontend (React + Vite) project under `frontend/` | — | TODO |
| T-005 | Set up SQLite with a migration tool (alembic) | — | TODO |
| T-006 | Add `make run` / `make test` / `make lint` for the whole repo | — | TODO |
| T-007 | Pin runtime versions (Python 3.12, Node 20) + lockfiles | — | TODO |
| T-008 | Add ruff + eslint + prettier + mypy configs | — | TODO |

### Astrology engine

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-010 | Adapter module `astro.western` exposing `compute_natal(birth_dt, lat, lon, tz, house_system) -> NatalChart` | F-20 | TODO |
| T-011 | NatalChart dataclass: bodies, signs, degrees, houses, retrograde | F-20, F-26 | TODO |
| T-012 | Aspect calculator with orb table (configurable) | F-22 | TODO |
| T-013 | House system support for Placidus first; design interface for future systems | F-23 | TODO |
| T-014 | Fixture suite: 10 known-good charts (incl. Steve Jobs, Albert Einstein, fixture from 测测 screenshots) | F-20 | TODO |
| T-015 | Unit tests asserting parity with fixtures to ≤ 0.1° | F-20 | TODO |

### BaZi engine

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-020 | Adapter `astro.bazi.compute_pillars(birth_dt, tz) -> BaZiChart` | F-40 | TODO |
| T-021 | Pillar dataclass: 年/月/日/时 with 天干, 地支, 五行 element | F-40 | TODO |
| T-022 | 十神 + 纳音 derivation | F-41 | TODO |
| T-023 | Fixture suite for BaZi (5 known-good cases from authoritative source) | F-40 | TODO |
| T-024 | Unit tests asserting parity | F-40 | TODO |

### Reference data

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-030 | Schema for `ref_western(planet, sign, house, aspect, lang, version, text)` | F-80 | TODO |
| T-031 | Schema for `ref_bazi(pillar, gan, zhi, element, lang, version, text)` | F-81 | TODO |
| T-032 | Seed file format (YAML or JSON) + loader | F-80, F-81 | TODO |
| T-033 | Initial English seed for ref_western (planet × sign at minimum — full grid is a backlog) | F-80 | TODO |
| T-034 | Initial English seed for ref_bazi (天干 × 地支 basics) | F-81 | TODO |

### Profile CRUD

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-040 | DB schema for `profiles` | F-10 | TODO |
| T-041 | Backend REST: POST/GET/PUT/DELETE `/profiles` | F-10, F-12, F-13 | TODO |
| T-042 | Frontend: profile list page | F-13 | TODO |
| T-043 | Frontend: profile create/edit form (no map picker yet — text city + tz dropdown) | F-10 | TODO |
| T-044 | Backend `report` module: join chart + ref → render text | F-50 | TODO |
| T-045 | Frontend: profile detail page showing tabular chart + bazi pillars + ref text | F-26, F-50 | TODO |

### Acceptance

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-050 | End-to-end smoke script: create profile via API → assert chart matches fixture | — | TODO |
| T-051 | Update `README.md` with run instructions | — | TODO |

---

## MVP 1 — Cloud infrastructure

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-100 | Spin up `infra/` CDK project (TypeScript) per `aws-architecture.md` | — | TODO |
| T-101 | NetworkStack | — | TODO |
| T-102 | DataStack (Aurora Serverless v2 + S3) | — | TODO |
| T-103 | ApiStack (App Runner + ECR) | — | TODO |
| T-104 | FrontendStack (S3 + CloudFront + ACM) | — | TODO |
| T-105 | ObservabilityStack (log groups, dashboards, alarms) | — | TODO |
| T-106 | CiStack (GitHub OIDC + deploy role) | — | TODO |
| T-107 | Migrate backend from SQLite to Postgres (alembic migration parity tests) | — | TODO |
| T-108 | `ci.yml` (lint, test, cdk diff) | — | TODO |
| T-109 | `deploy-dev.yml` and `deploy-staging.yml` | — | TODO |
| T-110 | Smoke test runner that hits staging URL | — | TODO |
| T-111 | Cost monitoring alarm in CloudWatch | — | TODO |

---

## MVP 2 — Users + AI

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-200 | Cognito User Pool + app client in AuthStack | F-1, F-2 | TODO |
| T-201 | Backend auth middleware (verify Cognito JWT) | F-1, F-14 | TODO |
| T-202 | Frontend auth flow (signup/login/logout/reset) | F-1, F-2, F-6 | TODO |
| T-203 | Per-user data scoping in all `/profiles` endpoints | F-14 | TODO |
| T-204 | Account settings page | F-3, F-4 | TODO |
| T-205 | Paste-and-parse endpoint using Bedrock Claude | F-11 | TODO |
| T-206 | Minor bodies in NatalChart | F-21 | TODO |
| T-207 | Modern/classical toggle in chart compute + UI | F-24 | TODO |
| T-208 | Chart wheel SVG component | F-25 | TODO |
| T-209 | Per-body deep-dive page | F-27 | TODO |
| T-210 | 大运 / 流年 in BaZi | F-42 | TODO |
| T-211 | AI narrator module wrapping Bedrock; cites ref row IDs | F-51 | TODO |
| T-212 | Chart Q&A endpoint (grounded RAG over the chart + ref rows) | F-52 | TODO |
| T-213 | i18n framework + zh-CN seed translations for ref tables | F-110 | TODO |
| T-214 | `deploy-prod.yml` + Environments approval | — | TODO |
| T-215 | Beta-feedback issue template | — | TODO |

---

## MVP 3 — Relationships + screenshots

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-300 | Synastry compute (aspects between two charts) | F-35 | TODO |
| T-301 | Composite chart compute | F-36 | TODO |
| T-302 | Bazi 合婚 | F-43 | TODO |
| T-303 | Relationship report page (pick 2 profiles) | F-70 | TODO |
| T-304 | "我和她合适吗" quick-compat banner on profile detail | F-71 | TODO |
| T-305 | Current sky / transits compute | F-30, F-31 | TODO |
| T-306 | Daily forecast cron + storage | F-53 | TODO |
| T-307 | Screenshot upload endpoint → S3 with signed URLs | F-60, F-63 | TODO |
| T-308 | Multi-image Bedrock Claude analysis → structured extraction schema | F-61 | TODO |
| T-309 | Combined relationship+chat reading endpoint | F-62 | TODO |
| T-310 | Screenshot library UI per profile | F-63 | TODO |
| T-311 | Ref-data admin UI (Content Editor role) | F-82 | TODO |
| T-312 | Ref-row versioning | F-83 | TODO |

---

## MVP 4 — Monetization

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-400 | Tier model in DB (free/premium) + per-feature quota table | F-90, F-91 | TODO |
| T-401 | Stripe integration + webhook handler | F-92 | TODO |
| T-402 | Quota middleware (decrement on AI call, screenshot, etc.) | F-90 | TODO |
| T-403 | Progressions / returns compute | F-32, F-33, F-34 | TODO |
| T-404 | Social login providers | F-5 | TODO |
| T-405 | Shareable image card generator | F-100 | TODO |
| T-406 | Invite-a-friend flow | F-101 | TODO |
| T-407 | Data export job (queues JSON, emails link) | F-112 | TODO |
| T-408 | Deletion request workflow + audit script | F-113 | TODO |
| T-409 | Migrate CI to CDK Pipelines | — | TODO |

---

## MVP 5 — Mature product

(High-level only — break down when MVP 4 ships.)

| T-ID | Task | F-IDs | Status |
|---|---|---|---|
| T-500 | Multi-region active-active design + failover drill | — | TODO |
| T-501 | Group analysis (3+ profiles) | F-72 | TODO |
| T-502 | PII redaction pipeline before LLM | F-64 | TODO |
| T-503 | Anonymous community charts pool | F-102 | TODO |
| T-504 | SOC 2 readiness audit | — | TODO |

---

## Backlog (unscheduled)

- Vedic astrology mode
- Tarot / I-Ching mini-features
- Public expert profile pages
- Voice-narrated reports
