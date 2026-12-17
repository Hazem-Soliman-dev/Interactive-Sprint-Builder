---
name: interactive-sprint-builder
description: Plan, build, and merge interactive bilingual (English default with Arabic RTL switch) visual engineering lessons and multi-chapter courses modeled after Algo Lab (byte-sized-algorithms.vercel.app) with O'Reilly 20/80 technical depth. Trigger whenever the user uses /details, /build, /merge, or /fix, or asks to plan a technical curriculum, build an interactive isometric diagram lesson, create a codebase walkthrough with full source code spotlighting, or merge lessons into a unified interactive course HTML app.
---

# Interactive Sprint Builder

Plan, build, and merge interactive bilingual (EN default + AR switch) technical lessons and courses in a single self-contained HTML app modeled after the Algo Lab tactile paper-and-coral app shell, engineered mobile-first while preserving the full 3-column desktop experience.

## When to Use

- Running `/details <topic or codebase>` to architect a course tree and step-by-step lesson blueprint before building.
- Running `/build <topic, blueprint, or codebase>` to generate a complete, self-contained single-file HTML lesson ready for Canvas Preview on mobile and desktop.
- Running `/merge` to combine multiple HTML lessons (both `interactive-sprint-builder` / `lab-builder` and legacy `/build-d` files) into a unified multi-chapter interactive course app with a collapsible course tree, global progress bar, search modal, and responsive cheatsheets.
- Running `/fix <changes>` to upgrade, debug, or refine an existing lesson or course HTML file.

## Core Editorial and Engineering Principles

1. **O'Reilly 20/80 Engineering Rule**: Keep 20% concise "under the hood" mechanics and 80% practical engineering, real-world scenarios, code, or trade-offs. Ban textbook history and filler.
2. **Short Scannable Step Prose**: Write step bodies as 1 to 3 short paragraphs (1 to 3 sentences each) using `<strong>` for key terms, `<em>` for variables, and inline `<code>` for identifiers. Pair with a single-sentence coral `.note` callout (`Notice`, `Rule of thumb`, `Watch out`, `Read it as`). Avoid bullet lists inside `.step-card__body` (use `.note`, `.facts-card`, or `.memory` table instead).
3. **Bilingual EN Default + AR RTL Switch**: Default to English (`lang="en" dir="ltr"`) with a live topbar language switch (`EN` / `AR`) that flips `dir="rtl"` using logical CSS properties and persists in `localStorage` (`'l'`). Keep `<svg dir="ltr">` and `.code-panel` strictly LTR so isometric geometry, arrows, and code never reverse. In Arabic mode, use clear Egyptian/Modern Tech-Arabic keeping engineering terms in English inline.
4. **Algo Lab Visual Fidelity (Mobile-First + Desktop 3-Column)**: Always read `references/design-system.md` and `references/isometric-svg-guide.md` before executing `/build`, `/merge`, or `/fix`. Never invent ad-hoc colors, radii, or layouts when tokens exist.
5. **Single Source of Truth**: Drive the isometric scene, horizontal step rail, step explanation card, dark code panel (or Full Source Code Explorer), and facts/memory card from one `activeStepIndex` state backed by `<script id="lesson-data" type="application/json">`.
6. **Direct Canvas Preview and Size Discipline**: Save every generated HTML file to `<workspace_directory>/artifacts/file_generation/ttl=63d/output/<slug>.html` and display it with `google:show_file` (`file_type: "text/html"`, omitting `presentation_mode` so it opens directly in Canvas Preview). Use Google Fonts (`Inter`, `JetBrains Mono`, `Cairo`) with system fallbacks rather than large base64 WOFF2 blobs so single lessons stay compact and open reliably in Canvas Preview on mobile (`is_canvas: true`).

## Workflow Modes

### Mode 1: `/details` (Course Tree and Lesson Blueprint in Chat)

When the user runs `/details` on a topic, syllabus, book chapter, or codebase:

1. **Course Tree Hierarchy**: Organize the subject into numbered chapters (`01. Foundations`, `02. ...`) and focused micro-lessons (`Lesson N of M`) that map directly to the Algo Lab left sidebar tree.
2. **Per-Lesson Blueprint**: For each lesson, define:
   - **Title and Metadata**: Plain title-case noun phrase, chapter number chip, and step count (typically 4 to 7 steps for concepts, or 8 to 10 steps for multi-file codebases).
   - **Sequential Step Table**: Step number, short label (for the horizontal step rail), 1-word tag chip (`Concept`, `Example`, `Rule`, `Caveat`, `Takeaway`, or `Problem`/`Fix`), core 20/80 mechanism, and 1-sentence coral `Notice` callout.
   - **Bespoke Isometric Scene Plan**: Specify the platforms, coral-hatched cube stacks, dark pill tags, leader lines, and exact visual state transitions across steps.
   - **Right Rail Data Cards**: Specify the dark **Code Panel** content (concise pseudocode with `.is-focus` line numbers per step, or full source file line mapping for codebases) and choose either a **Facts Card** (key/value chips + assumption note) or a **Memory / State Table** (`.memory`).
3. **Codebase Walkthroughs**: When source files are provided, open `/details` with an **Inter-File Collaboration Map** (file, layer, depends on, called by, role) and map every step to exact line ranges inside the full verbatim files.

### Mode 2: `/build` (Single-File Interactive HTML Lesson)

