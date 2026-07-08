# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Next.js version warning (read this first)

This project uses **Next.js 16.2.10** with **React 19** and **Tailwind CSS v4**. These are newer than your training data and contain breaking changes to APIs, conventions, and file structure. Before writing framework code, read the relevant guide under `node_modules/next/dist/docs/` (`01-app` for App Router, `03-architecture`) and heed any deprecation notices.

## Commands

```bash
npm run dev     # start dev server (default http://localhost:3000)
npm run build   # production build
npm run start   # serve the production build
npm run lint    # eslint (flat config, eslint-config-next core-web-vitals + typescript)
```

There is no test runner configured yet.

## Project state

The `app/` directory is still the **default create-next-app template** (`app/page.tsx` is the starter landing page, `app/layout.tsx` has placeholder metadata). The real product has not been built yet — treat the current `app/` code as a scaffold to replace, not a pattern to preserve.

## What Arcade Vault is

A retro-arcade gaming platform (Spanish-language UI) where users play browser games and compete for high scores. Core domain concepts, all defined in the design mockups:

- **Biblioteca** — game library / catalog (home screen)
- **Detalle** — per-game detail page
- **Player / Reproductor** — the in-browser game player
- **Salón de la Fama** — global high-score leaderboard ("Hall of Fame")
- **Auth** — login (mock)
- Games carry `{ id, title, cat, cover, color, best, plays }`; categories are `TODOS / ARCADE / PUZZLE / SHOOTER / VERSUS`.

## `resources/` — design reference only, do NOT import

`resources/resources/templates/` holds the **UI/UX prototype**: an `Arcade Vault.html` single-page app plus `*.jsx` files loaded as in-browser Babel scripts. This prototype is intentionally different from the production stack — it uses vanilla React via CDN globals (`window.GAMES`, `window.CATS`, `window.seededScores`), hash-based routing, `localStorage` for auth/scores, and a plain `styles.css` neon design system with CSS custom properties (`var(--line)`, `var(--ink-faint)`, `var(--mono)`, `neon-cyan`/`neon-magenta` classes).

Use these files as the **visual and behavioral spec** when building real Next.js App Router pages and components. Do not import from `resources/` and do not carry over the CDN/global-variable patterns — port the layout, copy, data shape, and styling intent into idiomatic Next.js + TypeScript + Tailwind. The `resources/__MACOSX/` directory and `resources.zip` are extraction artifacts and can be ignored.

## Conventions

- TypeScript is `strict`; import alias `@/*` maps to the repo root (e.g. `@/app/...`).
- Styling is Tailwind v4 via `@import "tailwindcss"` in `app/globals.css`, with `@theme inline` design tokens (`--color-background`, `--font-sans`/`--font-geist-sans`, etc.) and `prefers-color-scheme` dark mode. Prefer these tokens over hard-coded values.
- Development is spec-driven — see README: use the `/spec` and `/spec-impl` workflow (skills from `Klerith/fernando-skills`) to specify a feature before implementing it.
