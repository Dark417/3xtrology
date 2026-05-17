# Non-Functional Requirements — 3xtrology

## Performance
- NFR-P1 Chart generation for a single profile completes in < 3 s (p95)
  once reference data is cached.
- NFR-P2 Reference-table lookups are O(1) by composite key.

## Scalability
- NFR-S1 Architecture must support horizontal scaling of the web tier in
  Phase 2.
- NFR-S2 Astrology computation isolated behind an adapter so the provider
  (local lib vs hosted API) can be swapped without touching app code.

## Security & privacy
- NFR-Sec1 Passwords hashed (bcrypt/argon2). No plaintext.
- NFR-Sec2 Birth data is personal; access scoped to the owning user only.
- NFR-Sec3 Secrets via environment variables; never committed.
- NFR-Sec4 All external API calls use HTTPS.

## Reliability
- NFR-R1 Reference table is the source of truth — if the AI layer is down,
  users still see the structured report.
- NFR-R2 Graceful degradation when birth time is unknown (skip
  time-dependent placements; surface what's still derivable).

## Maintainability
- NFR-M1 One adapter per external service (astrology API, AI provider,
  geocoder).
- NFR-M2 Reference data versioned via migrations / seed files.
- NFR-M3 Domain logic (astrology/八字 calc) covered by unit tests with
  known-good fixtures.

## Observability (Phase 2)
- NFR-O1 Structured logs for chart computations and AI calls.
- NFR-O2 Error tracking integrated before public launch.

## Internationalization
- NFR-I1 Reference text stored with a language code; English + 简体中文
  are the launch languages.
