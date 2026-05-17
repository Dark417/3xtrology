---
name: refine-requirements
description: Use when the user wants to clarify, sharpen, or fill gaps in product requirements before coding. Triggers on phrases like "let's refine the requirements", "what's missing from the spec", "are we ready to build". Walks the user through ambiguity hunts, edge cases, and non-functional gaps, then updates docs/requirements/*.md.
---

# Refine Requirements

## When to use
The user has a draft requirements doc (in `docs/requirements/`) and wants
it sharper before implementation begins.

## Process

1. **Read** every file in `docs/requirements/` and `docs/design/`.
2. **Diff against reality** — for each FR/NFR, ask:
   - Is the acceptance criterion testable?
   - What input edge cases are unhandled? (empty, unknown, extreme,
     timezone DST, leap years, pre-1900 dates, southern hemisphere…)
   - What failure modes are unspecified? (API down, partial data, AI
     refuses, conflicting reference rows)
   - What's the smallest reasonable Phase 1 cut?
3. **Surface gaps as questions** via `AskUserQuestion` — batch related
   ones, max 4 per turn. Never invent answers.
4. **Update the docs in place** with the user's answers. Mark resolved
   items with their decision; leave unresolved ones as TODO with a
   timestamp.

## Output discipline
- Do NOT generate code in this skill.
- Do NOT add requirements the user didn't agree to.
- Keep FR/NFR IDs stable; append new ones rather than renumbering.
