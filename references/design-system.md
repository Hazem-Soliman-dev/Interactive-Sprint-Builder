# Algo Lab Design System, Responsive Shell, and RTL Rules

Exact tokens, layout grid, breakpoints, and component CSS derived from Algo Lab (`byte-sized-algorithms.vercel.app`), adapted for bilingual EN/AR switching and Canvas Preview efficiency.

## 1. Fonts (Lightweight Canvas-Safe Setup)

Load `Inter`, `JetBrains Mono`, and `Cairo` (for Arabic) via Google Fonts with clean system fallbacks so single-file lessons stay compact (~30-45 KB) and render directly in Canvas Preview:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;600;700;800&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

## 2. Design Tokens (Light and Dark Modes)

Use CSS custom properties strictly; never hardcode hex colors inside component rules.

```css
:root {
  color-scheme: light;
  --page: #f7f4ee;
  --paper: #f7f4ee;
  --paper-raised: #f9f7f2;
  --paper-sunk: #e9e3da;
  --paper-sunk-strong: #e1dbd2;
  --line: #dfdbd2;
  --line-soft: #e7e3db;
  --line-strong: #cfc9bf;
  --ink: #2a2b2f;
  --ink-2: #434247;
  --ink-3: #77746f;
  --ink-4: #a5a19a;

  /* Coral accent: strictly for active/current/emphasized states */
  --coral: #e2705a;
  --coral-deep: #d6624b;
  --coral-300: #f3bcae;
  --coral-200: #f7cec0;
  --coral-100: #fae0d6;
  --coral-50: #fcece5;
  --coral-ink: #7c2717;

  /* Code panel stays dark in both themes */
  --code-bg: #2d2e32;
  --code-fg: #e9e6e0;
  --code-dim: #a3a7b8;
  --code-gutter: #7c7e87;
  --code-kw: #f08a6d;
  --code-str: #e6c477;
  --code-type: #93cfc6;

  --font-sans: "Inter", var(--script-fonts, ui-sans-serif), system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, Consolas, monospace;
  --r-card: 14px;
  --r-ctl: 8px;
  --r-chip: 7px;

  --shadow-card: 0 1px 0 #ffffffbf inset, 0 1px 2px #4a3a280a, 0 6px 14px -8px #4a3a281f;
  --shadow-ctl: 0 1px 0 #fffc inset, 0 1px 2px #4a3a280d;
  --shadow-coral: 0 1px 0 #ffffff38 inset, 0 1px 2px #a03c2847, 0 4px 10px -4px #d45f4873;
  --shadow-pop: 0 1px 0 #ffffffbf inset, 0 2px 4px #4a3a280f, 0 30px 60px -22px #4a3a2873;

  --hover: #2b2c300d;
  --veil: #e9e3da9e;
  --stage: var(--paper-raised);
  --grid-line: #d2cabd;
  --on-coral: #fff;
  --mark: var(--coral-200);
  --mark-ink: inherit;
  --brand-tile: var(--ink);
  --brand-line: var(--paper);
  --grain: .55;
  --grain-blend: multiply;
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --page: #0b0c0e;
  --paper: #141518;
  --paper-raised: #1a1b1f;
  --paper-sunk: #24262b;
  --paper-sunk-strong: #2e3036;
  --line: #26282d;
  --line-soft: #1f2125;
  --line-strong: #383b42;
  --ink: #f2f0eb;
  --ink-2: #c8c5bf;
  --ink-3: #908d87;
  --ink-4: #66645f;
  --coral: #e8694e;
  --coral-deep: #f07a5f;
  --coral-300: #94402e;
  --coral-200: #6e2f21;
  --coral-100: #4c2219;
  --coral-50: #271612;
  --coral-ink: #f6ab98;
  --code-bg: #101114;
  --code-fg: #e9e6e0;
  --code-dim: #9da1b0;
  --code-gutter: #6c6e77;
  --shadow-card: 0 1px 0 #ffffff09 inset, 0 10px 24px -14px #000000b3;
  --shadow-ctl: 0 1px 0 #ffffff0d inset, 0 1px 2px #0006;
  --shadow-coral: 0 1px 0 #ffffff2e inset, 0 1px 2px #00000080, 0 6px 16px -6px #e8694e80;
  --shadow-pop: 0 1px 0 #ffffff0d inset, 0 0 0 1px #00000080, 0 30px 70px -20px #000000d9;
  --hover: #ffffff0f;
  --veil: #060708a8;
  --stage: #0f1012;
  --grid-line: #212327;
  --mark: var(--coral);
  --mark-ink: #1c0d09;
  --brand-tile: #202226;
  --brand-line: #f2f0eb;
  --grain: .22;
  --grain-blend: soft-light;
}

:root:lang(ar) {
  --script-fonts: "Cairo", "SF Arabic", "Segoe UI", "Noto Sans Arabic", Tahoma;
}
```

