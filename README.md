# World Quiz

A mobile-first learning app for memorising **world capitals** and **flags**,
built as a full-stack portfolio project on a modern Angular ecosystem: **Nx,
Angular 22 (signals, zoneless), Native Federation microfrontends, Ionic,
Capacitor (iOS), Express 5, PostgreSQL** and a multi-level test strategy.

## 📸 Preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/70e61629-b2ee-4ea0-83af-fb3829073f7e" width="24.2%" alt="Home">
  <img src="https://github.com/user-attachments/assets/3209b891-80bf-4136-9e51-c8e3a27f18fc" width="24%" alt="Leaderboard">
  <img src="https://github.com/user-attachments/assets/52152c5a-7b5f-43e2-9e03-6c7f7ce41a59" width="24%" alt="Achievements">
  <img src="https://github.com/user-attachments/assets/b977cac8-81f7-42f7-a590-f1a80bb7f03e" width="24.2%" alt="Settings">
</p>

> **Project status: Phase 14b, sound, haptics and motion.**
> The workspace, CI, the 195-country dataset, the platform-independent quiz
> domain and the Ionic shell (welcome screen, tabs, Home, Achievements,
> Leaderboard with an honest "not available yet" state, Settings, light/dark
> design system, English/Russian UI) are in place. **Capitals and Flags
> quizzes are playable**: quiz setup lives in the shell, and each quiz is
> loaded at runtime from its own application over Native Federation. Players
> **sign in with Google before playing** (Apple sign-in comes with the iPhone
> app). Every finished quiz is **stored on the device** (IndexedDB) and sent
> to the account through an outbox; the API **re-grades it on the server**,
> and every device of the player rebuilds the same progress from the
> account's history. **Any flawless game competes**: a quick round or a time
> attack reaches the public board of the four settings it was played with (56
> boards), ranked by the server from the run it replayed itself, and the
> results screen says which place it earned. The boards show nicknames only;
> players browse them with the same four controls the quiz setup uses, see
> their own row pinned wherever they stand, keep a record per board and
> choose their public nickname. A separate **server-rendered site** (`apps/site`, English and
> Russian) publishes the Privacy Policy, the Terms and the public
> leaderboards. Countries answered wrongly can be practised from Home or the
> quiz setup. Cypress journeys cover every mode, sign-in, sync, achievements,
> the leaderboard, the site and the phone layout. Every commit produces deployable artefacts — container
> images for the API and the site, static bundles for the app — configured
> per environment at start-up; no environment is hosted yet. This README only describes what exists; planned items are
> marked as such.

## Live

| What          | Address                                                                |
| ------------- | ---------------------------------------------------------------------- |
| App           | https://world-quiz-shell.netlify.app                                   |
| Capitals quiz | https://world-quiz-capitals.netlify.app (loaded by the app at runtime) |
| Flags quiz    | https://world-quiz-flags.netlify.app (loaded by the app at runtime)    |
| API           | https://world-quiz-api-staging.onrender.com (`/health`)                |
| Images        | `ghcr.io/vadimkosenkov/world-quiz-api` (built by CI)                   |

Hosted on free tiers: Netlify for the three static apps, Render for the API
(it sleeps after 15 minutes without traffic, so the first request then takes
about a minute), Neon for PostgreSQL. Dashboards: Netlify
`app.netlify.com`, Render `dashboard.render.com`, Neon `console.neon.tech`.
How to operate it: [docs/deployment/runbook.md](docs/deployment/runbook.md).

## Product in one minute

- **Capitals** (country → capital) and **Flags** (flag → country), for 195 countries.
- **Easy:** choose from four options. **Hard:** type the answer or dictate it with the iOS keyboard. Answers are matched locally, typo-tolerant, in English and Russian.
- **Training modes:** Fixed, Endless, Timed (60 s), Practice Mistakes, by region or worldwide.
- **Mastery and achievements** track real learning progress per region.
- **Global leaderboards** are fed by ordinary games: play a quick round or a time attack without a single mistake and it ranks on the board of its own category, region, difficulty and mode (56 boards).
- **Offline-first:** play and progress work without a network; results sync later without duplicates.
- **Sign in with Apple / Google**, light/dark themes, Liquid Glass-inspired UI.

