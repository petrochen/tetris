# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser Tetris game. No build step, no dependencies. The entire game is `index.html`.

Live: https://tetris.petrochenko.info (Cloudflare Pages, project name `tetris`)

## Deploy

```bash
CLOUDFLARE_API_KEY=<key> CLOUDFLARE_EMAIL=<email> npx wrangler pages deploy . --project-name tetris --branch main --commit-dirty=true
```

## Architecture

Everything lives in `index.html` (~1600 lines). Sections in order:

1. **CSS** — layout, mobile controls grid, overlay, side panel
2. **HTML body** — `#game-wrapper` (top-bar + game-area + controls) + `#overlay`
3. **JS Constants** — `COLS`, `ROWS`, `COLORS`, `SHAPES` (SRS), wall kick tables, NES scoring/speeds
4. **Canvas setup** — board (20×10), next-queue canvas (3 pieces), hold canvas
5. **Game state** — `board[][]`, `current`, `nextQueue[]`, `holdType`, `holdUsed`, `bag[]`, lock delay state
6. **Audio** — Web Audio API NES synthesizer: `MELODY`, `HARMONY`, `BASS`, `NOISE_PATTERN` arrays at BPM=160; `scheduleChannel()` / `scheduleNoise()` / `startMusic()` / `stopMusic()`
7. **Game logic** — `spawn()`, `spawnType()`, `doHold()`, `collides()`, lock timer, `doLock()`, `startLineClear()` / `flashLines()` (NES sweep animation), move/rotate/hardDrop
8. **Drawing** — `draw()` renders board, ghost, current piece, 3-piece next queue, hold piece
9. **Game loop** — `requestAnimationFrame` + NES fall speeds via `getSpeed(level)`
10. **Overlay** — start screen with level selector (+/− buttons, levels 1–15), game over with 2s button delay
11. **Input** — keyboard (arrow keys, WASD, Space, H, P), touch buttons with DAS repeat, swipe on canvas

## Key mechanics (NES-accurate)

- **7-bag randomizer** — Fisher-Yates shuffle of [1–7], refilled when empty
- **SRS rotation** with wall kicks (`KICK_JLSTZ`, `KICK_I`)
- **Lock delay** — 500ms, max 15 resets on move/rotate (`LOCK_DELAY`, `LOCK_RESETS_MAX`)
- **ARE** — 200ms spawn delay after lock (`ARE_DELAY`)
- **Fall speed** — exact NES frames/row table (48f at lvl0 → 1f at lvl29), converted to ms at 60fps
- **Scoring** — `LINE_POINTS = [0, 40, 100, 300, 1200] × level` (NES formula)
- **Line clear animation** — center→outward white sweep, 5 steps × 55ms

## PWA files

`manifest.json` + `sw.js` + `icon-192.png` + `icon-512.png` — service worker caches `/` and `/index.html` for offline play.
