# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Cell Architecture Studio is a single-page React + Three.js app: an interactive
biology gallery that renders seven cell specimens in 3D, each with selectable
organelles, a detail panel, an AI-tutor mockup, and a comparison view. It is a
local prototype with no backend — all content is static data and 3D assets.

## Commands

```bash
npm install            # install dependencies
npm run dev            # Vite dev server at http://127.0.0.1:5173/
npm run build          # type-check (tsc -b) then production build to dist/
npm run preview        # serve the production build
npm run verify         # Playwright visual verification (see below)
```

There is **no linter and no unit-test runner**. Type checking is the only
static gate, and it runs as part of `npm run build` (`tsc -b`). Run
`npx tsc -b` alone for a fast type-only check.

### Visual verification (`npm run verify`)

`scripts/verify.mjs` is the de-facto test suite. It drives the app with
Playwright, capturing desktop/compact/mobile screenshots plus an interaction
flow (switch cells, select an organelle, stage a tutor prompt, open the
comparison modal), then asserts on canvas pixel metrics to catch blank renders
or layout regressions. Screenshots land in `verification/` (gitignored).

Important: it does **not** start the dev server and assumes a system Chrome.
Run the dev server first, and override the Chrome path on non-macOS systems:

```bash
npm run dev &                                   # must be running first
CHROME_PATH=/usr/bin/google-chrome npm run verify
APP_URL=http://127.0.0.1:5173/ ...              # override URL if needed
```

The script hard-codes assumptions that must stay true: exactly **7** cells, the
initial specimen is **Animal Cell**, and the default view mode is **Mesh**. If
you change these, update the assertions in `scripts/verify.mjs`.

## Architecture

Only three source files carry the logic. Everything renders from one data array.

### `src/data/cells.ts` — single source of truth

The exported `cells: CellItem[]` array defines every specimen: colors, the
default organelle, the comparison target, microscope tabs, and the full
organelle list. Adding or editing a specimen means editing this array — the UI,
sidebar, comparison view, and tutor prompts all derive from it. `getCellById`
falls back to the first cell (Plant) when an id is missing.

Two fields drive 3D rendering:
- `modelKind` selects which **procedural** Three.js model component renders.
- `modelAsset` (optional) overrides procedural geometry with a loaded **GLB**.
  When present, the GLB is used and `modelKind` is ignored for geometry.

### `src/components/CellScene.tsx` — the 3D engine

A single `<Canvas>` (React Three Fiber) with shared lighting, `OrbitControls`,
`Float`, and `ContactShadows`. `CellModel` branches once:

- **GLB path** (`cell.modelAsset` set): `AssetCellModel` loads the file with
  `useGLTF`, clones the scene, and rebuilds materials. `modelAsset.materialMode`
  picks the pipeline:
  - `"native"` → `createNativeAssetMaterial` preserves the GLB's own textures
    (used for the high-fidelity Plant and White Blood Cell models).
  - default/`"studio"` → `createAssetMaterial` + `applyAssetVertexColors`
    procedurally tints the mesh from the cell's palette.
  `materialMode: "native"` also changes the canvas lighting/background (see the
  `nativeMaterial` branches in `CellScene`), so it is a whole-scene mode, not
  just a material flag.
- **Procedural path**: one of `PlantModel`, `WhiteBloodModel`, `NeuronModel`,
  `EpithelialModel`, `BacteriaModel`, `AnimalModel`, `MuscleModel`, built from
  primitives plus the shared helpers `Nucleus`, `Mitochondrion`, `Dots`, and
  `CurveTube`.

**Critical coupling — organelle ids link data to geometry.** In the procedural
models, every mesh passes an `id` to `CellMaterial`/`CurveTube`/`Dots`. That id
must match an organelle `id` from `cells.ts` for highlighting and Focus mode to
work: `CellMaterial` brightens the mesh when `id === activeOrganelle` and dims
everything else when `viewMode === "focus"`. If you add an organelle to a
procedural cell, wire its `id` into the corresponding model component (and vice
versa), or it will be inert.

### `src/App.tsx` — UI shell and state

One default-exported `App` component holds all state (selected cell, active
organelle, view mode, cross-section, auto-rotate, favorites, viewed-tracking,
comparison modal, staged tutor prompt, toast). All other components in the file
(`Header`, `Sidebar`, `Stage`, `RightPanel`, `BottomPanels`, `ComparisonModal`,
`Toast`) are presentational and receive props/callbacks. The `mastery`
percentage is a weighted blend of explored-cell and inspected-organelle
coverage. The `resetKey` state is bumped to force-remount the `<Canvas>` (Reset
View). Note some toolbar buttons are placeholders that only fire a toast
(Screenshot, GLB Export — the latter two with Chinese-language placeholder text).

### Assets (`public/`)

- `models/` — GLB files referenced by `modelAsset.url`.
- `cell-renders-transparent/` — transparent PNG thumbnails used in the sidebar
  and as GLB preview images.
- `cell-renders/`, `nih-previews/` — reference renders and GLB previews.

Provenance for every model and image is tracked in `docs/ASSETS.md`; keep it in
sync when adding assets. Specimens without a production GLB (Epithelial, Muscle)
intentionally fall back to procedural geometry.

## Conventions

- **TypeScript strict mode** is on; all types live alongside the data in
  `cells.ts` and are imported by both `App.tsx` and `CellScene.tsx`.
- Styling is a single hand-written stylesheet, `src/styles.css` (~1.5k lines),
  driven by CSS custom properties. `App` sets `--accent`, `--accent-soft`, and
  `--cell-color` on the shell from the selected cell, so per-specimen theming
  flows through CSS variables rather than inline color logic.
- Icons come from `lucide-react`.

## Git workflow

Active development branch for this work: `claude/claude-md-docs-knarnf`. Do not
push to `main` without explicit permission.
