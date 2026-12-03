# Coding agent guide

Read [README.md](README.md) for the full architecture and UI/auth conventions.
Run commands from the repository root. Use **Bun**, not npm, for dependencies.

## Install and generate Convex files

Prerequisites: Bun and Node.js (verified with Bun 1.4.4 / Node 22.23.5).

```sh
bun install --frozen-lockfile || bun install
```

The fallback may update `bun.lock`; review any lockfile diff before committing.
`src/convex/_generated/` is gitignored and absent in a fresh clone. Generate it
before tests or TypeScript checks; do not hand-write generated files.

For a configured development deployment, run `bunx convex dev --once` with the
development environment below. This syncs backend functions to that deployment;
never point an exploratory run at production.

For an isolated agent sandbox without a Convex account:

```sh
# First bootstrap creates the anonymous local deployment; on a fresh sandbox
# it reports missing VLY_CONVEX_AUTH_ISSUER and leaves provisional API types.
CONVEX_AGENT_MODE=anonymous bunx convex dev --once --typecheck disable

# Only on that anonymous LOCAL deployment, use auth.config.ts's existing
# non-secret issuer fallback, then rerun generation to completion.
CONVEX_AGENT_MODE=anonymous bunx convex env set VLY_CONVEX_AUTH_ISSUER https://freebuff.com
CONVEX_AGENT_MODE=anonymous bunx convex dev --once --typecheck disable

test -s src/convex/_generated/api.d.ts
test -s src/convex/_generated/server.js
test -s src/convex/_generated/dataModel.d.ts
# A failed bootstrap can create all three files but leave api typed as AnyApi.
# This check must pass, and the final dev command must exit 0.
! rg -q 'api: AnyApi' src/convex/_generated/api.d.ts
```

This starts an anonymous local Convex deployment and writes `.env.local` and
ignored generated files. It needs the Convex CLI/local-backend download on first
use; it does not require a signed-in cloud account. Confirm the CLI identifies
an anonymous local deployment before setting its variable; never apply this
sandbox recipe to an existing cloud or production deployment. The first
bootstrap's missing-issuer error is expected, but **not** successful generation:
its provisional `AnyApi` output produced 111 misleading TypeScript diagnostics.
After setting the local issuer and rerunning, codegen and `bun run build` both
exit 0 on unchanged main. Disabling Convex's own typecheck does not disable the
build's `tsc -b` check. This proves local generation/build only, not working
sign-in, email, or external integration flows. Never commit `.env.local`,
generated files, credentials, or local deployment state.

## Run and check

```sh
bun run dev       # Vite frontend; run bunx convex dev separately for backend dev
bun test          # Bun's test runner; there is no package.json "test" script
bun run lint      # eslint .
bun run build     # tsc -b && vite build (typecheck, then bundle into dist/)
bun run preview   # preview a successfully built frontend
```

Run affected tests first (for example `bun test src/tests/checkoutTotals.test.ts`),
then the full suite, lint, and build before handing back a change. No CI is
currently configured; report actual results, including existing failures.

Baseline at `e5977c7`, after **complete** anonymous local generation:

- `bun test`: **137 pass, 3 fail** — two `marketEvents.register` cases and
  `seller conversion tracking > counts only registrants who were not already sellers`.
  Those tests use the real wall clock to register for the fixed Nov 19, 2026
  founding event, which has already ended at the verification date.
- `bun run lint`: **0 errors, 19 warnings** (including generated-file warnings).
- `bun run build`: **passes**, zero TypeScript diagnostics and a Vite bundle.
  The earlier 111-diagnostic result used provisional `AnyApi` declarations after
  incomplete generation, not valid generated API types; no app or tsconfig
  changes are needed to clear it.

Do not silently fix unrelated baseline failures or weaken checks to get green.

## Environment and safety

- `.env.example` lists `VITE_CONVEX_URL` (frontend backend URL),
  `CONVEX_DEPLOYMENT` (CLI deployment selection), and `CONVEX_SITE_URL` (auth site
  URL). Use development values in ignored `.env.local`; do not overwrite an
  existing configured environment blindly.
- Convex backend environment is separate from Vite's: configure `JWKS`,
  `JWT_PRIVATE_KEY`, `SITE_URL`, and the backend's `CONVEX_SITE_URL` for auth.
  `VLY_CONVEX_AUTH_ISSUER` controls the additional federated issuer.
- Stripe backend names in `src/convex/stripeConfig.ts`: `STRIPE_SECRET_KEY`,
  `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`,
  `STRIPE_CONNECT_WEBHOOK_SECRET`, and `SITE_URL` (the trusted frontend origin).
  Use test-mode keys only. Leave `STRIPE_ALLOW_LIVE_MODE` unset; setting it to
  `true` explicitly permits live keys. Never enable it for agent validation.
- Real sign-in, email, payments, and external integrations need their own
  development configuration; passing fixture tests does not verify those flows.

## Repository conventions

- App code is under `src/`: pages in `src/pages`, shared components in
  `src/components`, Shadcn primitives in `src/components/ui`, backend/schema in
  `src/convex`, tests in `src/tests`. Routes are registered in `src/main.tsx`.
- Import routing from `react-router`, **not** `react-router-dom`. Prefer `@/`
  imports, existing Shadcn components, and the README's responsive/theme rules.
- Use `useAuth` from `@/hooks/use-auth`; send sign-in/up to `/auth` and protect
  routes with `RequireAuth`. Use backend authorization checks too.
- **Do not modify** `src/convex/auth/emailOtp.ts`, `src/convex/auth.config.ts`, or
  `src/convex/auth.ts` (README guardrails). Reuse `getCurrentUser` in
  `src/convex/users.ts` for backend user lookup.
- Follow README Convex rules: `Id<"table">` / `Doc<"table">`, null handling,
  generated API imports, and separate Node action files from queries/mutations.
