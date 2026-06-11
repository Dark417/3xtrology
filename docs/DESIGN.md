# DESIGN — 3xtrology

> Living catalog of **all features** for the product. New features get
> appended here first, then broken into tasks in `TASKS.md`. Each
> feature has a stable **F-ID** (e.g., F-12). IDs never get reused.

---

## 1. Product summary

3xtrology is a multi-profile fortune-analysis web app. A logged-in user
maintains a collection of **person profiles** (themselves + people they
know) and runs deep analysis on each profile using two engines:

- **Western astrology** (natal chart, 本命盘) — planets, houses,
  aspects, modern + classical interpretations.
- **八字 / BaZi** (四柱) — pillars, 天干地支, 五行, 十神.

Analysis is enriched by an AI narrator. The user can also **upload
chat screenshots** with a person and have AI extract relationship
signals to combine with the chart-based reading.

Reference interpretation tables are seeded, fixed, and shared across
users; per-person variance modulates intensity/energy, not the base
text.

---

## 2. Feature catalog

### 2.1 Accounts & user management

- **F-1** Email + password registration, login, logout.
- **F-2** Password reset via email link.
- **F-3** Account profile (display name, avatar, locale, timezone).
- **F-4** Delete account (cascades to all owned person-profiles).
- **F-5** Social login (Phase 2): Google, Apple, WeChat.
- **F-6** Email verification on signup.

### 2.2 Person profiles ("档案")

A profile is a person the user wants to analyze. The logged-in user
always has a default `Self` profile.

- **F-10** Create profile with: nickname, relationship label (self /
  friend / partner / family / colleague / other), gender, birth date,
  birth time (with "unknown" flag), birth place (city → lat/lon/tz),
  current location (city), birth timezone, optional MBTI, optional
  avatar.
- **F-11** Paste-and-parse: paste a free-text blob (like 测测's example
  "豆豆、朋友、女、1999年2月1日18:00、出生于北京市东城区、现居上海市黄浦区")
  and auto-fill the form. Uses LLM extraction.
- **F-12** Edit profile, delete profile.
- **F-13** List all profiles owned by the user, sort by recent / by
  label.
- **F-14** Privacy: profiles are private to the owning user by default.

### 2.3 Western astrology engine (本命盘)

- **F-20** Compute the **natal chart**: Sun, Moon, Mercury, Venus,
  Mars, Jupiter, Saturn, Uranus, Neptune, Pluto, plus Asc/Dsc/IC/MC,
  with sign, exact degree, house, retrograde flag.
- **F-21** Compute **minor bodies**: Chiron, Ceres, Pallas, Juno, Vesta,
  Lilith, North/South Node.
- **F-22** Compute **aspects** between all bodies with orbs
  (conjunction, opposition, square, trine, sextile, +minor aspects as
  toggle).
- **F-23** Multiple **house systems**: Placidus (default), Whole Sign,
  Equal, Koch, Regiomontanus.
