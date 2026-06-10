# Astrology Engine — Source Selection

> Status: **DRAFT — recommendation, awaiting decision (T-001, T-002)**
> This is the single most consequential technical choice in the project.
> Every chart we ever render derives from whatever we pick here.

---

## What we need

For **Western astrology** (F-20 … F-36):
- Accurate planetary positions for any date 1900–2100 (and ideally
  much wider) to **arc-minute precision**.
- House cusps for multiple house systems.
- Aspects, retrograde, lunar nodes, minor bodies (Chiron, asteroids),
  Lilith.
- Transits, progressions, returns, synastry, composites.
- Permissive license for a commercial SaaS, **or** affordable
  per-request hosted API.

For **八字 / BaZi** (F-40 … F-44):
- Four pillars from a Gregorian datetime + timezone, using **true solar
  terms** (not the simplified lunar-month approximation).
- 天干, 地支, 五行, 十神, 纳音, optional 神煞.
- 大运 / 流年 derivation.

---

## Option matrix — Western

| Option | Type | Pros | Cons | License/Cost |
|---|---|---|---|---|
| **Swiss Ephemeris** (`pyswisseph`, `swisseph` for Node) | Local C library + bindings | Industry gold standard. Used by astro.com, 测测, and basically every serious astrology product. Arcsecond precision. Full house systems, asteroids, fixed stars. Offline. | C dependency to build/package; AGPL or commercial license; you ship the ephemeris data files (~10–100 MB). | **AGPL** for FOSS use *or* paid Astrodienst commercial license (~€750 one-time, last published price). Required if our app is closed-source. |
| **Kerykeion** (Python) | Wrapper over Swiss Ephemeris | Higher-level API; charts, aspects, synastry already implemented; nice dataclasses. | Inherits Swiss Ephemeris licensing. Smaller community. | AGPL (same as swisseph). |
| **circular-natal-horoscope-js** | Pure JS | No C deps, runs in browser. | Lower precision; not all house systems; less battle-tested. | MIT. |
| **NASA JPL DE440 + Skyfield (Python)** | Astronomical-grade ephemeris | Public domain, no commercial license worries. Extreme precision. | No astrology primitives (no houses, no aspects); we'd build a lot. | Public domain ephemeris + MIT for Skyfield. |
| **AstrologyAPI.com** | Hosted API | Zero infra; no licensing headache. | Per-request cost (~$0.01–0.05/call); vendor lock-in; latency; data sent off-platform. | ~$30–100/month tiers. |
| **Astrologer API (RapidAPI / Kerykeion-based)** | Hosted API | Same engine as Kerykeion, hosted. | Vendor lock-in; pricing tiers; rate limits. | Free tier + paid. |
| **Prokerala API** | Hosted API | Vedic + Western coverage. | Vedic-first; pricing; data egress. | Paid. |

### Recommendation — Western

**Swiss Ephemeris via `pyswisseph`, wrapped behind an adapter.**

Why:
- It is the source of truth used by the apps we're benchmarking against
  (测测, AstroSeek, astro.com).
- Local compute = no per-request cost, no latency tax, no PII leakage
  to a third party.
- Kerykeion can be added on top if its higher-level primitives save us
  time, but we own the adapter so we can drop it.

License action item: **purchase the Astrodienst commercial license**
before public launch (MVP 2). For MVP 0/1 (private dev), AGPL terms are
fine because the app isn't distributed publicly yet. **Track this as a
launch blocker.**

Fallback / hedge: keep the adapter interface narrow enough that we
could swap to a hosted API in a week if Swiss Ephemeris licensing
becomes untenable.

---

## Option matrix — BaZi

| Option | Type | Pros | Cons | License |
|---|---|---|---|---|
| **lunar-python** | Python lib | Mature Chinese calendar lib. Solar terms, four pillars, 干支, 五行, 十神, 大运, basic 神煞. Well-tested in zh community. | Docs mostly in Chinese; smaller English ecosystem. | MIT. |
| **6tail/lunar** (Java/JS/etc.) | Same author, multi-lang | Same data model across languages. | Same as above. | MIT. |
| **sxtwl (寿星天文历)** | C++ + Python binding | Astronomically rigorous (true ephemeris-based solar terms). | More raw — you implement BaZi rules on top. | LGPL. |
| **Custom from scratch** | — | Total control. | Months of work for what's already solved. | — |

### Recommendation — BaZi

**`lunar-python` behind an adapter.** Drop in directly. If we later need
finer-grained solar term timing (edge cases right at term boundaries),
swap the under-the-hood compute to `sxtwl` while keeping the same
adapter surface.

---

## Adapter contract (sketch)

```python
# backend/astro/western.py
class NatalChart(TypedDict):
    bodies: dict[Body, BodyPosition]   # sign, degree, house, retrograde
    houses: list[HouseCusp]            # 12 cusps
    aspects: list[Aspect]
    meta: ChartMeta                    # house system, ephemeris version

def compute_natal(
    birth_dt_utc: datetime,
    lat: float,
    lon: float,
    house_system: HouseSystem = HouseSystem.PLACIDUS,
) -> NatalChart: ...

def compute_synastry(a: NatalChart, b: NatalChart) -> Synastry: ...
def compute_transits(natal: NatalChart, when_utc: datetime) -> Transits: ...
```

```python
# backend/astro/bazi.py
class BaZiChart(TypedDict):
    pillars: dict[Pillar, PillarValue]  # year/month/day/hour
    elements: dict[Element, int]
    ten_gods: dict[Pillar, TenGod]
    luck_cycles: list[LuckCycle]        # 大运

def compute_bazi(birth_dt_local: datetime, tz: str) -> BaZiChart: ...
```

Both functions are **pure**. Same input → same output. They never reach
the network or the DB. Caching at the report layer, not here.

---

## Decision required

Before T-010 / T-020 can start:

1. Approve **Swiss Ephemeris (pyswisseph)** for Western? (Yes / hosted-API instead / other)
2. Approve **lunar-python** for BaZi? (Yes / other)
3. Acknowledge the Astrodienst commercial-license action item before
   MVP 2 launch.
