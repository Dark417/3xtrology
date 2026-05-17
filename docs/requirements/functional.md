# Functional Requirements — 3xtrology

> Status: **DRAFT — Phase 1 (local development)**
> Owner: TBD

## 1. Users & accounts

- FR-1.1 Users can register and log in (email + password, minimum).
- FR-1.2 A logged-in user has a personal **profile** (their own birth data).
- FR-1.3 A user can create and save **other-person profiles** (family,
  friends, partners) under their account.
- FR-1.4 A user can edit and delete any profile they own.

## 2. Birth data inputs

Each profile stores:

- FR-2.1 Full name (or label).
- FR-2.2 Birth date (YYYY-MM-DD).
- FR-2.3 Birth time (HH:MM, with an "unknown" flag).
- FR-2.4 Birth place (city → resolved to lat/lon + timezone).
- FR-2.5 Gender / preferred pronoun (optional).

## 3. Astrology engine — Western (测测-style)

- FR-3.1 Compute or fetch from an astrology API: sun sign, moon sign,
  ascendant, all 10 planets, houses, major aspects.
- FR-3.2 Persist a **reference table** of fixed interpretations keyed by
  (planet, sign, house, aspect_type).
- FR-3.3 For each profile, generate a full chart report by joining the
  computed placements to the reference table.
- FR-3.4 Per-person **energy/intensity modifier** based on exact degree
  proximity (orb), retrograde, etc., layered on top of the fixed text.

## 4. Astrology engine — 八字 (BaZi)

- FR-4.1 Compute the four pillars (年柱/月柱/日柱/时柱) from birth data.
- FR-4.2 Reference table of fixed interpretations keyed by pillar
  combinations (天干, 地支, 五行, 十神).
- FR-4.3 Render a BaZi report per profile.

## 5. AI-enriched analysis

- FR-5.1 An AI layer composes the joined reference rows into a natural,
  personalized narrative.
- FR-5.2 AI never invents astrological rules; it only paraphrases and
  synthesizes the reference data.

## 6. Phase 2 — Relationship analysis (deferred)

- FR-6.1 Pick any two saved profiles → compute synastry (Western) and
  合婚 (BaZi).
- FR-6.2 Generate a combined relationship report.

## 7. Out of scope (Phase 1)

- Mobile apps, payments, social sharing, push notifications, multi-language UI.