- **F-24** Toggle **modern vs classical** rulership / interpretation
  mode (see 测测's "现代" / "古典" toggle).
- **F-25** Chart **visualization** — circular wheel with signs, houses,
  bodies, aspect lines. Color-coded aspect types.
- **F-26** Tabular **parameter view** — body, sign+degree, house,
  retrograde (the "本命盘参数" screen).
- **F-27** Per-body deep-dive interpretation page (tap a body → its
  meaning in that sign + house + aspects).

### 2.4 Western astrology — derived charts

- **F-30** **天象 (current sky)** — today's planetary positions.
- **F-31** **行运 (transits)** — current sky overlaid on natal.
- **F-32** **三限 (tertiary progressions)**.
- **F-33** **次限 (secondary progressions)**.
- **F-34** **太阳返照 / 月亮返照** (solar / lunar returns).
- **F-35** **合盘 (synastry)** — two profiles overlaid; produces a
  comparison chart + aspects between charts.
- **F-36** **组合盘 (composite chart)** — midpoint chart between two
  profiles.

### 2.5 八字 / BaZi engine

- **F-40** Compute the **four pillars** (年/月/日/时柱) from birth data
  using true solar terms.
- **F-41** Compute **天干地支**, **五行 distribution**, **十神**,
  **纳音**, **空亡**, **神煞**.
- **F-42** Compute **大运** (decade fortunes) and **流年** (yearly
  fortunes).
- **F-43** Bazi-based **合婚** (compatibility) between two profiles.
- **F-44** Tabular pillar view + interpretation text per pillar.

### 2.6 AI narration & enrichment

- **F-50** **基础解读** — render fixed reference text joined from the
  computed placements.
- **F-51** **AI解读** (per-feature, like 测测's "DeepSeek解读") — Claude
  paraphrases and personalizes the joined reference rows. Never
  invents astrological rules.
- **F-52** **Q&A on chart** — user asks free-form questions ("我适合换
  工作吗", "我和她合适吗"); AI answers grounded in the chart data.
- **F-53** **Daily / weekly forecast** card per profile.

### 2.7 Chat-screenshot analysis

- **F-60** Upload one or more **chat screenshots** of conversations
  with a person, attached to that person's profile.
- **F-61** Multi-modal AI extracts: language, tone, emotional valence,
  recurring topics, conflict markers, affection markers, named
  entities, timeline.
- **F-62** Combine extracted signals with that person's chart for a
  **relationship-state reading**: "your chart says X, the chat says Y,
  here's the synthesis."
- **F-63** Screenshot library per profile (view, delete, re-analyze).
- **F-64** PII guardrails: faces/phone numbers/addresses auto-redacted
  before sending to the LLM (Phase 2).

### 2.8 Relationship analysis (multi-profile)

- **F-70** Pick any two saved profiles → run **synastry** (Western) +
  **合婚** (BaZi) → combined relationship report.
- **F-71** Quick-question banner like 测测's "我和她合适吗" — one-tap
  compatibility from the current profile to another saved profile.
- **F-72** Family / friend group analysis (3+ profiles) — Phase 3.

### 2.9 Reference data management

- **F-80** Seeded `ref_western` table (planet × sign × house × aspect
  → interpretation text, multi-language).
- **F-81** Seeded `ref_bazi` table (pillar / 干支 / 十神 → text).
- **F-82** Internal admin UI to edit reference rows (Content Editor
  role, Phase 2).
- **F-83** Versioning: each ref row has `version` + `lang`; the app
  reads the latest version per lang.

### 2.10 Subscriptions & quota (Phase 2)

- **F-90** Free tier with N AI calls / month, M profiles, K
  screenshots.
- **F-91** Premium tier — higher quotas, advanced features (returns,
  progressions, composite charts).
- **F-92** Stripe / WeChat Pay integration.

### 2.11 Sharing & social (Phase 3)

- **F-100** Generate a shareable image card of a chart (no PII).
- **F-101** Invite-a-friend (see 测测's "邀请好友" button).
- **F-102** Anonymous community pool of charts (opt-in) for pattern
  exploration.

### 2.12 Settings & meta

- **F-110** Language toggle: 简体中文 / English. Reference text stored
  per-lang.
- **F-111** Dark mode.
- **F-112** Data export — JSON dump of all the user's profiles +
  generated reports.
- **F-113** GDPR-style data deletion request flow.

---

## 3. Cross-cutting design rules

- **DR-1** All interpretations sourced from `ref_*` tables. AI never
  invents rules.
- **DR-2** All external services (astrology compute, AI, geocoding,
  payment) sit behind one adapter module each.
- **DR-3** Birth-time-unknown is a first-class case — UI must show
  what's still derivable and hide what isn't.
- **DR-4** Every feature must work in both 简体中文 and English at
  launch.

---

## 4. Open product questions

- Should "Self" profile be auto-created on signup, or explicitly added?
- Free-tier limits: what numbers?
- Are chat screenshots stored raw, or only after redaction/extraction?
- Default chart house system at launch?
