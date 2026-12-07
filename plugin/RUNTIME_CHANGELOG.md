# Cadabra Runtime Changelog

This file is the authoritative record of runtime version history. It serves two
audiences: **agents developing the plugin** (to know what to record when they make
changes) and **project agents upgrading an existing project's runtime** (to know
whether a major-version migration is required and what to do).

---

## How to read this file

Each entry covers one released version. The heading gives the version, date, and
type (`patch` / `minor` / `MAJOR`). Below that:

- **Auto-upgrade safe**: whether `upgrade_runtime.mjs` will copy the files without
  agent intervention (`yes` for patch/minor, `no` for MAJOR).
- **model.js compatibility**: what, if anything, must change in a project's `model.js`
  before or after the runtime is updated.
- A short, high-level description of what changed and why — implementation
  detail is deliberately omitted for backward-compatible entries (read the code
  or the commit for that). **MAJOR** entries additionally get a **Migration**
  section: concrete, step-by-step instructions for updating a project's
  `model.js` before copying the new runtime files.

---

## 2.5.0 — 2026-12-06 — minor

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible. New optional `holes`
property on a face array; absent = no cutouts, identical to current behavior.

**Circular cutouts on cut-sheet panels.** A model can attach
`face.holes = [{ center:[x,y,z], d }]` to a face (e.g. a wiring hole in a panel);
the hole is cut in every panel export — DXF `CIRCLE` on the CUT layer, the SVG
nesting layout, the Export-tab previews — and noted in `cutlist.txt`. Export-only:
the 3D view still draws the solid face. `exportBlob(id,'dxf')` now also returns
the panel DXF zip headlessly.

