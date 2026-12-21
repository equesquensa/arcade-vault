# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Arcade Vault: an online platform for playing games and competing for the highest score. Currently a fresh Create Next App scaffold (only `app/layout.tsx`, `app/page.tsx`, `app/globals.css`). The README (in Spanish) says the project follows Spec Driven Design (`/spec` and `/spec-impl`) using skills from `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`).

## Commands

- `npm run dev` — dev server (Turbopack)
- `npm run build` / `npm start` — production build / serve
- `npm run lint` — ESLint (flat config, `eslint.config.mjs`)
- No test runner is configured yet.

## Next.js version warning

Next 16.5.3 / React 19.3 — APIs differ from older training data. Per `AGENTS.md`, read the relevant guide in `node_modules/next/dist/docs/` (`app/`, `architecture/`, `pages/`, `index.md`) before writing Next.js code, and heed deprecation notices. `AGENTS.md` is managed by `next dev` (it re-adds the block if removed); commit it rather than deleting it.

## Configuration notes

- `next.config.ts` enables `cacheComponents` and `partialPrefetching`, plus `experimental.agentFeedback`. With Cache Components, dynamic/uncached data access must be handled per the docs (e.g. Suspense boundaries / `use cache`) — check the docs before fetching data in routes.
- Tailwind CSS v4 is wired through a Turbopack rule (`@tailwindcss/turbopack` loader for `*.css`), not PostCSS. Theme tokens live in `app/globals.css` (`@import "tailwindcss"` + `@theme inline`).
- Path alias `@/*` maps to the repo root (no `src/` dir). App Router only (`app/`).
- Layouts use the globally available `LayoutProps<"/">` type helper (see `app/layout.tsx`) rather than hand-written prop types.
