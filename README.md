# Multi-Entity Financial Consolidation Engine

Interactive demo showcasing a production-grade multi-entity financial consolidation system built on BigQuery + Apps Script + Connected Sheets.

## What This Demo Shows

- **Dashboard** — KPI cards + 5 interactive Chart.js visualizations (revenue by entity, revenue mix, margin trend, OpEx breakdown, headcount)
- **Consolidated P&L** — Full income statement across 4 entities (US/UK/DE/JP) with IC eliminations, FX-translated, vs prior variance
- **Balance Sheet** — Assets, liabilities, equity with IC AR/AP elimination and A=L+E reconciliation checks
- **Trial Balance** — Entity-level debit/credit verification in local currency and USD
- **FX Translation** — Closing/average/historical rates, CTA impact, rate trend charts
- **IC Eliminations** — Revenue/expense and AR/AP matching with nets-to-zero verification
- **Budget vs Actual** — Line-by-line variance analysis with favorable/unfavorable indicators
- **Headcount & Comp** — FTE by entity × department, average compensation, revenue efficiency
- **Data Quality** — 10 automated quality checks: freshness, schema, FK integrity, TB reconciliation, uniqueness
- **Pipeline Status** — 7 source system ingestion monitoring with sync history

## Tech Stack

- Vanilla HTML/CSS/JS (no framework dependencies)
- Chart.js 4.4.1 (CDN)
- Inter + IBM Plex Mono (Google Fonts)
- Dark/light theme via prefers-color-scheme

## Deploy to Vercel

### Option 1: Vercel CLI

```bash
npm i -g vercel
vercel
```

### Option 2: GitHub Integration

1. Push this repo to GitHub
2. Go to vercel.com/new
3. Import the repository
4. Vercel auto-detects the config — click Deploy

### Option 3: One-click

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/financial-consolidation-demo)

## Local Development

```bash
npm run dev
# Opens at http://localhost:3000
```

## Project Structure

```
financial-demo/
├── public/
│   ├── index.html      # Full application (single file, self-contained)
│   ├── favicon.ico      # Browser tab icon
│   └── og-image.png     # Social share preview (optional)
├── package.json         # Project metadata + scripts
├── vercel.json          # Vercel deployment configuration
└── README.md            # This file
```

## Architecture Reference

This demo represents the frontend visualization layer of a full-stack system:

```
ERP/CRM/HRIS → Apps Script Ingestion → BigQuery (Dimensional Model) → Connected Sheets / This Dashboard
```

The actual production system includes:
- Apps Script pipelines with OAuth, rate limiting, idempotent writes
- BigQuery canonical dimensional model (6 dimensions + 4 fact tables)
- FX translation engine (closing/average/historical rates)
- Intercompany elimination logic
- Data quality framework (freshness, schema, integrity, reconciliation)
- Connected Sheets templates for finance users

## License

Private — For demonstration purposes only.
