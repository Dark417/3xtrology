# API Design — 3xtrology

> Status: **DRAFT**
> Style: JSON REST over HTTPS. Backend: FastAPI. Auth: Cognito JWT
> (Bearer) from MVP 2; unauthenticated single-user mode in MVP 0.
> Versioning: `/v1/...` prefix from day one.

## Conventions

- Resource paths plural (`/profiles`, `/screenshots`).
- IDs are UUIDs in path.
- Errors: RFC 9457 problem+json `{type, title, status, detail, code}`.
- Pagination: cursor-based (`?cursor=...&limit=...`).
- Idempotency: `Idempotency-Key` header honored on POST.
- Time: ISO-8601 UTC in/out; UI converts.

## Auth

| Header | Description |
|---|---|
| `Authorization: Bearer <jwt>` | Cognito-issued ID token, required from MVP 2. |

`401` if missing/expired; `403` if the token is valid but the caller
doesn't own the target resource.

## Endpoints

### Profiles

```
GET    /v1/profiles                       → list owned profiles
POST   /v1/profiles                       → create
GET    /v1/profiles/{id}                  → detail
PUT    /v1/profiles/{id}                  → replace
PATCH  /v1/profiles/{id}                  → partial update
DELETE /v1/profiles/{id}                  → soft delete
POST   /v1/profiles/parse                 → paste-and-parse (F-11), returns a Profile draft
```

**Profile schema (response)**
```json
{
  "id": "uuid",
  "label": "豆豆",
  "relationship": "friend",
  "gender": "f",
  "birth_date": "1999-02-01",
  "birth_time": "18:00",
  "birth_time_known": true,
  "birth_place": {"name": "北京市东城区", "lat": 39.93, "lon": 116.41, "tz": "Asia/Shanghai"},
  "current_place": {"name": "上海市黄浦区"},
  "mbti": "INFJ",
  "avatar_url": null,
  "created_at": "...",
  "updated_at": "..."
}
```

### Astrology — Western

```
GET /v1/profiles/{id}/chart/natal?house_system=placidus&school=modern
GET /v1/profiles/{id}/chart/natal/params           # tabular params (F-26)
GET /v1/profiles/{id}/chart/transits?at=2026-06-11T00:00:00Z
GET /v1/profiles/{id}/chart/progressions?kind=secondary|tertiary&at=...
GET /v1/profiles/{id}/chart/returns?kind=solar|lunar&year=2026
POST /v1/profiles/{a}/chart/synastry/{b}
POST /v1/profiles/{a}/chart/composite/{b}
```

### BaZi

```
GET /v1/profiles/{id}/bazi
GET /v1/profiles/{id}/bazi/luck                # 大运
GET /v1/profiles/{id}/bazi/year?year=2026      # 流年
POST /v1/profiles/{a}/bazi/hehun/{b}            # 合婚
```

### AI narration

```
POST /v1/profiles/{id}/narrate                  # body: {kind, params}
POST /v1/profiles/{id}/ask                      # body: {question}
```

Both return `text` and `citations: [{ref_id, table, span}]` so the UI
can show provenance.

### Screenshots

```
POST   /v1/profiles/{id}/screenshots/upload     # returns presigned S3 PUT URL
POST   /v1/profiles/{id}/screenshots            # confirm + register after upload
GET    /v1/profiles/{id}/screenshots
DELETE /v1/screenshots/{id}
POST   /v1/screenshots/{id}/analyze             # idempotent re-trigger
```

Direct uploads to S3 via presigned URLs — large files never touch our
API.

### Account

```
POST /v1/auth/signup                # MVP 0/1 only; MVP 2+ via Cognito
POST /v1/auth/login                 #   "
POST /v1/auth/password/reset
GET  /v1/me
PATCH /v1/me
DELETE /v1/me                       # GDPR deletion request → async job
GET  /v1/me/export                  # async; returns job id
```

### Reference data (admin, Phase 2)

```
GET   /v1/ref/western?planet=sun
POST  /v1/ref/western                # Content Editor only
PUT   /v1/ref/western/{id}
GET   /v1/ref/bazi?...
```

### Health & meta

```
GET /v1/health           # liveness
GET /v1/ready            # readiness — checks DB + Bedrock
GET /v1/version
```

## Rate limits

- Anonymous: none in MVP 0/1.
- Authenticated free: 60 req/min, 30 AI calls/day, 50 profiles, 30
  screenshots/profile.
- Premium: 10× free.
- Returns `429` with `Retry-After`.

## Error codes (selected)

| Code | Meaning |
|---|---|
| `profile_not_found` | 404 |
| `profile_forbidden` | 403 — not yours |
| `birth_time_required` | 400 — chart kind needs it |
| `geocode_failed` | 422 — couldn't resolve birth place |
| `quota_exhausted` | 429 |
| `ai_unavailable` | 503 — fall back to fixed ref text |
| `ref_missing` | 500 — internal: should never happen post-seed |
