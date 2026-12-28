# CLAUDE.md -- D3 Heatmap UI component

Context for Claude Code (or any agent) continuing work on this project.

## What this is

A ServiceNow **Next Experience / UI Builder** custom component that renders a
configurable matrix **heatmap** with D3 v7. It is a sibling of the **D3 Line
Chart** / **D3 Column Chart** components and mirrors their architecture and
conventions -- but its **data shape is different** (see Data contract below).

- Component tag: `x-1295779-heatmap-chart-uic` . Scope: `x_1295779_heat_0` (scopeName must be <= 18 chars)
- Vendor prefix `x_1295779` is shared with the line/column charts.
- CSS class prefix: `hc` (e.g. `.hc-root`, `.hc-svg`, `.hc-tooltip`, `.hc-cell`).

## Architecture (important conventions)

- **Seismic + D3 split.** The snabbdom `view` renders only a single stable
  `<div class="hc-root">`. D3 owns the SVG imperatively.
  `drawChart(container, props, dispatch)` in
  `src/x-1295779-heatmap-chart-uic/chart.js` fully re-renders on every property
  change. Never mix snabbdom virtual DOM with D3 mutation on the same nodes.
- **Lifecycle** (`index.js`): redraw on `COMPONENT_RENDERED` and
  `COMPONENT_PROPERTY_CHANGED`; a `ResizeObserver` (wired in
  `COMPONENT_DOM_READY`) redraws on width changes only, and skips re-animating so
  the fade-in isn't snapped to its end state. State is stashed on
  `host._hcLast` / `host._hcWidth` / `host._hcResizeObserver`.
- **D3 imports must be NAMED submodule imports** (`import { select } from
'd3-selection'`, `import { scaleBand, scaleSequential, scaleDiverging,
scaleQuantize } from 'd3-scale'`, `import { interpolateBlues, ... } from
'd3-scale-chromatic'`), not `import * as d3`. The ServiceNow prod build
  tree-shakes a passed-around namespace and would strip methods. Only the `d3`
  meta-package is a dependency; submodules resolve through it.
- **No `d3-transition`.** The fade/grow-in animation grows each cell from its
  center and fades opacity via `requestAnimationFrame`, with a diagonal per-cell
  stagger. Don't introduce `d3-transition` -- it gets tree-shaken out.
- **Indentation is TABS** in JS (see `.editorconfig`); ESLint uses
  `@tectonic/tectonic/servicenow`.
- **Server files are ES5** (`server/*.js`) -- scoped/global ServiceNow
  compatibility (no `let`/arrow funcs/template literals there).

## Files

- `src/x-1295779-heatmap-chart-uic/index.js` -- `createCustomElement`: property
  defaults + lifecycle. Note `hasData()` accepts both the flat-array and the
  explicit-order object form before falling back to `SAMPLE_DATA`.
- `src/x-1295779-heatmap-chart-uic/chart.js` -- the D3 renderer (the bulk of the
  logic): `normalizeData` (auto-detects array vs object form), color scale build
  (sequential/diverging/quantize + reverse + fixed domain), band scales, cells
  with missing-cell blanks, auto-contrast labels, color legend (right/bottom),
  tooltip, events, and the rAF animation.
- `src/x-1295779-heatmap-chart-uic/sampleData.js` -- `SAMPLE_DATA` (a flat cell
  array; a day x hour activity matrix).
- `src/x-1295779-heatmap-chart-uic/styles.scss` -- host/container/tooltip styles.
- `now-ui.json` -- UI Builder manifest: every property (section-prefixed labels) +
  the `CHART_CLICKED` / `CELL_CLICKED` / `CELL_HOVERED` actions. **Keep this in
  sync with the `properties` block in `index.js` and the prop reads in
  `chart.js`.** JSON-typed `data` default lives in `index.js`, NOT the manifest.
- `server/` -- platform-side sources (`D3MatrixData.js` Script Include + the
  Data Transform script + properties JSON + sanity-test background script +
  README). NOT shipped by `snc ui-component deploy`; created as platform records.
- `scripts/verify_chart.mjs` -- headless verification harness (47 scenarios).

## Data contract (DIFFERENT from line/column)

`data` = a **flat array of cells** `[ { x, y, value } ]` where `x` = column
category, `y` = row category, and `value` drives the cell **COLOR**. Missing
`(x,y)` pairs render as blank cells. An explicit-order object form is also
accepted and auto-detected: `{ xCategories, yCategories, cells: [...] }`.

This contrasts with the line/column charts' `series` array of
`{ name, color, data: [ { label, value } ] }`, where color = series identity and
`value` = a bar height / line position. The heatmap server Script Include is
**`D3MatrixData`** (groups by TWO fields: `xField` AND `yField`), separate from
the line/column `D3ChartData` (groups by one).

## Build / dev / deploy

```bash
npm install
snc ui-component develop --open          # local hot-reload harness (example/element.js)
snc ui-component generate-update-set --offline
snc ui-component deploy                   # push to the connected instance
```

Requires the `snc` CLI + a configured profile. The CLI needs a real instance.

## How to verify changes without an instance

```bash
node scripts/verify_chart.mjs --chart src/x-1295779-heatmap-chart-uic/chart.js
```

Bundles `chart.js` with real d3 (esbuild) and runs `drawChart` in jsdom across a
property matrix, asserting an `<svg>` with no exceptions. Server logic: load
`server/D3MatrixData.js` with `Class = { create: () => function(){} }` stubbed
and exercise `fromRows(...)` (pure JS; `fromAggregate` needs Glide). All 47
scenarios passed during the build.

## If adding a property

Update all three places: `now-ui.json` (manifest), `index.js` (default), and the
read in `chart.js`. Add a scenario to `scripts/verify_chart.mjs`.

## Metrics Portal: the `displayConfig` property

The chart accepts its whole configuration as one JSON object (`displayConfig`), so the Metrics Portal
can configure any chart type through a single property. See `src/<tag>/displayConfig.js` — it is the
same file in all 14 chart components.

- **`PROPERTIES` is hoisted out of `createCustomElement`** and `DEFAULTS = defaultsFrom(PROPERTIES)`.
  One object both registers the component's properties and supplies the fallback values a
  `displayConfig` resolves against, so the two can't drift.
- **`render()` resolves first:** `resolveDisplayConfig(boundProperties, DEFAULTS, DATA_PROPS)` returns
  the effective property set; everything downstream reads it unchanged.
- **Strict precedence.** Empty (`{}`) / absent config → the bound properties pass straight through. A
  non-empty config → `{ ...DEFAULTS, ...config }`, i.e. the individual properties are ignored _entirely_
  and omitted keys fall back to defaults rather than to panel values. Don't "helpfully" turn this into a
  merge over `properties` — the whole point is that one config object renders identically everywhere.
- **Keys are snake_case** (the ServiceNow column names), normalized to camelCase; camelCase passes
  through. Unknown keys are dropped with a `console.warn`.
- **`DATA_PROPS` is never configurable** — data is bound separately and is restored after the merge, so
  it can't be clobbered by the config or reset to the sample data in `DEFAULTS`.
- **Four-places sync now:** a new property goes in `now-ui.json`, `PROPERTIES` in `index.js`, a read in
  `chart.js` — and it becomes settable via `displayConfig` for free (it's keyed off `DEFAULTS`).
