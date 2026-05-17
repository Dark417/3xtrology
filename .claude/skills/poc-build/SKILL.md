---
name: poc-build
description: Use when the user wants to build a proof-of-concept or thin vertical slice — "just get the happy path working", "smallest thing that demonstrates X", "POC for the astrology pipeline". Optimizes for speed-to-demo over robustness, but still respects AGENTS.md scope rules.
---

# POC Build

## Mindset
A POC proves a hypothesis. It is throwaway-grade unless promoted. Cut
everything not needed to demonstrate the core flow end-to-end.

## Rules
1. **One happy path only.** No error branches except where the demo
   would crash.
2. **Hardcode where it accelerates.** Mark every hardcoded value with
   `# POC:` so it's greppable for promotion later.
3. **No new dependencies** unless the POC literally cannot run without
   them. Justify each one in chat.
4. **Single file or single module** if possible. Split only when the
   demo requires it (e.g., frontend + backend).
5. **Show the user how to run it** — exact commands, expected output.

## Promotion checklist (when POC graduates)
- Replace hardcoded values with config/env.
- Add the missing error paths the POC skipped.
- Add at least one unit test per public function.
- Move from single-file to module structure.
- Re-read AGENTS.md and align.

## Anti-patterns
- "While I was at it I refactored the schema" — no.
- Adding a UI when the user asked for a CLI POC — no.
- Building a generic framework when one concrete case suffices — no.