Screenshots will be added once both categories are playable. The visual direction
comes from a Figma prototype; its placeholder data is not used.

## Architecture

```mermaid
flowchart LR
  subgraph Client["iOS (Capacitor) / Web"]
    Shell["shell (host)"] -->|Native Federation| Capitals["capitals (remote)"]
    Shell -->|Native Federation| Flags["flags (remote)"]
  end
  Domain["libs/quiz/domain<br/>pure TS rules"]
  Shell & Capitals & Flags -.-> Domain
  API["api (Express)"] -.-> Domain
  Shell -->|REST| API --> DB[(PostgreSQL)]
  Site["site (Angular SSR)"] -->|REST| API
```

The same quiz rules run in the browser (offline play) and on the server
(result validation). More: [architecture overview](docs/architecture/overview.md).

## Technology stack

| Area                     | Choice                                                            | Status                           |
| ------------------------ | ----------------------------------------------------------------- | -------------------------------- |
| Monorepo                 | Nx 23 (integrated, tag-enforced boundaries)                       | ✅                               |
| Frontend                 | Angular 22 (standalone, zoneless, signals), esbuild               | ✅ skeleton                      |
| Microfrontends           | Native Federation 22 (shell host + capitals and flags remotes)    | ✅                               |
| Mobile UI                | Ionic 9 (iOS mode), design tokens, Liquid Glass                   | ✅                               |
| i18n                     | Transloco, English + Russian, `Intl.PluralRules`                  | ✅                               |
| State                    | Angular signal stores (no NgRx)                                   | ✅                               |
| Native (iOS)             | Capacitor 8 (Preferences plugin in use)                           | 📐 Phase 13                      |
| Backend                  | Node 24, Express 5, Zod, esbuild (ESM)                            | ✅ skeleton                      |
| Database                 | PostgreSQL + Drizzle ORM (PGlite for tests and development)       | ✅                               |
| Auth                     | Sign in with Apple, Google; server-verified tokens                | ✅ web: Google · 📐 Apple on iOS |
| Offline                  | IndexedDB (Dexie) + outbox sync                                   | ✅                               |
| SSR                      | Separate Angular SSR `site` app (prerendered + server-rendered)   | ✅                               |
| Quiz domain              | Pure TS engine, seeded questions, typo-tolerant matching, mastery | ✅                               |
| Country data             | 195 countries (en/ru), UN M49 regions, `flag-icons` SVGs          | ✅                               |
| Unit/component/API tests | Vitest 4, Angular TestBed, supertest, PGlite                      | ✅                               |
| E2E                      | Cypress 15                                                        | ✅ every user journey            |
| CI                       | GitHub Actions + `nx affected`                                    | ✅                               |
| Accessibility            | axe (WCAG 2.2 A/AA) on every screen, in the E2E suite             | ✅                               |
| Installable (PWA)        | Manifest, icons, offline service worker                           | ✅                               |
| Delivery                 | Container images (GHCR), static bundles, staging/production       | ✅ pipeline · 📐 not hosted yet  |
| iOS                      | Capacitor 8, quizzes bundled in, native sign-in, Keychain         | ✅ simulator · 📐 TestFlight     |

✅ implemented · 📐 designed and approved, not implemented yet

## Repository layout

```
apps/
  shell/       Angular host application
  capitals/    Capitals quiz, loaded by the shell as a federated remote
  flags/       Flags quiz, loaded by the shell as a federated remote
  api/         Express API: sessions graded on the server, Drizzle schema + migrations
  site/        Public SSR site: legal pages (prerendered), leaderboards (server-rendered)
  shell-e2e/   Cypress tests
libs/
  quiz/domain/    Pure TypeScript quiz rules (no Angular, DOM or Node)
  quiz/countries/ 195-country dataset (English/Russian) and flag paths
  shared/design-tokens/ Design tokens (CSS custom properties) for the app and the site
  client/ui/       Design system: themes, glass, UI components
  client/i18n/     Transloco setup and English/Russian translations
  client/settings/ Theme and language settings, storage, document sync
  client/auth/     Sign-in state, API calls, bearer interceptor, Google button
  client/progress/ Progress on the device (IndexedDB), outbox, sync with the account
  client/quiz-ports/   Tokens and interfaces shared by the shell and the remotes
  client/quiz-feature/ Quiz play and results screens used by the remotes
  shared/util/ Pure TypeScript helpers
  shared/contracts/ Zod schemas of the API contract (server and client)
docs/          Architecture, decisions (ADRs), domain rules, testing, deployment
```

