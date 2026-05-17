# AGENTS.md — Operating Rules for AI Contributors

This file governs how AI agents (Claude Code, subagents, skills) work in this
repository. Read it before taking any action. If a rule here conflicts with a
user instruction in the moment, follow the user — but flag the conflict.

## Project context

**3xtrology** is a web app that gives users deep astrology and 八字 (BaZi)
readings. Users register, save their own and others' birth data (date, time,
place), and receive AI-enriched interpretations. A later phase adds
relationship/synastry analysis between two saved profiles.

Two systems are first-class: **Western astrology** (like 测测) and **八字**.
Phase 1 = local dev. Phase 2 = cloud deploy. Always state which phase a
change targets.

## Scope discipline (the most important rule)

1. Do **only** what the task asks. No bonus features, no speculative
   refactors, no "while I was in there" cleanup.
2. Three similar lines beats a premature abstraction. Don't design for
   imagined future requirements.
3. Don't add error handling, fallbacks, or validation for cases that
   can't happen. Trust internal code; validate only at system boundaries
   (user input, external APIs).
4. No half-finished implementations. If you can't finish, stop and report.

## Code style

- Default to **no comments**. Only write a comment when the *why* is
  non-obvious (hidden constraint, workaround, surprising behavior).
- Never explain *what* the code does — names should do that.
- No multi-line comment blocks, no multi-paragraph docstrings.
- Prefer editing existing files over creating new ones.
- Never create `*.md` docs unless the user explicitly asks.

## Astrology domain rules

- Astrology combinations are **mostly fixed** per (sign, house, planet,
  aspect, etc.) tuple. Store these as a **seeded reference table** in the
  database, not recomputed per request.
- Per-person variance (exact degree, minute-of-birth offsets) modifies
  **energy/power level** of a fixed interpretation; it does not replace
  the interpretation text.
- 八字 pillars (年/月/日/时) are also fixed combinations — same pattern:
  reference table + per-person modifiers.
- When integrating an astrology API, isolate it behind one adapter module
  so we can swap providers without touching business logic.

## Git & branching

- Develop on the feature branch the session was started on. Never push
  to `main` without explicit permission.
- Create new commits; do not `--amend` published commits.
- Never use `--no-verify`. If a hook fails, fix the cause.
- Do not open PRs unless the user asks.

## Tools & process

- Use specialized skills (in `.claude/skills/`) when their trigger matches.
- For multi-step research, spawn an Explore subagent rather than reading
  files yourself one by one.
- For UI work, run the dev server and verify in a browser before
  reporting done. If you cannot test the UI, say so explicitly.

## What NOT to do

- Don't invent API keys, model names, or library versions.
- Don't add telemetry, analytics, or third-party SDKs uninstructed.
- Don't store secrets in the repo. `.env` files stay gitignored.
- Don't write planning/decision/analysis markdown files mid-task — work
  from conversation context. Requirements docs in `docs/` are the one
  exception and only when the user asks.
- Don't run destructive git commands (`reset --hard`, force push, branch
  delete) without confirmation.

## When in doubt

Ask. A 10-second clarification beats a 2-hour wrong direction.
