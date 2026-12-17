# Algo Lab Isometric SVG and Interaction Guide

Rules for rendering crisp, tactile Algo Lab isometric diagrams with coral-hatched cubes, fading diamond floor grids, 4-layer painter's algorithm ordering, `requestAnimationFrame` packet animations, and mobile touch gestures.

## 1. Stage Wrapper and Fading Diamond Floor Grid

Wrap every diagram inside `.panel.system-view` with `.system-view__stage`:

- `.system-view` provides `background: var(--stage)` and a `::after` radial gradient overlay (`transparent 30%` -> `var(--stage) 100%`) that dissolves the isometric floor grid softly into the panel edges.
- `.stage-grid` draws an oversized `rect` filled with a `49.847 x 23.244` isometric diamond `<pattern id="sc-floor">` (`stroke: var(--grid-line); stroke-width: 1px`).
- Place subtle floating playback/fullscreen/zoom controls (`Replay`, `Play/Pause`, `Fullscreen`, and dynamic `Fit` when `scale > 1`) in a compact corner toolbar (`.stage-ctl`) with `z-index: 5` so they never obscure the diagram center.

## 2. Algo Lab Isometric Color Palette (Light and Dark)

Never use neon colors or uncoordinated rainbow fills. Use the shared `.scene` CSS custom properties:

```css
.scene, .stairs {
  --iso-top: #faf8f3;
  --iso-left: #f2eee7;
  --iso-blush: #fbe2d8;
  --iso-blush-soft: #fcebe3;
  --iso-blush-deep: #f8d2c5;
  --obj-ink: var(--ink);
  --obj-paper: var(--paper);
  --floor-ink: var(--ink);
  --tag-fill: var(--ink);
  --tag-line: transparent;
  --tag-text: var(--paper);
  --tag-quiet-fill: var(--paper-sunk-strong);
  --tag-quiet-text: var(--ink-2);
  --out-top: #f3f0ea;
  --out-side: #ebe6de;
  --out-dark: #c9c3ba;
  --out-line: #bcb6ad;
  --cast: #4f3d2a;
  --cast-strength: .24;
  overflow: visible;
}

:root[data-theme="dark"] :is(.scene, .stairs) {
  --iso-top: #e6e3dc;
  --iso-left: #d6d2ca;
  --iso-blush: #eac8bb;
  --iso-blush-soft: #eed6cc;
  --iso-blush-deep: #dfb3a3;
  --obj-ink: #282a2f;
  --obj-paper: #f2f0eb;
  --coral: #dd684f;
  --coral-deep: #cd583f;
  --floor-ink: #dcd9d2;
  --tag-fill: #1c1d21;
  --tag-line: #868990;
  --tag-text: #f2f0eb;
  --tag-quiet-fill: #25272c;
  --tag-quiet-line: #4a4d54;
  --tag-quiet-text: #c8c5bf;
  --cast: #000;
  --cast-strength: .45;
}
```

### Signature Hatch Patterns

Define diagonal coral hatch patterns inside `<defs>` for right faces of active cubes and platforms:

```xml
<pattern id="iso-hatch" width="4.3" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(32)">
  <rect class="p-coral" width="2.95" height="8"/>
</pattern>
<pattern id="iso-hatch-wide" width="7" height="10" patternUnits="userSpaceOnUse" patternTransform="rotate(32)">
  <rect class="p-coral" width="3.4" height="10"/>
</pattern>
```

## 3. Strict 4-Layer SVG Architecture (No CSS `z-index`)

SVG paints strictly in DOM order. Structure `<svg class="scene" dir="ltr">` into 4 fixed `<g>` layers so cubes never overlap pills or text:

```xml
<svg class="scene" viewBox="0 0 640 420" dir="ltr" role="img" aria-label="...">
  <defs><!-- hatch patterns, markers --></defs>
  <g id="layer-platforms"></g> <!-- 1. Base isometric trays, platforms, floor outlines -->
  <g id="layer-edges"></g>     <!-- 2. Connector lines, dashed paths, arrows -->
  <g id="layer-nodes"></g>     <!-- 3. Cubes, cylinders, stacks sorted back-to-front (ascending y, then z) -->
  <g id="layer-overlays"></g>  <!-- 4. Animated packets, leader lines, dark/coral pill tags, value labels -->
</svg>
```

