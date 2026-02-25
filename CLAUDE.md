# CLAUDE.md — PatternMaker (JasPIX Generator)

## Project Overview

**JasPIX Generator 1.0** is a self-contained, single-file HTML5 canvas-based generative art tool. It generates configurable visual patterns using cluster-growth algorithms, pattern overlays, and optional face-detection-driven layout adjustments.

- **Single file**: `JasPIX Generator 1.0.html` (~3,460 lines, ~118 KB)
- **No build step**: open directly in a browser
- **No package manager or framework**: pure vanilla JS + HTML5 Canvas
- **One external dependency**: `face-api.js@0.22.2` loaded from CDN (on demand)

---

## Repository Structure

```
/
├── JasPIX Generator 1.0.html   # Entire application (HTML + CSS + JS)
└── CLAUDE.md                   # This file
```

Everything — markup, styles, and logic — lives in the single HTML file.

---

## Architecture

The file is organized into clearly commented sections (`==== SECTION ====`):

| Section | Purpose |
|---|---|
| Color palette & presets | 15 named hex colors + 60+ cluster-color preset combos |
| Global state variables | Canvas state, UI mode flags, parameter values, image/face state |
| Cluster generation | `generateClusters()`, `growCluster()`, `mergeToRectangles()` |
| Pattern overlays | `drawCrossPattern()`, `drawGridPattern()`, `drawDotPattern()`, etc. |
| Face detection | `loadFaceDetectionModel()`, `detectFace()`, `adjustBlocksForHead()` |
| Rendering | `redraw()` — master canvas refresh, draws all layers in order |
| SVG export | `generateFullSVG()` |
| UI / event handlers | Sidebar controls, sliders, tabs, keyboard shortcuts |

### Rendering Layer Order (bottom → top)
1. Grid lines (light gray)
2. Cluster blocks (colored rectangles)
3. Pattern overlays
4. Polygons and nodes
5. Interactive drag block (blue outline)

---

## Key Data Structures

```js
// A placed block
{ x, y, w, h, color }           // existingBlocks[]

// A user-drawn polygon
{ points: [{x,y}, ...], color } // userPolygons[]

// A generated cluster seed
{ x, y, color }                 // clusters[]

// Detected face position
{ x, y, width, height }         // headPosition
```

---

## Core Functions

| Function | Description |
|---|---|
| `generateClusters()` | Main entry point; seeds clusters and grows them |
| `growCluster(gx, gy, color)` | Queue-based organic growth algorithm |
| `mergeToRectangles(points)` | Converts grown cells to rectangular blocks |
| `redraw()` | Clears canvas and redraws every layer |
| `adjustBlocksForHead()` | Applies oval repulsion around detected face |
| `generateFullSVG()` | Serializes current state to SVG string |
| `calculateCanvasScale()` | Fits canvas to viewport via CSS transform |

---

## Color System

Fifteen named palette colors are defined as constants at the top of the `<script>` block:

```js
const red = '#...', darkBlueBlue = '#...', risoGreen = '#...', ...
```

Preset combinations (objects with arrays of color refs) cover 3-, 4-, and 5-cluster layouts. Presets are selected from the right sidebar "Color Presets" tab.

---

## User-Configurable Parameters

| Parameter | Range | Default |
|---|---|---|
| Canvas width / height | 100 – unlimited px | 1200 × 1200 |
| Primitive (block) size | 10+ px | — |
| Cluster count | 1 – 8 | — |
| Density | 0 – 100% | — |
| Bottom bias | 0 – 100% | — |
| Rectangular bias | 0 – 100% | — |
| Compactness | 0 – 100% | — |
| Pattern density | 0 – 100% | — |
| Pattern coverage | 0 – 100% | — |
| Pattern rotation variance | 0 – 3 (×90°) | — |
| Head avoidance strength | 0 – 100% | — |
| Circular bias | 0 – 100% | — |

---

## Interaction Modes

| Mode | Behaviour |
|---|---|
| Default (view) | Pan/inspect only |
| Block Placement | Click/drag to paint blocks |
| Polygon Drawing | Click to add vertices, close to finish |

Keyboard shortcuts:
- `Ctrl+[` — collapse left sidebar
- `Ctrl+]` — collapse right sidebar

---

## External Dependency

`face-api.js@0.22.2` is loaded from jsDelivr CDN **only when a reference image is uploaded**. The TinyFaceDetector model weights are also fetched from CDN at that point. There is no local copy of these assets.

---

## Development Conventions

### Naming
- **camelCase** for all variables and functions
- **UPPER_SNAKE_CASE** for true constants (e.g., `SNAP_DIST`)
- Boolean flags prefixed with `is` or use a past-tense state name (e.g., `drawingPolygon`, `patternOverlayEnabled`)
- Descriptive function names that explain intent (e.g., `adjustBlocksForHead`, `calculateCanvasScale`)

### State Management
- **All state is global** — no modules, no classes, no framework
- Mutation of globals is the standard pattern; prefer reading from the same global names used elsewhere
- The `redraw()` function is the single source of truth for visual state; call it after any state change that should be visible

### Code Style
- ES6+: arrow functions, template literals, `const`/`let`, `Map`/`Set`, destructuring
- `forEach` / `map` / `filter` for array iteration
- Ternary operators for simple conditional values
- Major sections are delimited by `// ==== SECTION NAME ====` comments — keep this convention
- Avoid adding external libraries; keep the file self-contained (CDN loads excepted for face-api)

### Adding Features
1. Identify the relevant section comment block
2. Add state variables near the top of the script with other globals of the same category
3. Hook into `redraw()` for anything that affects the canvas
4. Add UI controls in the appropriate sidebar section (left = generation params, right = presets/image)
5. Keep the file single-file — do not split into separate JS/CSS files

---

## Performance Notes

- **Pattern caches**: `patternRandomCache` and `patternRotationCache` (both `Map`s) prevent re-computing random decisions per block on every `redraw()` call. Invalidate/clear them whenever the block grid changes.
- Canvas scaling uses a CSS `transform: scale()` on a wrapper div — the underlying canvas pixel dimensions stay fixed.
- Face detection is asynchronous; blocks are adjusted after the `Promise` resolves.

---

## Testing & Deployment

There is **no automated test suite** and **no build process**.

- **To run**: open `JasPIX Generator 1.0.html` in any modern browser
- **To deploy**: serve the single HTML file from any static host
- **Browser requirements**: HTML5 Canvas, ES6+, FileReader API, `navigator.clipboard` API, CSS Flexbox/Grid

Manual testing covers:
- Cluster generation with various parameter combinations
- Each pattern overlay type
- Block placement and polygon drawing modes
- Reference image upload and face detection fallback
- SVG export and clipboard copy
- Sidebar collapse/resize behavior
- Responsive canvas scaling at different viewport sizes

---

## Key Files Quick Reference

| File | Notes |
|---|---|
| `JasPIX Generator 1.0.html` | The entire application — edit this file for all changes |
| `CLAUDE.md` | This guide |
