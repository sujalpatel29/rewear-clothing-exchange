# GitHub Copilot / AI Agent Instructions for Rewear (rewear-clothing-exchange)

## Quick summary
- Tech: Vite + React + TypeScript, Tailwind (shadcn UI primitives in `src/components/ui`), React Router, @tanstack/react-query, Supabase for auth/storage/db.
- Run: `npm install` then `npm run dev` (Vite). Build with `npm run build` and preview with `npm run preview`.

## High-level architecture & data flow
- Single-page app. Routes live in `src/App.tsx` (public vs protected). Protected pages use `src/components/ProtectedRoute.tsx` and `src/hooks/useAuth.ts`.
- Backend integration is via Supabase helper functions in `src/lib/supabase.ts`. Pages and components call these helpers directly (e.g., `addItem`, `uploadImage`, `getItemById`, `createSwapRequest`).
- React Query (`QueryClientProvider` in `App.tsx`) is used for caching/fetching in pages—follow React Query patterns when adding data-loading logic.

## Important project-specific facts / gotchas (must-read)
- Environment vars are expected: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_SUPABASE_STORAGE_BUCKET`, etc. There is a checked-in `.env` with values — **treat these as current values but consider secrets management for production or CI** (`.env` is present at repo root).
- Storage bucket mismatch: `uploadImage` defaults to bucket `rewear-images` (see `src/lib/supabase.ts`), but `.env` sets `VITE_SUPABASE_STORAGE_BUCKET=rewear-oodo`. Prefer using the env var or harmonize buckets when modifying storage-related code.
- Supabase helpers throw on errors (they don’t swallow them). Callers should use try/catch and surface user-friendly messages.
- `getItemById` augments the item with `uploader` (it queries `users` after fetching the item). Be careful when changing it because pages expect that combined shape.

## Conventions and patterns to follow
- Path alias: `@/*` maps to `src/*` (see `tsconfig.json`). Use `@/` in imports consistently.
- UI primitives live in `src/components/ui` (shadcn-style). Reuse these components rather than re-creating similar UI.
- Pages are in `src/pages/*` and default-export React components. Follow existing component style (functional components, hooks, TypeScript interfaces where present).
- Auth state: `src/hooks/useAuth.ts` stores the user and sets `isAuthenticated`. Modifying auth flows should respect localStorage usage and supabase session lifecycle.

## Files to inspect for common tasks
- Auth and session: `src/hooks/useAuth.ts`, `src/lib/supabase.ts`
- Routing and protected routes: `src/App.tsx`, `src/components/ProtectedRoute.tsx`
- Add / item operations: `src/pages/AddItem.tsx`, `src/pages/ItemDetail.tsx`
- UI primitives: `src/components/ui/*` (use these to keep consistent styling and accessibility patterns)
- Build & scripts: `package.json` (`dev`, `build`, `preview`, `lint`)

## Developer workflows (what to run locally)
- Install: `npm install` (note: project includes `bun.lockb`, so `bun` may also be used).
- Dev server: `npm run dev` (Vite)
- Build: `npm run build`; Preview production build: `npm run preview`
- Lint: `npm run lint` (ESLint configured; follow existing rules)
- Debugging: console logs are present in `src/lib/supabase.ts` (environment logs). Use React DevTools + network inspector for API flows.

## What to do when adding features or fixing bugs
- Prefer adding small, focused React Query hooks for server state logic and keep UI in `pages`/`components`.
- When changing Supabase schema interaction, update corresponding helper in `src/lib/supabase.ts` and audit all callers (`pages`, hooks) for shape changes (e.g., `getItemById` returns `uploader`).
- If adding storage functionality, use `VITE_SUPABASE_STORAGE_BUCKET` (and resolve the `rewear-images` vs `rewear-oodo` inconsistency).
- Follow existing import style (`@/...`) and reuse `src/components/ui` primitives.

## Tests & CI
- No tests or GitHub Actions present in repo. If adding CI workflows, include steps to: install deps, run `npm run lint`, build (`npm run build`), and validate environment variables via secrets for Supabase.

## Examples (copyable snippets)
- Call `addItem` + `uploadImage`:

  const url = await uploadImage(file, process.env.VITE_SUPABASE_STORAGE_BUCKET || 'rewear-images');
  await addItem({ user_id, title, description, images: [url], ... });

- Use `useAuth()` in top-level components to gate protected routes (see `App.tsx`).

---
If any section is unclear or you'd like more coverage (e.g., component style rules, potential refactors, or a proposed CI workflow), tell me which part to expand and I’ll update this file. ✅