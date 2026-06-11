# Data Model — 3xtrology

> Status: **DRAFT**
> Engine: PostgreSQL (Aurora Serverless v2 in cloud; SQLite for MVP 0).
> Migrations: Alembic. Forward-only; destructive changes via
> expand → migrate → contract across three deploys.

## Conventions

- Primary keys are `uuid` (gen_random_uuid()) except for reference
  tables where a stable composite key is more useful.
- All timestamps are `timestamptz`, stored in UTC.
- Soft deletes via `deleted_at timestamptz null`; queries default-filter
  it out. Hard-delete jobs run for GDPR requests.
- All user-facing text columns have `lang text not null` and an index
  on `(lookup_keys…, lang, version)`.

## Tables

### `users`
```
id              uuid pk
email           citext unique not null
email_verified  bool not null default false
password_hash   text  -- null when Cognito federated
cognito_sub     text unique  -- once we move to Cognito
display_name    text
avatar_url      text
locale          text not null default 'zh-CN'    -- 'zh-CN' | 'en'
tz              text not null default 'Asia/Shanghai'
tier            text not null default 'free'     -- 'free' | 'premium'
created_at      timestamptz not null
updated_at      timestamptz not null
deleted_at      timestamptz
```

### `profiles`
A person the user wants to analyze.
```
id                    uuid pk
owner_user_id         uuid fk → users.id  (cascade delete)
label                 text not null         -- nickname
relationship          text not null         -- self|friend|partner|family|colleague|other
gender                text                  -- 'f'|'m'|'nb'|null
birth_date            date not null
birth_time            time                  -- null if unknown
birth_time_known      bool not null
birth_place_name      text not null         -- "北京市东城区"
birth_lat             double precision not null
birth_lon             double precision not null
birth_tz              text not null         -- IANA, e.g. 'Asia/Shanghai'
current_place_name    text
mbti                  text
avatar_url            text
created_at            timestamptz not null
updated_at            timestamptz not null
deleted_at            timestamptz

unique (owner_user_id, label)
index on owner_user_id
```

### `report_cache`
Cached generated reports per (profile, kind, parameter hash).
```
id              uuid pk
profile_id      uuid fk → profiles.id  (cascade)
kind            text not null  -- 'natal_western' | 'bazi' | 'synastry' | ...
params_hash     text not null  -- sha256 of normalized params
chart_payload   jsonb not null -- raw computed chart (planets, pillars, etc.)
ref_join        jsonb not null -- ref_*.id list referenced
ai_narrative    text           -- nullable; filled by background job
ai_model        text
generated_at    timestamptz not null
expires_at      timestamptz

unique (profile_id, kind, params_hash)
```

### `synastry_cache`
For two-profile reports.
```
id              uuid pk
profile_a_id    uuid fk
profile_b_id    uuid fk
kind            text not null   -- 'synastry_western' | 'hehunbazi' | 'composite'
params_hash     text not null
payload         jsonb not null
ai_narrative    text
generated_at    timestamptz not null

unique (profile_a_id, profile_b_id, kind, params_hash)
check (profile_a_id < profile_b_id)   -- canonical ordering
```

### `screenshots`
Uploaded chat screenshots tied to a profile.
```
id              uuid pk
profile_id      uuid fk → profiles.id (cascade)
owner_user_id   uuid fk → users.id (denormalized for authz)
s3_key          text not null            -- private bucket key
content_type    text not null
size_bytes      int  not null
uploaded_at     timestamptz not null
analyzed_at     timestamptz
extraction      jsonb                    -- structured AI output
redaction_applied bool not null default false
```

### `ref_western`
Seeded interpretation library.
```
id              bigserial pk
planet          text not null    -- 'sun'..'pluto','asc','mc','chiron',...
sign            text             -- 'aries'..'pisces'; null for non-sign-dependent
house           int              -- 1..12; null when not house-dependent
aspect_other    text             -- other planet for aspect rows
aspect_type     text             -- 'conj'|'opp'|'sq'|'tri'|'sex'|null
school          text not null default 'modern'   -- 'modern'|'classical'
lang            text not null
version         int  not null default 1
text            text not null
created_at      timestamptz not null

unique (planet, sign, house, aspect_other, aspect_type, school, lang, version)
```

### `ref_bazi`
```
id              bigserial pk
domain          text not null    -- 'pillar'|'tengod'|'wuxing'|'nayin'|'shensha'
pillar          text             -- 'year'|'month'|'day'|'hour'|null
gan             text             -- 天干
zhi             text             -- 地支
element         text             -- 五行
ten_god         text             -- 十神
lang            text not null
version         int  not null default 1
text            text not null
created_at      timestamptz not null

unique (domain, pillar, gan, zhi, element, ten_god, lang, version)
```

### `roles` & `user_roles` (Phase 2)
```
roles(id, code, name)             -- 'user','premium','support','content_editor',...
user_roles(user_id, role_id)      -- multi-role allowed
```

### `audit_log` (Phase 2)
```
id, actor_user_id, action, target_kind, target_id, payload jsonb, at
```

## Indexes & performance

- `profiles(owner_user_id, deleted_at)` — list page.
- `report_cache(profile_id, kind)` — read on profile detail.
- `ref_western(planet, sign, house, lang, school)` — chart text join.
- `screenshots(profile_id, uploaded_at desc)`.

## Data classification

| Table | Class |
|---|---|
| users | PII — high |
| profiles | PII — high (birth data is personal) |
| screenshots + extraction | PII — high (chat content) |
| report_cache | PII — medium (derived from birth data) |
| ref_* | Public |
| audit_log | Sensitive |