Read `references/design-system.md`, `references/isometric-svg-guide.md`, and `references/lesson-data-schema.md`, then generate a zero-dependency single-file HTML lesson:

1. **App Shell (Desktop + Tablet + Mobile)**:
   - **Topbar (`64px` desktop / `56px` mobile)**: Menu button (`< 1260px`), dynamic course brand mark + `<mark>` title, working nav tabs only (`Learn`, `Cheatsheet` if included; omit dead tabs and third-party author credits), search trigger (`Ctrl K`), `EN`/`AR` language toggle, and Light/Dark theme toggle.
   - **Left Sidebar (`262-276px` desktop / off-canvas drawer `< 1260px`)**: Course tree with collapsible chapters, connector guide lines, lesson counts, active coral highlight, and bottom `Progress` pill.
   - **Center Lesson Card**: `h1` title + chapter trail + 4-step isometric `.stairs` progress graphic, flex-filling `.system-view` isometric stage (with fading diamond floor grid and playback/fullscreen/zoom controls), and `.steps` horizontal step rail with `<-/->` keyboard navigation.
   - **Right Reading Rail (`400-440px` desktop, scrolls independently)**: `.step-card` (counter, 1-word chip, title, paragraphs, coral `.note`, `Back` / `Next: <next label>` buttons) + dark `.code-panel` (line numbers, hanging indents, `.has-focus`/`.is-focus` spotlighting; plus file tabs and cross-file jump chips for codebases) + `.facts-card` or `.memory` table.
   - **Mobile Reordering (`<= 899px` / `<= 639px`)**: Apply `display: contents` on `.lesson` and `.rail` so content flows as: Lesson Head -> Sticky Full-Bleed Isometric Diagram (`top: 0`) -> Step Card -> Steps Rail -> Code Panel -> Facts/Memory Card, with `.step-card__nav` fixed at the bottom (`backdrop-filter: blur(10px)`).
2. **Bespoke Isometric Diagram and Gestures**:
   - Render a topic-specific animated SVG scene per step using Algo Lab primitives (cream top, light left face, blush right face with diagonal coral hatch, crisp ink outlines, dark pill tags).
   - Wire `requestAnimationFrame` + `path.getPointAtLength()` for moving packets, `Play/Pause/Replay`, `Fullscreen`, and zoom-conditional mobile gestures (swipe changes step at `scale === 1` with RTL inversion; drag pans when `scale > 1`; pinch-to-zoom and double-tap zoom with dynamic `Fit` button).
3. **Structured Data Contract**: Embed all lesson content, bilingual strings, step diagram states, and source files inside `<script id="lesson-data" type="application/json">` separate from the rendering engine.
4. **Canvas Verification**: Write to `artifacts/file_generation/ttl=63d/output/<slug>.html` and call `google:show_file`. Confirm `is_canvas: true` (if a file-tag fallback occurs due to size, compact data/CSS and re-show).

### Mode 3: `/merge` (Unified Multi-Chapter Course App)

When the user runs `/merge` with multiple lesson HTML files:

1. **Extract Lesson Data (Backward-Compatible)**: Parse `<script id="lesson-data" type="application/json">` from each file. For legacy `/build-d` files without that script tag, extract the inline `STEPS`/`LESSON_DATA` object cleanly without rewriting lesson text and normalize it into `COURSE_DATA`.
2. **Deduplicate Engine**: Output one self-contained Algo Lab HTML course shell containing all chapters and lessons in the Left Sidebar Course Tree (single-open accordion chapters, `x/y` completion counters, global `Progress` pill persisted in `localStorage`).
3. **Wire Cross-Course Navigation**:
   - Working `Ctrl K` / `Cmd K` Search Modal filtering across all chapters, lessons, steps, files, and rules.
   - Topbar `Learn` and `Cheatsheets` views (render Cheatsheets as a mobile-first responsive card grid: 1 column `< 720px`, 2 columns desktop, with 1-tap `Open in lesson` jump buttons; never use wide raw tables that clip on mobile).
   - For large courses (10+ local files), also offer a lightweight zero-dependency Python merge script for instant local bundling.

### Mode 4: `/fix` (Targeted Upgrade or Bug Fix)

Inspect the provided HTML file, apply the requested visual, responsive, RTL, diagram, or content fix while preserving the Algo Lab tokens and `<script id="lesson-data">` contract, and present the updated `.html` via `google:show_file`.

## Gotchas

- **No whitespace between `.code__line` spans**: Inside `<pre class="code"><code>`, newlines or spaces between `<span class="code__line">` elements create unwanted blank lines. Emit them concatenated with zero inter-tag whitespace.
- **No CSS `z-index` inside SVG**: Always use the 4 fixed `<g>` layers (`#layer-grid`, `#layer-edges`, `#layer-nodes`, `#layer-overlays`) so cubes never overlap pills or labels.
- **Diagram nodes are not buttons**: Do not attach click handlers to cubes or edges; reserve pointer interaction on the canvas for swipe, pan, pinch-zoom, and double-tap.
- **Offline / Android `content://` safety**: Wrap all `localStorage` and `JSON.parse` calls in `try { ... } catch (e) {}` and avoid `alert()`/`confirm()`/`prompt()`.
- **Keep `dir="ltr"` on SVG and Code**: Even when the page flips to Arabic (`dir="rtl"`), lock `<svg dir="ltr">` and `.code` to LTR with `unicode-bidi: isolate`.
