# forthesharedexperience

Event calendar site for forthesharedexperience.ca (list and calendar views of running events, event submission, newsletter signup).

## Source of truth

This repo was originally built in **Figma Make** and exported once to GitHub. **GitHub is now the only source of truth.**

- **Figma Make must never push to this repo again.** Do not re-enable Make's GitHub sync and do not re-export from Make; it would overwrite work done here.
- All changes go through a branch and a pull request to `main`. Never push to `main` directly.

## Stack

- **Vite 6** + **React 18** (TypeScript, no type-check step in the build; `vite build` only transpiles)
- **Tailwind CSS v4** via `@tailwindcss/vite` (entry: `src/styles/index.css`, theme in `src/styles/theme.css` / `default_theme.css`)
- **shadcn/ui** components built on **Radix UI** in `src/app/components/ui/` (generated library; most are currently unused)
- **MUI** (`@mui/material`, Emotion) is installed but not currently imported anywhere
- **Supabase**: project `ylodxvwxzwcrngjtbwzi`
  - The browser calls Supabase directly using the public anon key in `src/app/utils/supabase/info.tsx` (REST tables `running_event_public`, `event_submission`).
  - **Edge function** source is in `supabase/functions/server/` (Hono on Deno). It is served at `https://ylodxvwxzwcrngjtbwzi.supabase.co/functions/v1/make-server-8ddba6eb/...`, so every route is prefixed with `/make-server-8ddba6eb`. Routes: `events` (CRUD) and `newsletter`.
- **Google Analytics** `G-0V67MNBCT3` in `src/app/components/GoogleAnalytics.tsx`, loaded only in production builds (`import.meta.env.PROD`).

## Running locally

Requires Node 20+ and npm.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # outputs to dist/
```

Local dev talks to the real Supabase project, so data you create locally is real.

## Layout

- `src/main.tsx` → `src/app/App.tsx` (single page; views switch by state, there is no URL router)
- `src/app/components/` app components; `src/app/components/ui/` shadcn components
- `src/app/imports/` the few SVG path files still used from the Make export
- `src/assets/` images imported by the app (see below)
- `supabase/functions/server/` edge function source
- `@` alias → `src/app`

## Images

Static design images live in `src/assets/` and are imported with relative paths. Their file names are the hashes Figma Make used, so real exports from Make can be dropped in under the same names. Some may still be grey placeholders: replace them, don't rename them.

Event photos are not in the repo: each event row in Supabase has its own `image_path`.

## Deploying the edge function

Do not deploy without checking first that this source matches what is live (`supabase functions download make-server-8ddba6eb`). The live function is named `make-server-8ddba6eb`, but this folder is `server`. The Supabase CLI deploys a folder under its own name, so `supabase functions deploy server` would create a separate function called `server` and leave the live one unchanged.

## Hosting

As of December 2026 the live site (www.forthesharedexperience.ca) is still served by Figma Sites; DNS is at Porkbun. Moving hosting (planned: Vercel) and changing DNS needs the owner's explicit go-ahead.
