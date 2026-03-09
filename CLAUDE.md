# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

- `yarn dev` — Start Vite dev server
- `yarn build` — TypeScript type-check (`tsc -b`) + Vite production build
- `yarn lint` — Run ESLint
- `yarn preview` — Preview production build locally

No test framework is configured.

## Architecture

**Bouldering Drill Tracker** — An offline-first PWA for tracking bouldering training sessions, built with React 19 + TypeScript + Vite.

### Key Design Decisions

- **Single-component app**: All UI and logic lives in `src/App.tsx` (~500 lines). There is no routing or component decomposition — the app state machine (`idle | active | resting | complete`) drives what's rendered.
- **No external state management**: Pure React hooks (useState, useRef, useEffect). Session data and config persist to localStorage.
- **PWA with offline support**: Configured via `vite-plugin-pwa` in `vite.config.ts`. Service worker auto-updates. Workbox handles font caching (CacheFirst strategy).
- **Styling**: Tailwind CSS utilities + custom classes in `src/index.css` (`.climbing-hold-btn`, `.wall-texture`, `.chalk-dust`). Dark theme with zinc/emerald/orange palette.

### Core Data Types (in App.tsx)

- `Config` — rest duration, target touches
- `Touch` — value (0 = fall) + timestamp
- `Session` — full session record with touches, falls, timing
- `AppState` — state machine: `idle → active → resting → complete`

### Deployment

- GitHub Pages at `/bouldering-drill-tracker/` (base path set in `vite.config.ts`)
- CI/CD via `.github/workflows/main.yml` — builds and deploys on push to main

### Assets

- `src/assets/button_sheet*.png` — 8 climbing hold button images randomly assigned
- `src/assets/notification_sound.mp3` — rest timer completion sound
- `src/assets/background_tile.png` — wall texture background