## Getting started

Requires **Node 24.15+** (`nvm use`).

```bash
npm ci
cp apps/api/.env.example apps/api/.env   # once: Google + dev sign-in for the API
npm run start:quiz     # shell + Capitals + Flags + API: http://localhost:4200
```

| Task                                      | Command          |
| ----------------------------------------- | ---------------- |
| All checks (lint, typecheck, test, build) | `npm run check`  |
| Unit/component/API tests                  | `npm run test`   |
| Cypress E2E                               | `npm run e2e`    |
| Formatting                                | `npm run format` |
| Dependency graph                          | `npm run graph`  |

Details: [setup](docs/development/setup.md) · [environment](docs/development/environment.md) · [troubleshooting](docs/development/troubleshooting.md).

## Documentation

| Topic                            | Document                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------ |
| Architecture overview and phases | [docs/architecture/overview.md](docs/architecture/overview.md)                 |
| Nx workspace and boundaries      | [docs/architecture/nx.md](docs/architecture/nx.md)                             |
| Decisions (ADRs)                 | [docs/decisions](docs/decisions/README.md)                                     |
| Frontend (shell)                 | [docs/architecture/frontend.md](docs/architecture/frontend.md)                 |
| Backend (API, database)          | [docs/architecture/backend.md](docs/architecture/backend.md)                   |
| Public SSR site                  | [docs/architecture/site.md](docs/architecture/site.md)                         |
| Microfrontends (what runs today) | [docs/architecture/microfrontends.md](docs/architecture/microfrontends.md)     |
| Design system and Liquid Glass   | [docs/architecture/design-system.md](docs/architecture/design-system.md)       |
| Internationalization             | [docs/architecture/i18n.md](docs/architecture/i18n.md)                         |
| State management                 | [docs/architecture/state-management.md](docs/architecture/state-management.md) |
| Country dataset                  | [docs/domain/countries.md](docs/domain/countries.md)                           |
| Quiz engine                      | [docs/domain/quiz-engine.md](docs/domain/quiz-engine.md)                       |
| Hard-mode answer matching        | [docs/domain/answer-matching.md](docs/domain/answer-matching.md)               |
| Scoring                          | [docs/domain/scoring.md](docs/domain/scoring.md)                               |
| Achievements                     | [docs/domain/achievements.md](docs/domain/achievements.md)                     |
| Leaderboard rules                | [docs/domain/leaderboard.md](docs/domain/leaderboard.md)                       |
| Mastery rules                    | [docs/domain/mastery.md](docs/domain/mastery.md)                               |
| Testing strategy                 | [docs/testing/strategy.md](docs/testing/strategy.md)                           |
| CI/CD                            | [docs/deployment/ci-cd.md](docs/deployment/ci-cd.md)                           |

## Learning objectives

This project deliberately exercises technologies that are valuable for a
senior Angular engineer, and records _why_ each was chosen, including the
trade-offs, in ADRs:

- Nx monorepo architecture, project graph, affected builds, enforced boundaries
- Angular signals, zoneless change detection, modern control flow and DI
- Runtime microfrontend composition with Native Federation
- Angular SSR and hydration, and when _not_ to use it
- Ionic + Capacitor iOS delivery (signing, TestFlight, App Store)
- Express + PostgreSQL + ORM, API contracts and validation
- OAuth (Apple/Google) with server-side verification and secure token storage
- Offline-first design and idempotent synchronization
- Unit, component, integration, API and Cypress E2E testing
- GitHub Actions CI/CD

## Development workflow

Work happens on feature branches (`feat/*`), one coherent increment per pull
request. Every PR is reviewed and merged manually; `main` stays green.
