# Testing Strategy — 3xtrology

> Status: **DRAFT**
> Test what's most likely to break: astrology math, AuthZ, and AI
> grounding. Skip exhaustive UI snapshot tests.

## Test pyramid (target shape)

```
   E2E    (10s of tests)   ← critical user journeys
  Integ.  (100s)            ← API + DB + adapters
   Unit   (1000s)           ← pure functions: astrology, bazi, ref-join
```

## Layers

### Unit — pure functions
**Highest priority.** These are deterministic and fast.

- `astro.western.compute_natal` — 10+ fixture cases (Steve Jobs,
  Einstein, the 测测 screenshot fixture). Assert each body's sign +
  degree to ≤ 0.1° vs astro.com / fixture file.
- `astro.bazi.compute_pillars` — 5+ fixture cases from authoritative
  Chinese references; assert pillar 干支 + 十神.
- Aspect calculator, house cusps, retrograde detection — each tested
  in isolation.
- `report.join` — given a chart + seeded ref rows, the joined output
  has expected ref_ids.
- Paste-and-parse parser unit tests (mocked LLM).

Tooling: `pytest`, fixture files in `backend/tests/fixtures/charts/`.

### Integration — API + DB

- Spin up Postgres in a container (testcontainers-python).
- Run alembic migrations forward to head.
- Hit FastAPI via TestClient.
- AuthZ scenarios: User A cannot read/edit/delete User B's profiles
  (must produce 404/403, never 200).
- Idempotency: same `Idempotency-Key` returns the same response.
- Each endpoint has a happy path + the highest-value error path.

### Adapter contract tests

- `astro.western` adapter: same fixture set, but exercised through the
  adapter interface (so swapping pyswisseph → hosted API later catches
  drift).
- `astro.bazi` adapter: same.
- `ai.narrator` adapter: stubbed model returns canned JSON; we assert
  the request shape and that responses without citations are rejected.

### Eval — AI grounding (from MVP 2)

- 50 golden narration prompts → expected citation sets. Tolerance:
  ≥ 90% of expected ref_ids must appear in cited output.
- 30 golden Q&A pairs → semantic-similarity threshold + citation
  presence.
- 20 labeled screenshots → extraction field accuracy ≥ 90%.
- Eval runs on PRs that touch prompts, model config, or ref schema.
- Failure = blocks merge. Yes, even though models can be flaky — that's
  why thresholds are 90%, not 100%.

### E2E — Playwright (MVP 2+)

10–15 tests, no more. They're slow and brittle.

- Sign up → verify email (mocked) → log in.
- Create a profile → see chart wheel + params table → see narration.
- Upload a screenshot → see analysis.
- Synastry: two profiles → relationship report.
- Premium upgrade flow (mocked Stripe).
- Data export request → email triggered.

Run on **staging** post-deploy, not in PRs.

### Smoke tests — post-deploy

A handful of curl/python checks that hit the staging or prod URL after
deploy:
- `/v1/health`, `/v1/ready` return 200.
- Fixture chart endpoint produces the expected sign for Sun.
- Bedrock model is reachable.

If smoke fails on staging → block prod promotion. If smoke fails on
prod → alarm + automatic rollback for app/infra (not DB).

## Coverage targets

- Astrology + BaZi modules: **95%** line coverage.
- API handlers: **80%**.
- Frontend: **no coverage gate** — we test logic modules and key
  components, not pixels.

## Test data

- Fixture charts under `backend/tests/fixtures/charts/*.json` with
  source citation in the file.
- Ref-table seed snapshots versioned under `backend/seeds/`.
- Screenshot eval set under `evals/screenshots/` — synthetic chats, no
  real user data.

## What we do NOT test

- Pixel-perfect UI snapshots (Storybook stories serve as live docs
  instead).
- Cosmetic CSS.
- Third-party library internals.
- The exact AI prose — only its citations and structure.

## CI integration

- `ci.yml` runs unit + integration on every PR.
- Eval suite runs on prompt/model/ref changes only (path-filtered).
- E2E + smoke run after staging deploy.
- All gates required on `main` via branch protection.