### Tactile Paper Grain Overlay

Keep `body::after` so the paper surface has subtle tactile warmth instead of looking flat:

```css
body::after {
  content: "";
  z-index: 100;
  pointer-events: none;
  mix-blend-mode: var(--grain-blend);
  opacity: var(--grain);
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='260' height='260'%3E%3Cfilter id='n' x='0' y='0' width='100%25' height='100%25'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix values='0 0 0 0 .42 0 0 0 0 .36 0 0 0 0 .28 0 0 0 .16 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  position: fixed;
  inset: 0;
}
```

## 3. Page Shell and Responsive Breakpoints

The layout is a fixed-viewport 3-column desktop app shell (`>= 1260px`) that degrades cleanly through 6 breakpoints into a mobile-first stacked layout with a sticky full-bleed diagram and a fixed frosted bottom navigation bar.

### Desktop (`>= 1260px`)

- `.app`: `display: grid; grid-template-rows: auto minmax(0, 1fr); height: 100dvh; min-width: 1260px; min-height: 860px;`
- `.topbar`: `height: 64px; padding: 0 16px 0 20px; border-bottom: 1px solid var(--line); display: flex; align-items: center;`
- `.workspace`: `display: grid; grid-template-columns: clamp(262px, 14.2vw, 276px) minmax(0, 1fr) clamp(400px, 23.5vw, 440px); gap: 14px; padding: 12px 12px 10px 10px; min-height: 0;`
- `.lesson` (`.card`): `display: flex; flex-direction: column; gap: 14px; padding: 0 14px 14px; min-width: 0; min-height: 0; container: lesson / inline-size;`
- `.rail`: `display: flex; flex-direction: column; gap: 14px; overflow-y: auto; min-width: 0; min-height: 0; margin: 0 -8px -10px; padding: 0 8px 10px;`
- `.card`: `border: 1px solid var(--line); border-radius: var(--r-card); background: var(--paper); box-shadow: var(--shadow-card);`
- `.panel`: `border: 1px solid var(--line); border-radius: 12px; background: var(--paper-raised); box-shadow: var(--shadow-ctl);`

### Responsive Breakpoints

| Breakpoint | Behavior |
|---|---|
| `<= 1480px` | Hide `.search kbd` (`Ctrl K` hint). |
| `<= 1259.98px` | `.app` drops `min-width`/`min-height` (`height: 100dvh`). `.sidebar` becomes a fixed off-canvas drawer (`width: min(330px, 88vw)`, slides from `inset-inline-start`, `.app.is-menu-open .sidebar` reveals it over `.scrim`). `.topbar__menu` appears. Inactive `.nav__item` collapses to `42px` icon square. `.workspace` becomes 2 columns: `minmax(0, 1fr) clamp(340px, 37vw, 430px)`. Tree rows grow to `min-height: 42px` / `40px` for touch. |
| `<= 899.98px` | `.app` becomes `display: block; height: auto` (normal page scroll). `.nav` hides (move tabs into sidebar drawer on mobile if needed). `.workspace` becomes `display: flex; flex-direction: column; gap: 12px; padding: 12px 12px 28px`. `.lesson` and `.rail` use `display: contents` so children reorder: `.lesson__head` (`order: 1`), `.system-view` (`order: 2`, `position: sticky; top: 8px; height: clamp(260px, 48dvh, 540px); z-index: 30`), `.step-card` (`order: 3`), `.steps` (`order: 4`), `.code-panel` and `.facts-card`/`.memory` (`order: 5`). `h1` drops to `30px`. |
| `<= 639.98px` | `.topbar` `56px`. `.search` and `.tool-btn--lang` collapse to `40px` compact buttons. `.lesson__head` stacks vertically (`h1` `27px`, `.trail .stairs` hidden). `.system-view` goes full-bleed (`margin: 0 -10px; border-radius: 0; border-inline: 0; top: 0; height: clamp(230px, 44dvh, 400px)`). `.step-card__nav` becomes a **fixed bottom bar** (`position: fixed; bottom: 0; left: 0; right: 0; padding: 10px 12px calc(10px + env(safe-area-inset-bottom)); background: color-mix(in srgb, var(--page) 88%, transparent); backdrop-filter: blur(10px); border-top: 1px solid var(--line); z-index: 40`). `.workspace` bottom padding grows to `calc(84px + env(safe-area-inset-bottom))`. |
| `<= 379.98px` | `.brand__name` hides; `.brand__mark` remains. |
| `<= 899.98px` and `height <= 520px` | `.system-view` becomes `position: static; height: 78dvh; box-shadow: none` (landscape phone safety). |

