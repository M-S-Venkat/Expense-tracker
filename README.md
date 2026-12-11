# Spendly (placeholder name)

Personal + group expense tracker for India: monthly spending, trips, splits, UPI settle-up, bank/statement import.

> "Spendly" is a placeholder. The Android package id is **not** final: do not publish to Play Store before choosing the real name (see docs/06).

## Status
Built: Phase 1a (phone sign-in with a dev code, offline entry, accounts, categories, budgets, monthly view, app lock, two-way sync) and Phase 1b (trips, groups with invite codes, equal/exact/percent splits, balances, settle-up) and Phase 1c (CSV/Excel statement import, read on the device). Redesigned screens (theme in `apps/mobile/src/design/theme.ts`), search, transfers, account editing, custom categories, CSV export and in-app account deletion. Tried on web only, not yet on a phone. Release preparation done in code: Google sign-in, consent and privacy policy (draft, with placeholders), data export, rate limits and security headers, production build and Render blueprint. See [DEPLOY.md](DEPLOY.md). Not yet deployed. Still open: dark mode, onboarding, crash reporting.

Review the docs in order:

1. [Product scope](docs/01-product-scope.md): who it is for, MVP vs later
2. [Architecture](docs/02-architecture.md): stack, repo layout, offline sync, security
3. [Data model](docs/03-data-model.md): Postgres schema, money and split rules
4. [API outline](docs/04-api.md): endpoints, sync protocol
5. [Screens](docs/05-screens.md): navigation and screen list
6. [Roadmap and open questions](docs/06-roadmap-and-open-questions.md): phases, risks, decisions needed

## Decisions already made
- React Native (Expo, dev builds), TypeScript, Android first, iOS-compatible code
- Personal and group expenses both in MVP
- INR only at launch (currency column kept for later)
- Fresh codebase; `floranguyen0/mmas-money-tracker` (Flutter, MIT) is a UX reference only

## Getting started
```
npm install
npm test                  # shared + api + app data layer, no database needed
npm run typecheck

# database (connection strings in .env, see .env.example)
cd services/api
npm run db:migrate && npm run db:seed
npm run dev               # API on :3000

# app, in another terminal (Android emulator or phone)
cd apps/mobile
npx expo start

# or in a browser: builds the web app and serves it on http://localhost:8081 (re-run after code changes)
npm run web
```
A real phone needs the computer's address: `EXPO_PUBLIC_API_URL=http://<your-pc-ip>:3000 npx expo start`.
With `OTP_MODE=dev` anyone on your network can sign in as any number, so use it only on a trusted network.

Layout: `packages/shared` (money, splits, sync contract), `services/api` (NestJS + Drizzle), `apps/mobile` (Expo Router; data layer in `src/data`).
