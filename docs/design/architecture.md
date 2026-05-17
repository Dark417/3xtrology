# Architecture — 3xtrology (DRAFT)

## High-level

```
[ Browser ]
    │
    ▼
[ Web app (frontend + API) ]
    │
    ├──► [ Auth + user store ]      (DB)
    ├──► [ Profile store ]          (DB)
    ├──► [ Astrology adapter ] ──► external API or local lib
    ├──► [ BaZi calculator ]       (local, pure function)
    ├──► [ Reference DB ]           ← seeded, fixed interpretations
    └──► [ AI narrator ]            (Claude API)
```

## Modules (proposed)

| Module | Responsibility |
|---|---|
| `auth` | Registration, login, sessions |
| `profiles` | CRUD for self + other-person profiles |
| `astro.western` | Adapter to astrology API; normalizes placements |
| `astro.bazi` | Pure-function 八字 pillar computation |
| `reference` | Read-only access to seeded interpretation tables |
| `report` | Joins placements + reference rows + modifiers |
| `ai.narrator` | Wraps Claude API; paraphrases joined rows |
| `relations` (Phase 2) | Synastry / 合婚 |

## Data model sketch

- `users(id, email, password_hash, created_at)`
- `profiles(id, owner_user_id, label, birth_date, birth_time,
   birth_time_known, lat, lon, tz, gender)`
- `ref_western(id, planet, sign, house, aspect, lang, text)`
- `ref_bazi(id, pillar, gan, zhi, element, lang, text)`
- `report_cache(profile_id, kind, payload, generated_at)`

## Open questions

- Astrology API choice: self-host (swisseph) vs hosted (Astrologer API,
  AstrologyAPI.com, Prokerala, etc.)?
- Frontend stack: Next.js vs SvelteKit vs plain React + FastAPI backend?
- DB: Postgres (default) vs SQLite (Phase 1 only)?

→ These are decisions to make with the user before writing code.
