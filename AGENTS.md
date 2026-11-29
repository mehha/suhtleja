# Repository Guidelines

Use this file as the quick-start for contributors. Keep deeper guidance in `docs/rules`.

## Documentation Strategy
- Yes, putting rules under `docs/rules` is the right approach for this repo.
- `AGENTS.md` should stay concise and point to rule files, not duplicate all details.
- Rule sets:
  - `docs/rules/payload-official/*`: external Payload patterns and security notes.
  - `docs/rules/project/*`: Suhtleja-specific implementation rules (source of truth for app behavior).
- When changing behavior in `src/app/(frontend)`, update the matching file in `docs/rules/project/`.

## Project Structure
- Frontend app routes: `src/app/(frontend)`.
- Payload admin/API routes: `src/app/(payload)`.
- Domain config: `src/collections`, `src/blocks`, `src/fields`, `src/payload.config.ts`.
- Shared UI/logic: `src/components`, `src/hooks`, `src/providers`, `src/utilities`.
- Tests: `tests/int/*.int.spec.ts`, and `.tsx` for component tests (Vitest, jsdom), `tests/e2e/*.e2e.spec.ts` (Playwright).
- Runtime data/storage: Cloudflare D1 for Payload data, Cloudflare R2 for media/object storage.

## Frontend Feature Map
- `boards`: management hub `src/app/(frontend)/koduhaldus`, board play/edit routes `src/app/(frontend)/boards`, collection `src/collections/Boards/index.ts`, word forms `src/utilities/grammar` (word lists from `scripts/grammar`), rule `docs/rules/project/boards.md`.
- `connect-dots`: player route `src/app/(frontend)/connect-dots`, collection `src/collections/ConnectDotsPuzzles/index.ts`, management surface `src/app/(frontend)/koduhaldus`, rule `docs/rules/project/connect-dots.md`.
- Parent/child mode shared flow: `src/app/(frontend)/kodu/ParentUnlockDialog.tsx`, `src/app/(frontend)/kodu/modeActions.ts`, unlock route `src/app/(frontend)/next/parent-unlock/route.ts` (`src/utilities/parentUnlock.ts`), `src/utilities/uiMode.ts`, rule `docs/rules/project/parent-child-mode.md`.
- Shared speech pattern (`/next/tts-ms`): `src/app/(frontend)/next/tts-ms/route.ts`, rule `docs/rules/project/audio-tts.md`.
- `membership`: Stripe routes `src/app/(frontend)/next/stripe`, helper `src/utilities/membershipStatus.ts`, rule `docs/rules/project/membership.md`.
- `auth/profile`: `src/app/(frontend)/login`, `register`, `profile`, rule `docs/rules/project/auth-profile.md`.
- `symbols/AI helpers`: `src/app/(frontend)/next/{symbols,image-search,picture-bank,word-class,symbol-image,symbol-generate,groq}`, collection `src/collections/SymbolGenerations.ts`, picture bank lists and import `scripts/pildipank`, rule `docs/rules/project/symbols-ai.md`.
- `search`: `src/app/(frontend)/search`, `src/search`, rule `docs/rules/project/search.md`.
- `homepage`: block `src/blocks/SuhtlejaHomepage`, rule `docs/rules/project/homepage.md`.
- `content pages`: page route `src/app/(frontend)/[slug]`, blocks `src/blocks/HowItWorks`, `src/blocks/Contact`, rule `docs/rules/project/content-pages.md`.
- `media`: collection `src/collections/Media.ts`, rule `docs/rules/project/media.md`.
- `preview`: `src/app/(frontend)/next/preview`, `exit-preview`, `src/utilities/generatePreviewPath.ts`, rule `docs/rules/project/preview.md`.
- `seo`: metadata utilities `src/utilities/seo.ts`, `generateMeta.ts`, rule `docs/rules/project/seo.md`.
- `offline`: list `src/app/(frontend)/next/offline` (`src/utilities/offlineList.ts`), caches `src/utilities/offlineCache.ts` + `src/components/OfflineSync`, service worker `public/sw.js`, rule `docs/rules/project/offline.md`.
- `home screen app`: manifest `src/app/manifest.ts` (`src/utilities/webAppManifest.ts`), icons `public/icons` (`scripts/app-icons`), Koduhaldus hint `src/app/(frontend)/koduhaldus/InstallAppHint.tsx`, rule `docs/rules/project/install-app.md`.
- `feedback toasts`: Sonner Toaster in `src/app/(frontend)/layout.tsx`, redirect toasts `src/utilities/flashToast.ts` + `src/components/FlashToast.tsx`, rule `docs/rules/project/feedback-toasts.md`.
- `analytics`: Cloudflare Web Analytics (injected by Cloudflare, no repo code), sign-up funnel panel `src/components/MembershipFunnel` (admin dashboard), rule `docs/rules/project/analytics.md`.
- Route naming is Estonian: `kodu` = child home, `koduhaldus` = parent management, `tegevused` = legacy redirect to `koduhaldus`.

