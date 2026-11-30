# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript, HTML5 Canvas and CSS. There are no dependencies, `package.json`, bundler or transpiler, and the project is meant to stay that way: it runs by opening `index.html`.

`README.md`, code comments and most user-facing text are in Spanish (the HUD labels `SCORE`, `LINES`, `LEVEL`, `NEXT` and `CONTROLS` are in English). Follow the same convention.

## Commands

```bash
open index.html              # run directly
python3 -m http.server 8000  # or serve it, then open http://localhost:8000
node --check game.js         # syntax check only
```

No build, linter or test suite is configured. Verify changes by playing the game in a browser.

## Architecture

All logic is in `game.js`, loaded as a classic script (not a module) at the end of `<body>`. It looks up DOM elements by id at load time and calls `init()` immediately, so ids in `index.html` and the script must stay in sync.

**State** is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, ...). `init()` resets all of them and is also the restart button handler, so any new state needs to be reset there.

**Color index is the piece identity.** A piece type (1–7) indexes both `PIECES` and `COLORS`, and the same number fills the shape matrix cells and, after `merge()`, the board cells. `0` means empty; index 0 of both arrays is `null`.

**Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. Gravity (`loop`), `softDrop` and `hardDrop` all end there. `spawn()` is also where game over is detected: the new piece already collides.

**Collision** goes through `collide(shape, x, y)` for movement, rotation (with horizontal wall kicks in `tryRotate`), the ghost piece and game over. Cells above the board (`y < 0`) are allowed.

**Rendering** is a full redraw of the board canvas every frame (`draw()`). The next-piece canvas is redrawn only from `spawn()`.

**HUD** is not reactive: call `updateHUD()` after changing `score`, `lines` or `level`.

**Overlay** (`#overlay`) is shared by pause and game over; its title and score text are set by whichever shows it, and the `hidden` class toggles visibility.

## Dimensions that must match

- `COLS × BLOCK` and `ROWS × BLOCK` must equal the `width`/`height` of `<canvas id="board">` in `index.html`.
- `drawNext()` assumes a 4×4 grid of 30px cells, matching the 120×120 `#next-canvas`. It uses its own `NB` constant, not `BLOCK`.
- The initial drop speed (`1000`) appears both in `init()` and in the level formula in `clearLines()`.
