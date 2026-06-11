# Frontend Design — 3xtrology

> Status: **DRAFT**
> Stack: **React + Vite + TypeScript**, deployed as a static SPA to
> CloudFront/S3. Styling: Tailwind. State: TanStack Query for server
> state; Zustand for local UI state. Charts: D3 for the wheel; ECharts
> as a fallback for tabular visualizations.

## Why this stack

- **React + Vite**: fastest dev iteration; the team knows it; works
  fine as a static SPA on CloudFront. SSR not needed for MVP 0/1.
- **TypeScript**: shared chart/profile types generated from the
  FastAPI OpenAPI schema (`openapi-typescript`).
- **Tailwind**: ships fast, no design-system overhead.
- **TanStack Query**: cache + refetch + retries built in; matches our
  REST API.
- **D3** for the chart wheel (custom geometry, aspect lines); ECharts
  for tables and history charts.

If frontend needs change (SEO for marketing pages, server-rendered
auth flows), we'd add **Next.js** behind CloudFront. Not now.

## Key screens (MVP 0 → 2)

| Screen | MVP | Notes |
|---|---|---|
| Landing / marketing | 2 | Public, SEO-friendly; could move to Next.js later |
| Login / signup | 2 | Cognito hosted UI or in-app form |
| Profile list (`/profiles`) | 0 | Card grid of saved profiles |
| Profile create/edit | 0 | Form + paste-and-parse input box |
| Profile detail | 0 | Tabs: 本命 (natal), 八字, transits, screenshots, ask |
| Natal chart wheel | 2 | D3 SVG; tap a body → deep-dive panel |
| Natal params table | 0 | The "本命盘参数" table |
| BaZi pillars | 0 | Vertical pillar layout + ten-gods grid |
| Synastry | 3 | Two-profile picker + combined chart |
| Screenshot library | 3 | Upload, gallery, analysis result drawer |
| Daily forecast home card | 3 | Personalized greeting + today's transits |
| Settings | 2 | Language, theme, account, data export |

## Component principles

- **Server-state in TanStack Query**, never duplicated into Zustand.
- One **`<ChartProvider>`** at the profile-detail level supplies chart
  payload to child panels (params table, wheel, narration).
- **Loading skeletons**, not spinners, for chart-heavy panels.
- **Empty states** explicitly designed (no profile, unknown birth
  time, AI offline → fall back to fixed text).
- **Error boundary per panel** so an AI panel failure doesn't blank
  the whole page.

## i18n

- `react-i18next` with namespaces per route.
- Reference text (`ref_western.text`) comes from backend already in the
  user's `locale`; not duplicated in frontend i18n bundles.
- All UI strings keyed; no hardcoded Chinese or English in components.
- Date/time formatted via `Intl.DateTimeFormat` with the user's locale
  + the profile's timezone.

## Theming

- Light + dark themes from MVP 2. Tailwind `class`-strategy dark mode.
- Chart wheel honors theme (the 测测 screenshot is dark; we'll start
  there as default for chart screens).

## Accessibility

- WCAG 2.1 AA target.
- Chart wheel needs a `<table>` alternative for screen readers
  (mirrors the params view).
- Color is never the only signal — aspect lines also have stroke
  patterns; elements (五行) also have iconography.

## Frontend build & deploy

- `pnpm` workspace if backend stays in same repo; otherwise standalone.
- Vite build → static assets → S3 → CloudFront invalidation on deploy.
- Environment config injected at build via `VITE_API_BASE_URL`,
  `VITE_COGNITO_*`. No runtime secrets in the bundle.

## Mobile

- Phase 1 = web only, but the layout is mobile-first (the 测测 screens
  we're benchmarking against are phone-shaped). Tailwind breakpoints
  target phone → tablet → desktop.
- Native apps are an MVP-5 / out-of-scope decision.
