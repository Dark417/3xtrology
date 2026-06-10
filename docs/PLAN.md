# PLAN — 3xtrology

> Phased delivery from local prototype to mature product. Each phase
> has a **goal**, a **scope** (which F-IDs from DESIGN.md ship), and
> **validation criteria** — concrete, testable, unambiguous. We do not
> advance to the next phase until the current one's validation passes.

---

## MVP 0 — Local prototype (single-machine)

**Goal:** Prove the core pipeline works end-to-end on one developer's
machine. Single user, no auth, no cloud.

**Scope (F-IDs):**
- F-10, F-12, F-13 (profile CRUD, no auth)
- F-20, F-22, F-23 (Placidus only), F-26 (tabular chart)
- F-40, F-41 (four pillars + basic info, no 大运/流年)
- F-50 (fixed reference text rendering)
- F-80, F-81 (seeded ref tables, English only)

**Out of scope:** auth, AI narration, screenshots, multi-language,
charts visualization, transits, synastry, deployment.

**Stack:** Single repo, Python (FastAPI) + SQLite + a basic React (or
plain HTML) front. Astrology compute via `pyswisseph`. BaZi via
`lunar-python`. Everything runs on `localhost`.

**Validation:**
- ✅ `make run` brings up backend + frontend with one command.
- ✅ Can create a profile via UI, see its natal chart parameter table
  matching a known-good fixture (Steve Jobs, 1955-02-24 19:15
  San Francisco — values match within 0.1° of astro.com).
- ✅ Can see the four pillars for the same fixture, matching a
  known-good Chinese reference.
- ✅ Reference text renders for every body/sign/house combo without
  "missing row" errors.
- ✅ Unit tests pass for astrology + BaZi calc with ≥10 fixture cases.

---

## MVP 1 — Cloud infrastructure (deployable, single user)

**Goal:** Same functionality as MVP 0, but deployed to AWS via IaC.
Proves the deploy path works before we add user features.

**Scope:**
- Everything from MVP 0.
- AWS infra per `docs/design/aws-architecture.md`:
  NetworkStack, DataStack (Aurora Serverless v2 + S3),
  ApiStack (App Runner), FrontendStack (S3+CloudFront),
  ObservabilityStack, CiStack (OIDC).
- Migrate SQLite → Postgres.
- GitHub Actions CI/CD per `docs/design/cicd-pipeline.md`
  (ci.yml, deploy-dev.yml, deploy-staging.yml only).

**Out of scope:** user auth, AI, screenshots, prod environment.

**Validation:**
- ✅ Fresh AWS account → `provisioning-bootstrap.md` checklist runs to
  completion in < 2 hours.
- ✅ Merge to `main` → staging deploys automatically, smoke test
  passes (create profile, generate chart, generate bazi).
- ✅ `cdk diff` is empty after a fresh deploy.
- ✅ Idle staging cost < $60/month for one full month.
- ✅ All secrets in Secrets Manager; `grep -ri "AKIA\|sk-ant\|password"`
  of the repo returns nothing.

---

## MVP 2 — Real users + AI narration

**Goal:** Real users can sign up, save profiles, and get AI-narrated
readings.

**Scope:**
- F-1, F-2, F-3, F-4, F-6 (auth via Cognito)
- F-14 (per-user data isolation)
- F-11 (paste-and-parse profile entry)
- F-21 (minor bodies), F-24 (modern/classical toggle), F-25 (chart wheel
  visualization), F-27 (per-body deep dive)
- F-42 (大运/流年)
- F-51 (AI解读 via Bedrock Claude)
- F-52 (Q&A on chart)
- F-110 (zh-CN + en)
- prod environment + deploy-prod.yml

**Validation:**
- ✅ A new user can sign up, verify email, log in, add a profile, see
  a chart wheel + AI narration in < 3 minutes from landing page.
- ✅ User A cannot see User B's profiles (penetration-tested with two
  test accounts).
- ✅ AI narration cites ref table rows; we can show "this line came
  from ref row X".
- ✅ Both languages render every screen with no untranslated strings.
- ✅ Prod deploy gate (manual approval) is enforced.
- ✅ p95 chart generation latency < 3 s.
- ✅ ≥ 5 internal beta users use the app for 1 week without P0 bugs.

---

## MVP 3 — Relationships + screenshot analysis

**Goal:** The differentiator features. Multi-profile relationship
reading + chat-screenshot insight.

**Scope:**
- F-35, F-36 (synastry, composite chart)
- F-43 (bazi 合婚)
- F-70, F-71 (relationship report, quick-compat banner)
- F-30, F-31 (current sky, transits)
- F-53 (daily/weekly forecast)
- F-60, F-61, F-62, F-63 (screenshot upload + analysis)
- F-82, F-83 (ref-data admin UI + versioning)
- Content Editor role (Phase-2 app role)

**Validation:**
- ✅ Two profiles → relationship report renders in < 5 s p95.
- ✅ Screenshot upload → analysis returns in < 15 s p95 for up to 10
  images.
- ✅ Screenshot OCR + extraction accuracy ≥ 90% on a labeled test set
  of 50 chat screenshots.
- ✅ Content Editor can update a ref row and see it reflected on the
  next chart generation without redeploy.
- ✅ S3 screenshot bucket has block-public-access enabled, lifecycle
  rule deletes after N days.

---

## MVP 4 — Monetization + scale prep

**Goal:** Charge for premium. Survive a traffic spike.

**Scope:**
- F-32, F-33, F-34 (progressions, returns)
- F-90, F-91, F-92 (free/premium tiers + payments)
- F-5 (social login)
- F-100, F-101 (shareable cards, invite friend)
- F-112, F-113 (data export, deletion)
- Phase-2 operator roles (Developer, Auditor, Billing Admin)
- CDK Pipelines migration

**Validation:**
- ✅ Stripe webhook test: a test payment upgrades a user to premium
  within 30 s.
- ✅ Load test: 100 concurrent users generating charts holds p95 <
  5 s.
- ✅ User can export their data and receive a JSON file by email.
- ✅ Deletion request purges all user data + S3 objects + Cognito user
  within 24 h, verified by audit script.

---

## MVP 5 — Mature product

**Goal:** Multi-region, social/community, B2B-ready.

**Scope:**
- F-44 (advanced bazi interpretation), F-72 (group analysis)
- F-102 (anonymous community charts pool)
- F-64 (PII redaction in screenshots before LLM)
- Multi-region active-active where supported
- Phase-3 operator + app roles
- Mobile apps (iOS / Android) — out of this doc; separate plan
- SOC 2 readiness

**Validation:**
- ✅ Failover drill: kill primary region, traffic moves in < 5 min.
- ✅ Pen-test by a third party, no critical findings.
- ✅ Mobile parity for the top 80% of features.

---

## What blocks each phase

| MVP | Hard prerequisite |
|---|---|
| 0 | Astrology library decision (see `docs/design/astrology-engine.md`) |
| 1 | MVP 0 validation passed + AWS account + domain |
| 2 | MVP 1 stable for ≥ 1 week; Bedrock access for chosen Claude model; **Swiss Ephemeris Professional License purchased + legal-reviewed (T-009)** |
| 3 | MVP 2 with ≥ 5 active beta users |
| 4 | Product-market signal from MVP 3 |
| 5 | Revenue + headcount to justify operational load |
