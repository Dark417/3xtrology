---
name: software-dev
description: Default skill for implementing features once requirements are agreed. Triggers on "implement", "build", "add the X feature", "wire up Y". Enforces the AGENTS.md scope rules, picks the smallest design that meets the FR, and writes tests alongside code.
---

# Software Dev

## Preconditions
- The FR being implemented exists in `docs/requirements/functional.md`
  with a stable ID (e.g., FR-3.2). If not → stop and run
  `refine-requirements` first.
- The relevant adapter boundary is identified (see
  `docs/design/architecture.md`).

## Process

1. **Restate** the FR in one sentence and confirm with the user.
2. **Find the seam** — which module owns this? Edit existing files
   before creating new ones.
3. **Write the test first** when the unit is pure (astrology math, BaZi
   pillars, reference joins). For I/O-heavy code, write the test after.
4. **Implement the smallest change.** No bonus refactors.
5. **Run** the tests + linter. Fix until green. Never `--no-verify`.
6. **Report** what changed in 1-2 sentences, referencing FR ID and
   touched files with `path:line`.

## Domain-specific reminders
- Astrology placements and BaZi pillars come from **reference tables**.
  Do not generate interpretation text in code.
- External APIs are reached through an adapter, never imported by
  business logic directly.
- Birth-time-unknown is a real case — handle it everywhere time-derived
  placements appear.