## Common Extension Flows
- New block:
  - Add block config/component in `src/blocks/<BlockName>`.
  - Register in `src/collections/Pages/index.ts` and `src/blocks/RenderBlocks.tsx`.
  - Run `pnpm generate:types`, then `pnpm payload migrate:create <name>` and `pnpm migrate`.
- New collection:
  - Add `src/collections/<Name>/index.ts`.
  - Register in `src/payload.config.ts`.
  - Run `pnpm generate:types`, then `pnpm payload migrate:create <name>` and `pnpm migrate`.
- New frontend feature route:
  - Add route under `src/app/(frontend)/<feature>`.
  - Add/update project rule doc under `docs/rules/project/`.
  - Document data source (collection/global/static), auth gate, and side effects.

## Security and Data Integrity Baseline
- For Local API operations acting on behalf of a user, enforce access control explicitly (see `docs/rules/payload-official/security-critical.mdc`).
- Customers can register, so every customer is a logged-in Payload user. Never use `authenticated` or default access for content writes or for reading other users; see `docs/rules/project/access-control.md`.
- In hooks, pass `req` to nested Payload operations to preserve transaction context.
- Keep `dynamic = 'force-dynamic'` on auth/cookie-dependent routes unless you intentionally redesign caching.
- Production D1 migrations run in deploy: `pnpm deploy` (and the GitHub Actions deploy on push to `master`) runs `deploy:database` (`payload migrate` + `PRAGMA optimize`) before deploying the app. `push: false` stays, so every schema change needs a committed Payload migration.
- Local migrations: after a schema change (collection, field or block config), agents run `pnpm payload migrate:create <name>` and then `pnpm migrate` themselves, without asking. Review the generated migration before committing it; it must contain only the intended changes. These commands use the local D1. Agents must not run `migrate:remote`, `deploy:database`, `pnpm deploy` or any command with `NODE_ENV=production` unless explicitly authorized. `.claude/settings.json` blocks these commands for Claude.
- Before applying a generated migration, look for table rebuilds: a `__new_<table>` that is filled from the old table, which is then dropped and renamed. Drizzle does this for changes SQLite can't make in place, such as a new column default or dropping a column with a foreign key. On D1, `PRAGMA foreign_keys=OFF` has no effect, so dropping the old table cascade-deletes rows in its child tables (arrays, blocks and their versions), and the copy fills columns new in that migration with their own names as text. Write those migrations by hand with `ALTER TABLE ... ADD` and `CREATE TABLE` instead (example: `src/migrations/20261025_094741_homepage_sections.ts`).
- The deploy workflow runs `tsc --noEmit`, `pnpm lint` (errors fail it, warnings don't), `pnpm test:int`, the member flow test and the device tests before any migration. `tests/int/migrations.int.spec.ts` fails when a migration's `up()` rebuilds a table, so a generated rebuild can't reach production unnoticed.
- `payload` is patched (`patches/payload@3.94.2.patch`: it reads the `pbkdf2-sha256-v2-` password hashes an earlier patch created). `auth.passwordHashIterations: 100000` in `src/payload.config.ts` keeps hashing within Workers' limit (upstream since 3.93.0). When upgrading Payload, follow the README's Payload 3.90.0 upgrade notes to drop or recreate the patch.

## Build and Test Commands
- `pnpm install` (Node 22.23.5+ or 24.22.3+, pnpm 9 or 10).
- `pnpm dev` for local development.
- `pnpm lint` / `pnpm lint:fix`.
- `pnpm test:int`, `pnpm test:e2e`, `pnpm test`.
- `pnpm test:e2e` runs against `pnpm dev` by default (one worker on CI), on five projects (`playwright.config.ts`): `desktop`, `mobile` (Pixel 7), `iphone` (iPhone 15), `ipad` (iPad gen 7) and `android-tablet` (Galaxy Tab S4). iPhone and iPad run WebKit, so install it once with `pnpm exec playwright install chromium webkit`. Pick devices with `--project=ipad`.
  - Smoke tests (`tests/e2e/smoke.e2e.spec.ts`) only read public pages. `SMOKE_BASE_URL=https://suhtleja.ee pnpm test:e2e` runs them against a deployed site. CI runs them against production after every deploy.
  - The member flow test (`tests/e2e/member-flow.e2e.spec.ts`) registers an account, starts a trial with a signed Stripe webhook event, unlocks the parent view with a PIN, puts a board on the child home, gives it a compound and checks that it speaks. It needs the server's `STRIPE_WEBHOOK_SECRET` (read from the same `.env*` files) and skips itself against a deployed site. The global teardown deletes the `e2e-*@suhtleja.test` accounts it creates. CI runs it before deploying, on a throwaway local D1. It runs on `desktop` and `mobile`.
  - Before the tests, a global setup (`tests/e2e/global-setup.ts`, about 40 s) makes the dev server compile every API route and page they use: a page or route compiled during a test made the dev server reload the open pages, or a server action fail, and the tests on them failed (5-12 of a cold run). The API routes take a plain request; the pages take a browser (Chromium, or WebKit where only that is installed), as an e2e member in the parent view, since a page compiled for a plain request got another server action id once the browser compiled its client side. A visit that breaks off is tried again. Tests against a production build (`next build`/`next start`) were not an option: `NODE_ENV=production` switches the bindings to the remote, production D1 and R2 (`getCloudflareContext.ts`, `"remote": true` in `wrangler.jsonc`).
  - The dev server takes its local D1 and R2 from one platform proxy per process (`src/utilities/getCloudflareContext.ts`). Don't call `getPlatformProxy()` per request: each call starts another workerd process that never closes, and on CI the dev server ran the runners out of memory that way (2026-11-02).
  - The device tests run on the touch projects (phones and tablets; the tablet is the child's main device). Each worker makes a member with boards and a game through the API (`tests/e2e/touch.ts`). `devices.e2e.spec.ts` taps through the child's pages (home, board, PIN dialog, game): tiles square, in the board's reading order and clear of the bars, words whole, targets big enough for a finger. `devices-parent.e2e.spec.ts` does the parent's pages (login, register, profile, Koduhaldus, the home in the parent view, the menu, the board, compounds and game editors and their dialogs). Every page is checked upright and turned sideways with `expectTouchFriendly`: named controls, 24px targets, 16px text fields on phones, no sideways scroll (see `docs/rules/project/ui-components.md`, "Touch Screens"). Speech is a stand-in, so they need no speech key, only `STRIPE_WEBHOOK_SECRET` like the member flow test. CI runs them before deploying, with the member flow test.
- `pnpm generate:types`, `pnpm generate:importmap`.

## Coding and PR Conventions
- TypeScript-first. Use `PascalCase` for components, `camelCase` for utilities/hooks.
- Prefer shadcn/ui components from `@/components/ui` when possible.
- If a needed shadcn component is missing locally, install it instead of building a duplicate custom primitive. Reference: `https://ui.shadcn.com/docs/components`.
- Keep diffs scoped and avoid unrelated refactors.
- Follow Conventional Commits.
- PRs should include: what changed, why, test evidence, and any schema/env impact.
