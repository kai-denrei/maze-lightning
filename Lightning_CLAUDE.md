# Lightning Maze — BFS Visualizer

Single-file browser app. No build step. Pure HTML + Canvas + JS.

## Goal

Animate dielectric breakdown / lightning as BFS shortest-path on a random grid maze.  
Faithful to the Dr. Matthew Henderson / Numberphile "Lightning Algorithm" concept.

---

## Output

`lightning.html` — self-contained, no external deps.

---

## Grid & Maze

- Canvas: 800 × 600 px.  
- Cell size: 8 px → ~100 cols × 75 rows.  
- Wall generation: each cell independently open with probability 0.72 (i.e. ~28% walls).  
- Force-clear: top row center column and bottom row center column.  
- Store maze as `Uint8Array` row-major. `1` = wall, `0` = open.

---

## BFS

- Source: `(row=0, col=COLS/2)`.  
- Standard 4-connected BFS (up/down/left/right); skip walls.  
- Record **per-cell**: `dist[]`, `parent[]` (flat index, −1 if unset).  
- Collect frontier **layer by layer** into `layers[][]` — each entry is an array of flat cell indices reached at that BFS depth.  
- Terminate when any cell in `row === ROWS−1` is dequeued. Record `exitCell`.  
- Reconstruct shortest path by walking `parent[]` from `exitCell` to source → `path[]`.

---

## Animation — Two Phases

### Phase 1 · Frontier Expansion

Replay `layers[]` one layer per frame (or N layers per frame if grid is large).

Per cell in the current layer:
- Fill with `hsla(210, 100%, L%, A)` where:
  - `L` = 30 + 40 × (dist / maxDist) — brighter as it goes deeper.
  - `A` = 0.55.
- Do **not** clear the canvas between frames in this phase — let explored cells accumulate.
- Draw walls once at start in `rgb(15, 15, 25)` on a `rgb(5, 5, 10)` background.

When all layers rendered → transition to Phase 2.

### Phase 2 · Lightning Strike

Advance `strikePos` by 2 cells per frame along `path[]`.

For each segment `path[i−1] → path[i]` up to `strikePos`:
- Draw 5 layered strokes centered on cell midpoints:
  - width 9, `rgba(255,200,80,0.08)` — outer glow
  - width 7, `rgba(255,220,120,0.15)`
  - width 5, `rgba(255,240,160,0.4)`
  - width 3, `rgba(255,255,200,0.85)`
  - width 1, `rgba(255,255,255,1.0)` — core

When `strikePos >= path.length`:
- Flash: overlay the full canvas with `rgba(255,255,220,0.35)` for 3 frames, then fade out over 12 frames.
- After flash, idle. Add a **[Restart]** button (bottom-right, minimal style) that regenerates maze and replays.

---

## Visual Details

- Background: `#050508`.
- Walls: `#0f0f18`, rendered once before animation starts.
- No grid lines.
- Canvas `imageSmoothingEnabled = false`.
- `requestAnimationFrame` loop, no fixed `setInterval`.

---

## Controls

Small fixed overlay (top-right, `position:absolute`):

| Control | Effect |
|---|---|
| **Wall density** slider (0.1–0.5, default 0.28) | Regenerates on release |
| **Speed** slider (1–8 layers/frame, default 2) | Live |
| **[New Storm]** button | Full reset + new maze |

Minimal dark UI: `rgba(0,0,0,0.6)` background, monospace labels, no borders.

---

## Error Handling

If BFS finds no path (maze fully blocks top→bottom):
- Display centered text `"No path — regenerating…"` in amber on canvas.
- Auto-regenerate after 800 ms.

---

## Code Structure

Keep it flat and readable — no classes required:

```
generateMaze()
runBFS()         → { layers, path, exitCell }
startAnimation()
animationLoop(ts)
  → phaseExpand() | phaseStrike() | phaseFlash()
drawWalls()
resetAll()
```

Single `<script>` block. No frameworks, no modules.

---

## Aesthetic North Star

Dark, electric, quiet. The frontier should feel like slow charge accumulating.  
The strike should feel sudden and physical. Restraint in UI; intensity in the bolt.
