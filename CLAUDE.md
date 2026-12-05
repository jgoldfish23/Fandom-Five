# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Fandom Five is a mobile-first React sports hub for BYU football and basketball, the Eagles, the Jazz, the Dodgers and the Utah Mammoth: scores, news, player profiles, mascot-analyst chatbots, a CFB hub and a BYU season simulator. Live data comes from Claude API calls that use the web search tool, routed through a server-side proxy.

## Commands

- `npm install`
- `npm run dev`: Vite on http://localhost:5173. This serves the frontend only, so live panels show "couldn't load".
- Full stack locally: `vercel dev`, or `API_ORIGIN=https://<deployment>.vercel.app npm run dev`. The Vite proxy forwards `/api` to `API_ORIGIN`, which defaults to `localhost:3000`.
- `npm run build`, `npm run preview`
- There is no lint, no test suite and no tsconfig. `tsc` reports 3 to 4 known errors, all for host globals (`window.storage`, `window.__API_URL__`, `window.webkitAudioContext`). Treat any new error beyond those as real.

## Architecture

- **One-file app:** `index.html` → `src/main.jsx` → the default export of `fandom-five.tsx`. That root-level file (about 2,900 lines) is the whole app: every component, the TEAMS, GAMES and SCHEDULES data, and the logos as base64 in `LOGOS`. It is plain JS in a `.tsx` file, so don't add TypeScript syntax. `src/` holds only the entry and CSS.
- **Host shims:** `src/main.jsx` installs `window.storage` (an async get/set backed by localStorage) and `window.__API_URL__ = "/api/anthropic"`, but only when they're missing. That's so the same file still runs in its original host.
- **API URL:** resolve it per call through `apiUrl()`. Never hoist it into a module-level constant; ES import hoisting caused a real bug when it was one.
- **API proxy:** `api/anthropic.js` is a Vercel serverless function. It's a POST-only proxy to the Anthropic Messages API that adds `x-api-key` from `ANTHROPIC_API_KEY` (the only required env var). It caps bodies at 256 KB and only allows models listed in `ALLOWED_MODELS`.
  - Every call in the app uses `claude-sonnet-5`. A new model must also be added to `ALLOWED_MODELS`, or the proxy returns 400.
  - A temporary `GET ?diag=1` diagnostic is still in it, marked for removal.
- **Fetching and parsing:** about a dozen fetch sites post to `apiUrl()` and cache per session in module-level objects (`SCORES_CACHE`, `NEWS_CACHE`, `PLAYER_CACHE`, `SCHED_CACHE`). Model output is parsed as JSON and malformed rows are skipped. Use structured fields (`result`, `teamScore`, `oppScore`) rather than regex-scraping free text.
- **Persistence:** goes through `useStorage(key, initial)`, which returns `[val, set, ready]`. Writes made before `ready` are dropped. Keys are prefixed `sportshq_*`, `byu26_*` or `cfb_*`.
- **Tailwind:** its content globs must list `./fandom-five.tsx` explicitly, since the file sits at the repo root.
- **Folders not in the build:**
  - `Team Logos/` is source art only and isn't loaded at runtime.
  - `archive/sports-hq-2026-07.tsx` is a frozen, divergent July 2026 version and isn't built ("do not edit"). `PORT-CANDIDATES.md` tiers what's worth porting from it. When porting, change `claude-sonnet-4-6` to `claude-sonnet-5`, skip the items it lists as skip, and dedupe TROPHIES against TEAM_HONORS.

## Deploy

The app deploys to Vercel, which detects Vite and `api/` on its own (there's no `vercel.json`). The README describes manual `vercel` / `vercel --prod`. Env vars are bound at deploy time, so changing `ANTHROPIC_API_KEY` needs a redeploy. Keep the key out of frontend code and the repo; `.env*` and `.vercel/` are gitignored.

## Known staleness

- The Mammoth, Eagles and Jazz schedules are hardcoded 2026-27 dates.
- The bundle is about 700 KB, mostly embedded logos. That's intentional.