Added `window.__app.manifold(partId?)` — a manifold/watertight analysis for a
part's built geometry (or all parts, if called with no argument). Welds
vertices, fan-triangulates, and reports `{ shells, boundaryEdges,
nonManifoldEdges, watertight, triangleCount, weldedVertexCount }`; a part is
`watertight` iff `shells===1` and both edge-defect counts are `0`. `verify.mjs`
gates on this for parts with `fab === 'printed'` (cut-sheet/other fab types are
reported informationally only, since they're intentionally not solids) and
skips the gate gracefully on projects whose runtime predates this hook.

`manifold()` now covers **kernel parts too**, by measurement rather than
assumption. `kernel.js` exposes the raw OCC triangulation as `out.mesh`;
`manifold()` runs the same weld-and-classify analysis on it that it runs on an
analytic part's `out.faces`. This catches a silent kernel failure mode: OCC's
`fuse` drops a body that only *touches* another instead of overlapping it, losing
geometry with no error reported. `watertight` keys off `shells===1` + zero edge
defects, not the Euler number, so a valid solid with a through-hole (genus-1)
still passes.

Added `window.__app.exportBlob(partId, fmt)` → `Promise<dataURL|null>` — the same
`blobSTL` / `blobSTEP` / `facesToSTL` paths the Export buttons use, but callable
headlessly (regenerating committed export artifacts, CI, checking the exported
file itself is watertight).

**STL export is now binary, and meshed at the preview tolerance** (`0.05 mm`) instead
of OCC's default tessellation, which was far finer than any printer resolves and
produced multi-hundred-MB files. Binary is ~5x smaller than ASCII at the same
effective precision (`float32` ≈ 7 significant figures, all the ASCII writer emitted)
and is what every slicer writes by default; a measured 4378-triangle part went from
1.06 MiB to 214 KiB with an identical mesh — same shells, edges, winding and volume.
Both engines changed: kernel parts via `blobSTL({binary:true})`, direct parts via
`facesToSTL()`, which now returns a `Blob` rather than a string. That last point also
fixes `exportBlob(id,'stl')` for direct parts, which called `.arrayBuffer()` on a
string and threw. STEP is unaffected (exact B-rep).

Added `black` and `darkgrey` render styles (the two most common filament colours);
the valid `render.styles` keys are now enumerated in `reference.md`, which previously
typed the field only as `string[]`.

**Progressive rendering.** `rebuild()` previously rendered nothing until *every*
part finished, so a project mixing a fast direct part with a slow kernel part
stayed entirely blank throughout the kernel cold boot (CDN fetch + WASM init, and
far longer on a slow link), and a failed kernel build rendered nothing at all. It now commits
after each part builds and in the `catch`: direct/cached parts appear immediately,
a slow kernel part pops in when it solves (its estimate card reads "building…"
meanwhile), and one part failing no longer blanks the others.
`updateEstimates()` tolerates not-yet-built parts.

**Navigation no longer locks up when zoomed in.** Zoom is multiplicative, and nothing
bounded the camera's approach to its target (`minDistance` was 0), so `dist` decayed
toward zero without ever arriving — measured down to 2e-6 mm. Two things broke on the
way: the camera slipped inside the fixed `near=1` plane (scene clips to blank at
`dist<1`), and pan, which scales by `dist` to stay screen-space-constant, slowed to a
standstill (a full swipe moved the target 8e-7 mm). `minDistance`/`maxDistance` are now
set from the model size, and near/far track the current distance instead of being
pinned at `1`/`100000` — so close inspection of sub-mm features works at any model
scale. Added `window.__app.view()` (camera position, target, distance, near/far,
limits) to make this measurable headlessly.

**`verify.mjs`** gained `--solve-timeout <ms>` (default 180000; the build wait was
a hardcoded 60000, too short for a kernel cold boot), and now prints the page's
`{ready, solving, solveCount, lastError}` plus recent console errors when a wait
times out, instead of only a bare `harness — Timeout` line.

## 2.4.1 — 2026-07-06 — patch

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Edge-hover tooltip (2.4.0) no longer shows through occluding geometry — hovering
now correctly ignores edges hidden behind a nearer surface.

## 2.4.0 — 2026-07-06 — minor

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Hovering a direct-engine part's edge in the 3D view now shows its length in a
tooltip. Not yet available for kernel-tier (WASM) parts — their edges are
tessellated curves, so a per-edge true length needs more than a raycast to
report correctly.

## 2.3.1 — 2026-07-01 — patch

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Kernel-part sliders now trigger a solve only on release (not mid-drag), so a
paused drag no longer wastes a WASM solve on a value the user has already moved
past.

## 2.3.0 — 2026-07-01 — minor

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible. New optional
`MODEL.meta.currency` field; absent = `'$'`, identical to current behavior.

Costs (material picker, per-part cost row, assembly BOM, Export tab) can now be
displayed in any currency via `MODEL.meta.currency`. Cost values themselves
remain unitless numbers — the agent enters them in whatever currency is named.

## 2.2.0 — 2026-07-01 — minor

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Kernel parts no longer generate STL/STEP on every solve — only when an export
button is actually clicked. Ordinary slider-driven rebuilds were previously
paying for two expensive file-format exports nobody asked for yet.

## 2.1.0 — 2026-07-01 — minor

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Fixed `window.__app.solving` getting stuck `true` after a failed rebuild. Added
`window.__app.lastError` so a headless driver can tell a fresh build apart from
a stale one after an error. Kernel export/volume-measurement failures are now
surfaced as warnings instead of silently swallowed.

---

## 2.0.0 — 2026-06-30 — MAJOR

**Auto-upgrade safe:** no — breaking model.js API change, manual migration required.
**model.js compatibility:** Breaking: `estimate()` replaced by `metrics()` +
optional `cost()`; the global print-material picker (`ctx.printMat`) is replaced
by a per-part `materials:[]` field.

`estimate()` split into `metrics()` (required — arbitrary computed quantities)
and optional `cost()` (only where fabrication cost is meaningful); its value is
auto-rolled into the assembly BOM. The global `printMat` picker is replaced by a
per-part `materials:[...]` field, read as `params.material`. Slider debounce is
now engine-aware — only applied to schemas with kernel parts.

### Migration

For each existing project's `model.js`:

1. For each part, split `estimate(out, params, ctx)` into:
   - `metrics(out, params, ctx)` returning the old `rows` array directly (drop
     the `{cost, rows}` wrapper — just return the array).
   - `cost(out, params, ctx)` returning the old `cost` number (or
     `{value, label}` to customize the row label), only if cost is actually
     meaningful for that part — otherwise omit `cost()` entirely.
   - If the old `rows` included a manually-duplicated cost line (e.g.
     `['Filament cost', '$'+cost.toFixed(2)]`), delete that line — the runtime
     now appends it automatically from `cost()`.
2. Anywhere `ctx.printMat` was read: add `materials:[...]` (the same keys that
   were valid before, e.g. `['pla','petg','abs']`) to that part's schema, and
   change the read from `ctx.printMat` to `params.material`.
3. Run `upgrade_runtime.mjs --dir . --force-major` to copy the new runtime files
   after the `model.js` edits above.

---

## 1.0.1 — 2026-06-29 — patch

**Auto-upgrade safe:** yes
**model.js compatibility:** Fully backward-compatible.

Pinch-zoom speed increased for trackpads.

---

## 1.0.0 — 2026-06-29 — MAJOR

**Auto-upgrade safe:** no — project file layout changed; manual migration required before running upgrade_runtime.mjs.
**model.js compatibility:** Fully backward-compatible. No changes to model.js API.

Runtime files (`runtime.js`, `kernel.js`, `theme.css`) moved into a `runtime/`
subdirectory; `index.html` stays at the project root and references them via
`./runtime/`. Trackpad navigation improved: two-finger scroll now pans, pinch
zooms.

### Migration

For each existing project, before running `upgrade_runtime.mjs --force-major`:

1. Create a `runtime/` subdirectory in the project root:
   ```
   mkdir runtime
   ```
2. Move the three engine files into it:
   ```
   mv runtime.js kernel.js theme.css runtime/
   ```
3. Update `index.html` — change the three `<script src>` and `<link>` paths:
   - `<link rel="stylesheet" href="./theme.css">` → `href="./runtime/theme.css"`
   - `<script src="./kernel.js">` → `src="./runtime/kernel.js"`
   - `<script src="./runtime.js">` → `src="./runtime/runtime.js"`
4. Run `upgrade_runtime.mjs --dir . --force-major` to copy the new runtime files.

---

## 0.4.0 — 2026-06-26 — minor

**Auto-upgrade safe:** yes — copy runtime files, no model.js changes required.
**model.js compatibility:** Fully backward-compatible.

Added slider debounce (200ms) to stop runaway kernel solves while dragging,
WASM pre-warming at boot, and param-hash caching to skip redundant kernel
solves. Renamed the `analytic` engine to `direct` (old name still accepted as
an alias). Added geometry helper functions to the scaffold `model.js` template.
Docs (`SKILL.md`, `reference.md`) updated to match.

---

## 0.3.0 — 2026-06-26 — initial

**Auto-upgrade safe:** n/a
**model.js compatibility:** n/a

Initial Cadabra plugin release: parametric CAD scaffold for Claude Code. Two
engine tiers (`direct` plain-JS, `kernel` replicad/WASM); part-card accordion,
dependency-ordered build pipeline, three.js rendering, per-part estimates and
mixed BOM, Export tab (DXF/SVG/STL/STEP), config save/load, localStorage, and
the `window.__app` agent hook.
