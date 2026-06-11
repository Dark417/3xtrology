# AI Integration — 3xtrology

> Status: **DRAFT**
> Goal: AI **paraphrases** and **synthesizes** astrology/八字 readings.
> AI **never invents** astrological rules. Every claim traces to a row
> in `ref_western` or `ref_bazi`.

## Models

| Use case | Provider | Model | Why |
|---|---|---|---|
| Chart narration (F-51) | Bedrock | Claude Sonnet 4.6 (or newest available on Bedrock) | Long-context, cheap, in-VPC |
| Chart Q&A (F-52) | Bedrock | Claude Sonnet 4.6 | Same |
| Profile paste-and-parse (F-11) | Bedrock | Claude Haiku 4.5 | Cheap structured extraction |
| Screenshot analysis (F-61) | Bedrock | Claude Sonnet 4.6 (vision) | Multi-image, structured output |
| Heavy reasoning / fallback | Anthropic API direct | Claude Opus 4.8 | When Bedrock model isn't available or context isn't enough |
| Daily forecast (F-53) | Bedrock | Claude Haiku 4.5 | Bulk, cheap |

Model selection lives in **one config module**, not scattered. Swap by
config, not code edits.

## Architectural pattern: grounded RAG over structured data

Every AI call has the same shape:

```
1. Compute the chart (pure function, deterministic).
2. Look up matching ref_* rows (deterministic SQL join).
3. Build a prompt with:
     - system rules (the "never invent" instruction)
     - the ref rows as labeled context [REF-123]
     - the user's question or the narration ask
4. Call the model with prompt caching on the system + ref context.
5. Parse out citations; reject responses without any citation.
6. Store in report_cache with the ref_ids it used.
```

The ref rows are the **knowledge base**. The model is the **stylist**.

## Prompt cache strategy

The system prompt + the reference rows for a chart are stable across a
narration AND across a follow-up Q&A. Use Anthropic prompt caching:

- Cache block 1: system rules (rarely changes).
- Cache block 2: chart placements + joined ref rows (changes per
  profile, but stable across many AI calls per profile).
- Variable block: user question / narration kind.

Target: ≥ 80% cache hit rate on the "ask follow-up" path.

## Grounding & hallucination control

- System prompt forbids astrological claims not in context.
- Response **must** include `[REF-<id>]` tags. Backend rejects
  responses without citations on chart narration and Q&A.
- Eval set: 50 golden questions with expected ref citations; CI run
  asserts the model still cites correctly.
- A "I don't have enough information" fallback is allowed and
  preferred over fabrication.

## Tool use / function calling

Where supported, the model gets two read-only tools:
- `lookup_ref(planet?, sign?, house?, aspect?, school?, lang?) → rows`
- `lookup_bazi(pillar?, gan?, zhi?, ten_god?, lang?) → rows`

This lets the Q&A path pull in extra context the initial prompt didn't
include, while keeping the model on-rails.

## Screenshot analysis (F-61)

- Images uploaded to S3 → presigned URLs supplied to Claude vision.
- Structured output schema (JSON):
  ```
  { tone: enum, valence: -1..1, topics: [string], conflict_markers: [...],
    affection_markers: [...], named_entities: [...], timeline_summary: text }
  ```
- Schema enforced via Anthropic tool use (forced JSON), not free text.
- PII redaction (F-64) inserted **before** the model call in Phase 3
  (faces blurred, phone/email/address regex-masked).

## Cost controls

- Per-user quota at API layer (free vs premium tiers).
- Hard request size cap; truncate ref context to top-N by relevance
  score.
- `report_cache.params_hash` makes regeneration free for unchanged
  inputs.
- Anthropic + Bedrock spend dashboards in CloudWatch, alarm at 80% of
  monthly budget.

## Privacy

- No raw birth dates in AI logs — only sign-degree-house tuples.
- Screenshot text **never** persisted to vendor logs; we disable logging
  on the Anthropic call (`anthropic_no_log` header where available) and
  use Bedrock-private mode.
- User content stays in the chosen AWS region.

## Eval

`evals/` folder ships in repo from MVP 2:
- 50 golden narrations (fixture chart + expected citations).
- 30 golden Q&A pairs.
- 20 labeled screenshots with expected extraction.
- CI runs the eval on every PR that touches prompts or model config;
  regressions block merge.
