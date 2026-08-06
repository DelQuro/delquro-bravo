# DelQuro — Bravo (v1.0)

### The App Building Assistant — "Build Apps with Your Brain, Not Syntax"

![Zero Cost Build](https://img.shields.io/badge/build-%240-green)
[![CI](https://github.com/USER/REPO/actions/workflows/ci.yml/badge.svg)](https://github.com/USER/REPO/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue)
![License MIT](https://img.shields.io/badge/license-MIT-purple)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/USER/REPO)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/USER/REPO)
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template?template=https://github.com/USER/REPO)

---

## What Was Built

**DelQuro — Bravo (v1.0)** is an intuitive, visual, and natural-language application architect and blueprint generator built on **Next.js 16 App Router**, **React 19**, **TypeScript**, and **Tailwind CSS**. Users describe what they want to build in plain English ("with their brain, not coding"), and DelQuro generates:

1. **Structured App Specification:** Core features, domain rules, and target audience.
2. **Interactive Live Component & Screen Preview:** A live interactive sandbox rendering functional React 19 screens (Dashboard, Data Explorer, Settings) with mobile 375px viewport testing.
3. **TypeScript Component Code Blueprint:** Exportable, production-ready TSX server/client components and Zod validation schemas.
4. **$0 Zero-Cost Local Persistence:** Pre-seeded with demo blueprints (`PromptForge AI`, `QueryCraft`) stored in a local SQLite database (`./data/local.db`) with zero external DB servers required.

---

## Who It Is For

- **Beginner Software Creators & Entrepreneurs:** Turn product concepts into structured blueprints without struggling with boilerplate configurations.
- **Intro Developers & Rapid Prototypers:** Explore Next.js 16 App Router architecture and copy clean TypeScript code snippets into real workspaces.
- **Full-Stack Educators:** Teach modern web application architecture using interactive, offline-ready blueprints.

---

## Core User Flow

1. **Explore & Select:** Browse sample app blueprints from the pre-seeded local SQLite database or pick a quick template (`PromptForge AI`, `QueryCraft`, `FocusFlow`).
2. **Describe Idea:** Write a natural-language description of your application in the "Brain-to-App" architect form.
3. **Generate Blueprint:** The zero-cost AI engine generates a modular three-tier specification (`Frontend`, `Backend`, `Database`).
4. **Interact Live:** Click between generated screens (`Dashboard`, `Records Explorer`, `Settings`) in the **Live Interactive Preview** sandbox.
5. **Export & Refine:** Copy the TSX component code, download the JSON starter bundle, or refine the blueprint with natural-language instructions.
6. **Rate & Feedback:** Submit thumbs up/down feedback to help calibrate the architecture engine.

---

## Prerequisites & Exact Runtime Version

- **Node.js:** `v20.x` or higher (verified on `v20.20.2` via `.nvmrc`)
- **npm:** `v10.x` or higher
- **Git:** `v2.40+`
- **Cost Required:** **$0** (No paid accounts, API keys, or credit cards required for core execution).

---

## Fresh-Clone Quick Start ($0 Zero-Cost Verification)

Verify that DelQuro — Bravo runs cleanly on any fresh machine in airplane/offline mode:

```bash
git clone https://github.com/USER/delquro-bravo.git verify-app
cd verify-app
cp .env.test.example .env.local
npm ci
npm run build
npm test
npm run start
```

Open `http://localhost:3000` in your browser. The app will boot immediately in **$0 Demo Mode** with pre-seeded sample blueprints.

---

## All Scripts

| Script                  | Description                                                            | Cost / Dependencies |
| ----------------------- | ---------------------------------------------------------------------- | ------------------- |
| `npm run dev`           | Starts Next.js development server on port `3000`                       | `$0`                |
| `npm run build`         | Builds production application with App Router optimization             | `$0`                |
| `npm run start`         | Serves production build                                                | `$0`                |
| `npm run lint`          | Runs ESLint (`eslint . --max-warnings 0`) across all code              | `$0`                |
| `npm run lint:cost`     | Runs automated **$0 Cost Gate** verifying no mandatory paid SDKs       | `$0`                |
| `npm run gen:adapter`   | Generates a new `$0` adapter folder (`fake.ts`, `real.ts`, `index.ts`) | `$0`                |
| `npm run gen:free-tier` | Auto-generates `docs/free-tier.md` from `.env.example` annotations     | `$0`                |
| `npm run type-check`    | Enforces strict TypeScript verification (`tsc --noEmit`)               | `$0`                |
| `npm test`              | Runs unit & integration test suite (`vitest run`)                      | `$0`                |
| `npm run format:check`  | Verifies Prettier code formatting                                      | `$0`                |
| `npm run analyze`       | Runs production build with Next.js bundle analyzer enabled             | `$0`                |

---

## Environment Variables (with ZERO-COST first template)

All variables are documented in `.env.example`. By default, **zero variables are required** to boot, build, test, and run the app.

```ini
# AI_API_KEY — Optional API key for real OpenAI/Claude completion provider — Format: sk-... / sk-ant-... — Where: https://platform.openai.com — Required: NO for $0 (uses fake) — Cost: $0 baseline, $20/mo if real enabled — Demo fallback: fake deterministic adapter (src/lib/ai/fake.ts)
AI_API_KEY=

# DATABASE_URL — Optional connection string for Cloud SQL / Turso / Postgres — Format: file:./data/local.db or postgresql://... — Where: https://turso.tech — Required: NO for $0 (uses local SQLite file) — Cost: $0 baseline, $15/mo if paid tier used — Demo fallback: local SQLite/JSON persistence
DATABASE_URL=file:./data/local.db

# AUTH_SECRET — Optional secret key for production session signing and HMAC token verification — Format: 32+ hex/base64 chars — Where: generate via openssl rand -base64 32 — Required: NO for $0 (uses local dev secret fallback) — Cost: $0 baseline — Demo fallback: development dev-secret-key-zero-cost-local-only
AUTH_SECRET=dev-secret-key-zero-cost-local-only
```

---

## Testing Commands

1. **Strict TypeScript & Linter Gate:**
   ```bash
   npm run type-check
   npm run lint
   npm run lint:cost
   ```
2. **Unit & Integration Suite ($0 Fake AI/DB):**
   ```bash
   npm test
   ```
3. **End-to-End Suite against Production Build (Playwright):**
   ```bash
   npm run build
   npx playwright test
   ```
4. **WCAG AA Accessibility Automated Scan:**
   ```bash
   npx playwright test e2e/accessibility.spec.ts
   ```

---

## Architecture Overview

- **Presentation Layer:** React 19 Server Components for high SEO performance on landing and comparison pages; explicit `'use client'` interactive widgets for the `BlueprintViewer` and `AppBuilderWizard`.
- **API & Validation Layer:** Next.js 16 Route Handlers (`/api/generate`, `/api/export`, `/api/feedback`, `/api/health`) protected by sliding-window rate limiting and strict **Zod** input/output schemas.
- **Service Adapter Layer:** `$0 Adapter Factory` pattern (`createAdapter`) in `src/lib/adapters/factory.ts`. Automatically switches between `fakeAI` (deterministic offline mode) and `realAI` (live provider mode).
- **Persistence Layer:** Zero-cost local SQLite (`better-sqlite3`) in `src/lib/db/index.ts` with transparent fallback to `:memory:` for read-only containers.
- **Security & Headers:** Runtime HTTP headers (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `CSP`) enforced in `src/middleware.ts`; SSRF validation via `isSafeUrl()`.

---

## Deployment Instructions (Free Tiers)

DelQuro — Bravo deploys instantly to modern zero-cost hosting platforms:

1. **Vercel (Hobby Tier $0):**
   - Click the "Deploy with Vercel" badge above or import from GitHub.
   - Leave all environment variables blank to deploy in **$0 Demo Mode**, or add `AI_API_KEY` in project settings for live generation.
2. **Netlify (Starter Tier $0):**
   - Import repository; build command: `npm run build`; publish directory: `.next`.
3. **Cloudflare Pages / Docker / Self-Hosted:**
   - Works out of the box with standard `npm run build && npm run start`.

---

## Troubleshooting & Known Limitations

- **SQLite in Read-Only Environments:** If deployed to a read-only serverless container without persistent disk storage, the database adapter automatically falls back to an `:memory:` SQLite database. Pre-seeded demo blueprints remain accessible, but new feedback will reset on container restart unless connected to an external DB (`DATABASE_URL`).
- **Demo Mode Banner:** When `AI_API_KEY` is not present, the `DemoBanner` is visibly rendered at the top of the application to ensure transparency.
- **IP Address Trust Caveat:** Rate limiting uses `getClientIp()` from `x-forwarded-for`. This header is only trusted when hosting behind a reverse proxy (Vercel, Netlify, Cloudflare). If self-hosting directly on internet-facing TLS without a proxy, treat `getClientIp()` as best-effort abuse control.

---

## TL;DR Checklist for $0 Forever

- [x] No environment variable REQUIRED for baseline execution
- [x] Every external service has `fake.ts` + tests use fake deterministic adapters
- [x] Cost column and fallback annotations in `.env.example`
- [x] `npm ci && npm run build && npm test` passes offline / airplane mode
- [x] `DemoBanner` shows when fake mode active
- [x] `npm run lint:cost` passes in CI
- [x] Hosting documentation lists Vercel Hobby / Netlify Starter free tiers
- [x] No paid font/icon CDNs (uses local Lucide icons and system font stack)
- [x] **VERIFIED $0 BUILD**

---

## Legal & Compliance Disclaimers

All included legal templates (`/privacy`, `/terms`) are architectural drafts labeled:

> **Draft — requires professional review before commercial use.**

DelQuro — Bravo is provided "as is" under the MIT License.
