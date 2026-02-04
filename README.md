# Rewear — Community Clothing Exchange 👕🔁

A Vite + React + TypeScript app for exchanging clothing within a community. Built with Tailwind + shadcn UI primitives, React Router, @tanstack/react-query for server state, and Supabase for auth, storage, and database.

---

## Quick start ✅

- Install dependencies:

  ```bash
  npm install
  # or use bun if preferred (repo contains `bun.lockb`)
  # bun install
  ```

- Start development server:

  ```bash
  npm run dev
  ```

- Build / preview:

  ```bash
  npm run build
  npm run preview
  ```

- Lint:

  ```bash
  npm run lint
  ```

---

## Architecture & high-level flow 🔧

- Single-page application using React Router. Routes and public/protected route logic live in `src/App.tsx`.
- Auth is handled via Supabase and the `useAuth` hook (`src/hooks/useAuth.ts`), which sets `isAuthenticated` and stores basic user info in localStorage.
- Server interactions are centralized in `src/lib/supabase.ts` (helpers include `login`, `registerUser`, `uploadImage`, `addItem`, `getItemById`, `createSwapRequest`, etc.).
- React Query (`QueryClientProvider` in `App.tsx`) is used for caching and fetching server state across pages.

---

## Environment variables & secrets ⚠️

This project expects the following environment variables (a `.env` exists in the repo root):

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_SUPABASE_STORAGE_BUCKET` (recommended to use the env var when uploading files)
- `VITE_SUPABASE_STORAGE_API_KEY`, `VITE_SUPABASE_STORAGE_ACCESS_ID` (used by existing .env)

Important: There is a checked-in `.env` with Supabase keys in this repo — treat those as local/dev values but remove or rotate them for production/CI.

---

## Project-specific gotchas & patterns ⚠️

- Storage bucket mismatch: `uploadImage` in `src/lib/supabase.ts` defaults to the bucket `rewear-images`, but the `.env` sets `VITE_SUPABASE_STORAGE_BUCKET=rewear-oodo`. Prefer using the env var or harmonize the bucket name when adding/changing storage logic.

- Supabase helpers throw errors (they do not swallow them). Callers should use try/catch and surface user-friendly messages.

- `getItemById` enriches the returned item with an `uploader` field (it queries the `users` table after fetching an item). Changing the shape of the item requires auditing all callers.

- Path alias `@/*` is configured in `tsconfig.json`. Use `@/` imports to keep consistency (e.g. `@/lib/supabase`).

---

## Files & places to look for common tasks 📁

- Auth & session: `src/hooks/useAuth.ts`, `src/lib/supabase.ts`
- Routes & access control: `src/App.tsx`, `src/components/ProtectedRoute.tsx`
- Pages: `src/pages/*` (AddItem, ItemDetail, BrowseItems, Dashboard, etc.)
- UI primitives: `src/components/ui/*` (shadcn-style primitives — reuse them)

---

## Example snippets 💡

- Upload image and add item (prefer env bucket):

```ts
const url = await uploadImage(file, import.meta.env.VITE_SUPABASE_STORAGE_BUCKET || 'rewear-images');
await addItem({ user_id, title, description, images: [url], ... });
```

- Use `useAuth()` to gate routes (see `App.tsx` where `ProtectedRoute` wraps pages):

```tsx
<Route path="/dashboard" element={<ProtectedRoute isAuthenticated={isAuthenticated}><Dashboard /></ProtectedRoute>} />
```

---

## Development & debugging tips 🐞

- Use the browser devtools + React DevTools for component inspection and React Query's cache awareness.
- `src/lib/supabase.ts` contains debug `console.log` statements for env variables — helpful during local setup.

---

## Tests & CI 🧪

- No tests or CI are present currently. Suggested minimal CI when adding workflows:
  - Install dependencies
  - Run `npm run lint`
  - Build (`npm run build`)
  - Validate required environment variables via secrets

---

## Contribution & contacts 🤝

If you want to contribute, follow the existing code style (functional React components, TypeScript interfaces where present, `@/` imports, reuse `src/components/ui` primitives), and add focused React Query logic for new server interactions.

Team contacts (from repo):
- Jadav Yuvrajsinh — yj@mojaave.com
- OM Makwana — makwanaom1511@gmail.com
- Sujal Patel — sujalpatel.tech@gmail.com
- Pranay Chauhan — pranaychauhan1085@gmail.com

---