## 4. Standard Algo Lab Primitives

- **Unit Cube (`.block`)**: `38.06` wide, `15.88` top diamond height, `16px` vertical extrusion.
  - Top face (`.block__top`): `--iso-top`
  - Left face (`.block__face`): `--iso-left`
  - Right face (`.block__side` + `.block__hatch`): `--iso-blush` overlaid with `url(#iso-hatch)`
  - Outline (`.s-ink.s-hair`): `1.1px` `--obj-ink` with `stroke-linejoin: round`
  - Stack vertical cubes `16px` apart; rest a cube on a floor plane at `plane_y - 8.87`.
- **Platform / Stage Tray (`.plat`)**: Isometric slab with dark ink left wall (`.f-ink`), coral-hatched blush right wall (`.f-blush` + `url(#iso-hatch-wide)`), and cream top (`.f-top`). Inactive/dimmed platforms take `.is-out` (`--out-dark`, `--out-side`, hatch `opacity: 0`).
- **Callout Tags (`.beads` / `.tag`)**:
  - Leader line (`.s-lead`, `1.5px` `--floor-ink`) ending in an anchor dot (`.tag__dot`, `r="2.8"`) + rounded pill (`.tag__box`, `rx="13"`, height `26px`) + centered text (`.t-tag`, `12.5px` weight `500`).
  - Use `.tag--coral` (`--coral-deep`) for the primary highlight callout (e.g., `n = 2`, `active`, `error`), default dark `.tag__box` for metrics/values (`4 steps`, `O(n)`), and `.tag--quiet` for secondary annotations.
- **Header Stairs Indicator (`.stairs`)**: Small `71.88 x 55.12` 4-step isometric staircase in `.lesson__head .trail` with `.is-current` (coral tread + coral-200 riser + `.stairs__marker` circle) and `.is-done` (`--iso-blush-deep` tread). Hides below `640px`.

## 5. Collision Prevention and RTL Text Isolation

- **Clearance**: Maintain at least `36px` above top vertices and `48px` below base vertices for labels. For stacked cubes, place one base label underneath and use horizontal leader lines to the left or right for upper layers.
- **RTL Safety**: Enforce both HTML `dir="ltr"` on `<svg>` and CSS isolation so Arabic page direction never flips punctuation, arrows, or filenames inside diagrams:

```css
.scene, .scene text, .scene tspan {
  direction: ltr;
  unicode-bidi: isolate;
  font-family: var(--font-sans);
  text-rendering: geometricPrecision;
  user-select: none;
}
```

- Keep node titles `>= 13.5px` (`font-weight: 700`) and pill/mono text `>= 11.5px` (`JetBrains Mono`, never bare `monospace` / `Courier New`). Add `paint-order: stroke; stroke: var(--stage); stroke-width: 3px; stroke-linejoin: round` to any text resting directly over the floor grid.

## 6. Packet Animation and Touch Gestures

- **Packet Motion**: Animate moving request/data packets using `path.getPointAtLength(t * totalLen)` inside `requestAnimationFrame` (avoid CSS `offset-path` which jitters under mobile pinch-zoom). Respect `prefers-reduced-motion: reduce`.
- **Error / Overload State**: Highlight affected cubes/tags in alert coral-red (`#dc2626`) and animate bounced/dropped failure dots when illustrating exceptions, bottlenecks, or rejected requests.
- **Zoom-Conditional Touch Gestures (`touch-action: none` on `.system-view__stage`)**:
  - At `scale === 1`: horizontal single-finger swipe (`|dx| > 40px` and `|dx| > |dy| * 1.5`) steps to Next/Previous step (invert swipe direction when `html[dir="rtl"]`).
  - At `scale > 1`: single-finger drag pans smoothly without changing steps; reveal the `Fit` reset button.
  - Two-finger pinch zooms around midpoint (`scale` clamped to `1..2.8`); double-tap toggles `1x <-> 1.8x`.
  - Keep diagram nodes non-clickable so touch gestures never accidentally fire popups.
