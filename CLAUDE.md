# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

- `npm run dev` — start the dev server at http://localhost:3000
- `npm run build` — production build
- `npm run start` — serve the production build
- `npm run lint` — ESLint (flat config in `eslint.config.mjs`, extends `next/core-web-vitals` + `next/typescript`)

There is no test runner configured.

## Architecture

Next.js 16.2.10 app using the **Pages Router** (`src/pages/`), not the App Router — no server components; routes are files under `src/pages/`, API routes under `src/pages/api/` (mapped to `/api/*`).

- Per AGENTS.md, this Next.js version has breaking changes relative to prior versions — consult `node_modules/next/dist/docs/` before writing framework-touching code. Pages Router docs are under `02-pages/`; ignore the `01-app/` (App Router) tree.
- Path alias: `@/*` → `src/*` (see `tsconfig.json`). TypeScript is `strict`.
- Styling: Tailwind CSS v4 via PostCSS. There is no `tailwind.config` file — theme tokens are defined in CSS with `@theme inline` in `src/styles/globals.css` (imported once in `_app.tsx`).
- Fonts: Geist / Geist Mono via `next/font/google`, exposed as CSS variables and wired to Tailwind's `--font-sans` / `--font-mono` tokens.
