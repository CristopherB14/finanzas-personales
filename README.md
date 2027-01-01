<h1 align="center">Klaro</h1>
<p align="center"><b>Personal finance, made clear.</b><br/>An offline-first web app to track income, expenses, transfers, investments and budgets.</p>

<p align="center">
  <a href="https://finanzas-personales-liart.vercel.app/"><img src="https://img.shields.io/badge/website-open-2DD4BF?style=for-the-badge" alt="Website" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-111827?style=for-the-badge" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-3ECF8E?style=for-the-badge" alt="Supabase" />
  <img src="https://img.shields.io/badge/PWA-offline--first-A78BFA?style=for-the-badge" alt="Offline-first PWA" />
</p>

<p align="center">
  <img src="docs/images/landing.png" alt="Klaro landing page" width="85%" />
</p>

## Why I built it

I wanted to replace a personal-finance spreadsheet with something that works on the phone, without signal, and still shows the big picture: net worth, savings rate and how many months an emergency fund would last. Klaro is built for everyday people, not financial analysts.

## Features

- **Dashboard** with net worth, savings, a status traffic light and emergency-fund months.
- **Income, expenses, transfers and investments**, in ARS and USD with live exchange rates.
- **Budgets** per category or subcategory, as a fixed amount or a % of income, with alerts at 80% and 100%.
- **Recurring expenses** with automatic creation and Google Calendar reminders.
- **Payments** of expenses through Mercado Pago Checkout Pro.
- **Works offline**: data lives in IndexedDB and syncs automatically when the connection returns. Installable as a PWA.
- **Secure by default**: Supabase Auth and Row Level Security on every table.

## Design decisions

Each one is written up as an Architecture Decision Record in [`docs/adr/`](docs/adr/):

| Decision | Why |
| --- | --- |
| [Offline-first with Dexie + Supabase](docs/adr/0001-offline-first-dexie-supabase.md) | The app has to work without signal and sync later |
| [Money as integer cents](docs/adr/0002-money-as-integer-cents.md) | No floating-point rounding errors in balances |
| [Client IDs for idempotent sync](docs/adr/0003-client-id-sync-idempotency.md) | Retrying a sync never creates duplicates |
| [Service role only for Google OAuth](docs/adr/0004-google-oauth-service-role-only.md) | Google tokens are never readable from the browser, even by their owner |
| [Multi-currency ARS/USD](docs/adr/0005-multi-currency-ars-usd.md) | Each transaction keeps the amount as entered and its conversion |
| [Mercado Pago Checkout Pro](docs/adr/0006-mercadopago-checkout-pro.md) | Payments without handling card data |
| [Recurring expenses with an RRULE subset](docs/adr/0007-recurring-expenses-rrule-subset.md) | Enough flexibility without a full calendar engine |

## Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI, Recharts |
| Backend | Supabase: PostgreSQL, Auth, Row Level Security |
| Offline | Dexie (IndexedDB) and a Service Worker |
| Integrations | Google Calendar API, Mercado Pago, BNA / dolarapi exchange rates |

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full breakdown and the sync flow.

## Quick start

```bash
npm install
cp .env.example .env.local   # fill in your Supabase project (see docs/environment.md)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To set up the database, run every file in `supabase/migrations/` against your Supabase project, in
filename order (via the SQL Editor or the Supabase CLI). See
[`docs/DATABASE.md`](docs/DATABASE.md) and [`docs/deploy.md`](docs/deploy.md).

## Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build (also type-checks) |
| `npm run start` | Run the production build |
| `npm run lint` | ESLint |

There is no automated test suite yet; see [`docs/testing.md`](docs/testing.md) and [`ROADMAP.md`](ROADMAP.md).

## Documentation

This repo is documented for both humans and AI coding agents (see [`CLAUDE.md`](CLAUDE.md), the
entry point for Claude Code).

| Doc | Contents |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | AI agent entry point: conventions, constraints, workflow |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | System design, folder structure, sync flow |
| [`DECISIONS.md`](DECISIONS.md) / [`docs/adr/`](docs/adr/) | Why things are built the way they are |
| [`ROADMAP.md`](ROADMAP.md) | What's done, shipped beyond MVP, and not started |
| [`TODO.md`](TODO.md) | Actionable pending work |
| [`KNOWN_ISSUES.md`](KNOWN_ISSUES.md) | Known gaps and sharp edges |
| [`CHANGELOG.md`](CHANGELOG.md) | Change history |
| [`docs/api.md`](docs/api.md) | API routes |
| [`docs/auth.md`](docs/auth.md) | Auth flow |
| [`docs/DATABASE.md`](docs/DATABASE.md) | Schema, RLS, relations |
| [`docs/environment.md`](docs/environment.md) | Environment variables |
| [`docs/deploy.md`](docs/deploy.md) | Deployment process |
| [`docs/testing.md`](docs/testing.md) | Testing strategy |
| [`docs/conventions.md`](docs/conventions.md) | Coding conventions |
| [`docs/domain.md`](docs/domain.md) | Business terminology & rules |
| [`docs/scripts.md`](docs/scripts.md) | npm scripts & migrations |

## Project structure

```
src/app/          Routes (landing, auth, dashboard, transactions, budget, ...)
src/components/   UI, charts, layout, forms
src/lib/          Supabase, sync, financial calculations, local DB, payments, Google Calendar
supabase/         SQL migrations
docs/             Technical documentation
```

## Disclaimer

Klaro does not provide professional financial advice or investment recommendations.

## License

All rights reserved. The code is public so it can be read and reviewed.

---

Built by **Cristopher Benítez** · [LinkedIn](https://www.linkedin.com/in/cristopher-benitez) · [GitHub](https://github.com/CristopherB14)