Container queries on `.lesson`: `<= 760px` step labels `12.2px`; `<= 700px` `h1` `30px`; `<= 650px` hide `.steps__keys`.

## 4. Typography Scale and Spacing Rhythm

- **Page title (`.lesson__head h1`)**: `38px / 1.12 / 800 / -0.03em`
- **Step title (`.step-card__title`)**: `21px / 1.2 / 780 / -0.032em`
- **Card title (`.card__title`)**: `17.5px / 1.2 / 750 / -0.032em`
- **Body prose (`.step-card__body`)**: `14.2px / 21px / 440 / -0.006em` (`gap: 9px` between `<p>`)
- **Note callout (`.note p`)**: `13.3px / 19px / 400` inside `border: 1px solid var(--coral-200); background: var(--coral-50); border-radius: 10px`
- **Eyebrow (`.eyebrow`)**: `11.5px / 1.3 / 680 / 0.075em; text-transform: uppercase` (disable `text-transform` and `letter-spacing` when `html[dir="rtl"]` so Arabic letters stay connected)
- **Code (`.code`)**: `12.3px / 19.8px / 470` mono, `font-variant-ligatures: none`, gutter `<i>` `11.5px` `--code-gutter`
- **Spacing rhythm**: `14px` between stacked cards and lesson sections; `12-16px` card padding; `1px solid var(--line)` on cards/panels, `1px solid var(--line-strong)` on controls.

## 5. Key Components

- **Icons (`.icon`)**: Always `24x24` inline stroke SVGs (`fill: none; stroke: currentColor; stroke-width: 1.9px; stroke-linecap: round; stroke-linejoin: round; width: 1.25em; height: 1.25em`).
- **Steps Rail (`.steps__rail`)**: Horizontal `grid-auto-flow: column` with `30x30` numbered circles (`.steps__num`), connector line (`1.5px` `--line-strong`, coral up to active step), hidden bold `data-label` pseudo-element to prevent reflow, and `.has-earlier`/`.has-later` edge masks.
- **Dark Code Panel (`.code-panel`)**:
  - Concatenated `<span class="code__line"><i>1</i><span style="--indent:0">...</span></span>` with zero whitespace between spans.
  - Token classes: `.tok-kw` (coral), `.tok-str` (`--code-str`), `.tok-op` (`--code-type`), `.tok-com` (italic `--code-gutter`).
  - Line spotlight: add `.has-focus` to `<pre class="code">` and `.is-focus` to highlighted line(s) (non-focused lines fade to `opacity: 0.42`, focused lines get a coral left border and `#e2705a1c` wash; error steps use `#ef4444` border and `#ef444420` wash).
  - For codebase walkthroughs: render a compact file-tab strip and cross-file jump chips (`FileA.java (L10-14) -> FileB.java (L33-36)`) inside `.code-panel` header, with smooth auto-scroll to the first `.is-focus` line.
- **Facts Card (`.facts-card`) & Memory Table (`.memory`)**:
  - `.facts-card` uses `<dl>` rows (`min-height: 34px`) with right-aligned `.chip` values (`--paper-sunk`, `tabular-nums`, coral when `.is-best` or `.is-active`) and a `.facts-card__note` assumption footer.
  - `.memory` uses `border-collapse: separate; border-spacing: 0 3px` with rounded `--paper-sunk` cells and `.is-here`/`.is-new` coral row washes.
- **Responsive Cheatsheets View (for `/merge`)**: Render as a responsive card grid (`.cheat-grid`: `1fr` on `< 720px`, `repeat(2, minmax(0, 1fr))` on desktop) using `.card` shells, color chips, monospace formulas (`overflow-wrap: anywhere`), and a 1-tap `Open in lesson` button.

## 6. RTL Mirroring Rules (`dir="rtl"`)

- Flip `document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr'` and `lang = lang`.
- Use logical properties (`margin-inline-start`, `padding-inline`, `inset-inline-start`, `border-inline-end`) so the sidebar drawer, tree guide lines, trail, and step buttons mirror naturally.
- For Arabic (`html[dir="rtl"]`): set `letter-spacing: 0` on `.eyebrow`, `.chip--tag`, `.lesson__head h1`, and `.step-card__title` so Arabic cursive glyphs never disconnect.
- Mirror drawer off-canvas transform: `html[dir="rtl"] .sidebar { transform: translateX(104%); }` when closed at `<= 1259.98px`.
- Mirror directional step connector gradient in `.steps__item.is-active:not(:first-child,:last-child)::before` to `linear-gradient(to left, var(--coral) 50%, var(--line-strong) 0)` when `html[dir="rtl"]`.
- Lock `<svg dir="ltr">` and `.code` to `direction: ltr; text-align: left; unicode-bidi: isolate`.
