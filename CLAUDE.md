# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JS Tetris on HTML5 Canvas. No dependencies, `package.json`, build, lint or tests. Verify changes by playing in a browser:

```bash
start index.html              # Windows, open directly
python -m http.server 8000    # or serve at http://localhost:8000 (also: npx serve .)
```

## Conventions

- Keep it dependency-free, with no build step.
- UI text and `README.md` are in Spanish (HUD labels such as SCORE, LINES, LEVEL and NEXT are in English). The README documents controls, scoring, speed formula and tunable constants, so update it when changing any of these.

## Architecture

All logic is in `game.js`, loaded as a classic script that calls `init()` on load. State lives in module-level `let` globals, and `init()` resets all of it (also the restart button handler).

- **One index for type, color and cell value:** piece type (1–7) indexes both `PIECES` and `COLORS`, and the same number fills the shape matrix cells and locked `board` cells (`0` = empty). Adding a piece means updating both arrays, using the new index inside its shape, and changing the hardcoded `7` in `randomPiece()`.
- **Piece lifecycle:** `hardDrop`, `softDrop` and the gravity step in `loop` all end in `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` calls `endGame()` if the new piece already collides.
- **Collision:** every movement, rotation (with wall kicks in `tryRotate`) and the ghost piece (`ghostY`) is validated through `collide(shape, x, y)`. Cells above the board (`y < 0`) are allowed.
- **Loop control:** `requestAnimationFrame` with a time accumulator (`dropAccum` / `dropInterval`). `togglePause`, `endGame` and `init` start or stop it through `animId`. `endGame()` can be reached from inside `loop` (via `lockPiece`), so account for `loop` scheduling the next frame after it returns.
- **HUD:** DOM text only changes via `updateHUD()`, so call it after mutating `score`, `lines` or `level`. The keydown handler calls it after every handled action.
- **Overlay:** pause and game over share `#overlay`, including the restart button. Visibility is toggled with the `hidden` class.
- **Sizes:** the canvas dimensions in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`. The preview assumes a 4×4 grid of 30px cells (`NB` in `drawNext`, 120×120 canvas).
- **Speed:** the initial `dropInterval` is set in `init()`. `clearLines()` recomputes it per level and has its own hardcoded `1000` base.
