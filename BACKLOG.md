# Tetris Backlog

Live: https://tetris.petrochenko.info

---

## 🔴 Critical (blocks good gameplay)

### [CTR-1] Fix mobile controls ergonomics

**Status:** TODO → IN PROGRESS
Thumbs rest at the bottom of the screen. Currently ← → are in the top row,
requiring upward reach during the whole game. Soft drop (rarely used) occupies
the comfortable bottom position. Must be inverted: ← → and Rotate at bottom,
soft drop above.

**Acceptance criteria:**

- ← → buttons in bottom row
- Rotate button in bottom row (right side, large)
- Soft drop in top row (above ← →)
- Hard drop top row right (small, visually distinct)

---

### [HOLD-1] Hold piece

**Status:** TODO
Pressing Hold swaps the current piece into a reserve slot. The held piece can be
retrieved later (once per piece drop — can't hold twice in a row). Standard since
Tetris Worlds 2001. Every modern Tetris has it.

**Acceptance criteria:**

- Hold button on mobile (left side or tap hold zone)
- H key on desktop
- Can only hold once per piece (resets on lock)
- Ghost piece updates instantly when hold is used
- Held piece shown in side panel

---

### [PREV-1] Next piece queue (3 previews)

**Status:** TODO
Currently shows only 1 next piece. Tetris Guideline requires minimum 3.
Seeing upcoming pieces is essential for planning on levels 5+.

**Acceptance criteria:**

- Show 3 next pieces in side panel (stacked vertically)
- Each rendered smaller to fit
- Updates correctly with 7-bag randomizer

---

## 🟡 Important (significantly affects experience)

### [PWA-1] Progressive Web App

**Status:** TODO
Add web app manifest + service worker so the game can be installed on iOS/Android
home screen like a native app. No browser chrome, works offline.

**Acceptance criteria:**

- manifest.json with name, icons, theme color
- Service worker caches index.html for offline play
- iOS: apple-touch-icon set
- "Add to Home Screen" works on both iOS and Android

---

### [LEVEL-1] Starting level selection

**Status:** TODO
Always starting at level 1 is frustrating for experienced players. Add a level
selector on the start screen (0–9 or 0–19).

**Acceptance criteria:**

- Level selector on start overlay (tap +/- or swipe)
- Game starts at selected level speed and score multiplier
- Default: level 1

---

### [LANDSCAPE-1] Landscape layout

**Status:** TODO
Game breaks on phones held horizontally. Need alternate layout: board left,
controls right (or board center, controls on both sides).

---

### [UX-1] Game Over screen improvements

**Status:** TODO
After game over only "PLAY AGAIN" is shown. No way to change level or just
sit on the score screen.

**Acceptance criteria:**

- Show final score prominently
- "Play Again" button (same level)
- "Change Level" button
- Score stays visible for at least 2 seconds before any button appears (prevent accidental restart)

---

## 🟢 Polish (nice to have)

### [VFX-1] Floating score popup

**Status:** TODO
When lines are cleared, show "+100", "+300", "+1200" etc. floating up from the
cleared rows and fading out. Pure visual feedback, high satisfaction impact.

### [VFX-2] T-Spin detection and display

**Status:** TODO
Detect T-Spin (T-piece rotated into overhang) and show "T-SPIN" text + bonus points.
Standard scoring: T-Spin Single = 800×level, Double = 1200×level, Triple = 1600×level.

### [UI-1] Color themes

**Status:** TODO
Add 2-3 themes: current Dark Neon (default), Classic (NES palette), OLED Black.
Simple CSS variable swap.

### [STATS-1] Piece statistics

**Status:** TODO
Show count of each tetromino used during the game on the game over screen.
Classic NES Tetris feature.
