# CuddlyNest — Q2 2026 Organic Growth Proposal

Private proposal microsite for CuddlyNest leadership (Ritesh Raj, Haitham Saead, Nitin Manchanda, Ysabel Rayo). Served via GitHub Pages at `https://theprojectseo.github.io/cuddlynest/`.

## Structure

```
/
├── index.html          — single-page proposal with 5 tabs
│                         (Overview · The Gap · 90-Day Plan · What We Need · Pricing)
├── assets/             — images, logos
├── robots.txt          — Disallow all (noindex)
└── README.md           — this file
```

## What's in it

A 90-day Q2 2026 engagement proposal covering:

1. **Overview** — five narrative arcs the quarter delivers + 24-month revenue forecast
2. **The Gap** — competitive benchmark vs OTAs + 8 foundation gaps + AI Overview baseline + keyword position chart
3. **90-Day Plan** — 18-page-type matrix + 9-workstream Gantt + 6 verifiable milestones + KPI targets table
4. **What We Need** — what we own vs what CuddlyNest owns + 10 engagement asks + security gate + SLA cadence
5. **Pricing** — 3 tiers ($8K / $12K / $15K) + ROI math + performance-aligned hybrid + next steps

## Data sources

All numbers sourced from:
- Ahrefs Site Explorer (March 2026 snapshot, US country filter, subdomains mode)
- DataForSEO Labs Keyword Overview (April 2026)
- Direct site audit on April 17, 2026 (HTTP requests against cuddlynest.com)

Charts rendered with Chart.js 4.4 via CDN. Inter + Fraunces + JetBrains Mono fonts via Google Fonts.

## Privacy

- All pages carry `<meta name="robots" content="noindex, nofollow">`
- Root `robots.txt` disallows all crawlers
- No links to this proposal from theprojectseo.com
- Shareable by URL only

## Updating the proposal

This is a one-time pitch document. If a re-issue is needed, edit `index.html` directly and push to `main` — GitHub Pages rebuilds automatically.

For monthly client reports post-engagement, follow the agency intelligence-report pattern: create `YYYY-MM/` subfolders, link from a portal `index.html`. See `surespace-intelligence`, `mobilemodular-intelligence`, or `x0pa-ai` repos for reference.

## Companion documents (in agency repo, not this site)

- `clients/cuddlynest/deliverables/2026-04/cuddlynest-2026-growth-architecture.md` — formal 12-month proposal
- `clients/cuddlynest/deliverables/2026-04/aditya-pre-meeting-brief.md` — internal coaching doc
- `clients/cuddlynest/deliverables/2026-04/saturday/ai-discoverability-audit.md` — markdown version of "The Gap"
- `clients/cuddlynest/deliverables/2026-04/saturday/90-day-roadmap.md` — markdown version of "90-Day Plan"
- `clients/cuddlynest/deliverables/2026-04/saturday/tracking-setup-brief-shamil.md` — technical spec for Shamil

## License

Proprietary. © TheProjectSEO 2026. Prepared for CuddlyNest only.
