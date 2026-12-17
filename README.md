<div align="center">

# Interactive Sprint Builder

**Plan, build, and merge interactive bilingual (EN default + AR RTL switch) visual engineering lessons and multi-chapter courses in a single self-contained HTML app.**

[![License: MIT](https://img.shields.io/badge/License-MIT-e2705a.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Output: Single-File HTML](https://img.shields.io/badge/Output-Single--File_HTML5-2a2b2f?style=flat-square)](#)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_(Vanilla_JS)-2ea44f?style=flat-square)](#)
[![Language: Bilingual EN + AR RTL](https://img.shields.io/badge/Layout-Bilingual_(EN_Default_%2B_AR_RTL)-d97706?style=flat-square)](#)

[📖 **How It Works**](#-core-workflow--commands) · [📦 **Structure**](#-repository-structure) · [⚡ **Installation**](#-installation--setup)

</div>

---

## 💡 Why This Skill Exists

Reading static PDFs, scattered lecture slides, or long walls of AI-generated chat text is passive and easy to forget. Technical mastery requires **visual mental models, real code inspection, and active step-by-step exploration**.

**`interactive-sprint-builder`** (`Interactive-Sprint-Builder`) transforms technical topics, book chapters, syllabi, or multi-file codebases into **single-file interactive visual engineering lessons and courses** modeled after **Algo Lab** (`byte-sized-algorithms.vercel.app`) with **O'Reilly 20/80** technical depth (20% concise under-the-hood mechanics, 80% practical engineering, code, and trade-offs).

Every generated lesson or merged course is a 100% self-contained `.html` file that runs on desktop and mobile—complete with animated isometric SVG diagrams, a dark spotlighted code panel (or full codebase explorer), facts/memory cards, live `EN`/`AR` RTL switching, light/dark themes, and `localStorage` persistence.

---

## ✨ Key Features

* 🎨 **Algo Lab Tactile Paper-and-Coral Shell:**
  * Warm paper palette (`#f7f4ee`) with subtle grain texture, coral accent (`#e2705a`), and crisp Dark Mode (`#0b0c0e` / `#141518`).
  * Desktop 3-column workspace (collapsible course tree sidebar, center isometric stage + horizontal step rail, independently scrolling right reading rail) that adapts cleanly to tablet and mobile with a sticky full-bleed diagram and frosted bottom navigation bar.
* 🌍 **Bilingual EN Default + AR RTL Switch:**
  * Defaults to English (`lang="en" dir="ltr"`) with a live topbar `EN` / `AR` toggle that flips `dir="rtl"` using logical CSS properties and persists in `localStorage`.
  * Locks `<svg dir="ltr">` and `.code-panel` strictly LTR (`unicode-bidi: isolate`) so isometric geometry, arrows, and code never reverse.
* 🧊 **Bespoke Isometric SVG Diagrams & Touch Gestures:**
  * Crisp 4-layer painter-ordered SVG scenes (`#layer-platforms`, `#layer-edges`, `#layer-nodes`, `#layer-overlays`) with coral-hatched cubes, fading diamond floor grids, and `requestAnimationFrame` + `path.getPointAtLength()` packet animations.
  * Zoom-conditional mobile gestures: swipe to change steps at `1x`, drag to pan when zoomed, pinch-to-zoom (`1x–2.8x`), double-tap zoom, `Play/Pause/Replay`, `Fullscreen`, and dynamic `Fit` reset.
* 💻 **Spotlighted Code Panel & Codebase Walkthroughs:**
  * Pseudocode mode (`focusLines`) or full source codebase explorer (`codePanelMode: "files"`) with file tabs, cross-file jump chips, hanging indents, and `.is-focus` line spotlighting.
  * Paired with either a **Facts Card** (key/value chips + assumption note) or a **Memory / State Table** (`.memory`).
* 🔗 **Multi-Chapter Course Merging (`/merge`) & Unified Schema:**
  * Drives every view from one `<script id="lesson-data" type="application/json">` contract.
  * Combines multiple generated lessons (and legacy `/build-d` files) into a unified course app with a collapsible chapter tree, `Ctrl K` / `Cmd K` search modal, global progress pill, and responsive cheatsheet cards.

---

## 🛠️ Core Workflow & Commands

| Command | Mode | Purpose |
| :--- | :--- | :--- |
| **`/details <topic or codebase>`** | **Course & Lesson Architect** | Designs the numbered chapter tree, step-by-step table (`Concept`, `Example`, `Rule`, `Caveat`, `Takeaway`), bespoke isometric scene plan, and code/facts mapping (plus an Inter-File Collaboration Map for codebases). |
| **`/build <topic, blueprint, or codebase>`** | **Single-File HTML Generator** | Generates a complete, self-contained HTML lesson following `references/design-system.md`, `references/isometric-svg-guide.md`, and `references/lesson-data-schema.md`. |
| **`/merge`** | **Multi-Chapter Course Bundler** | Extracts `<script id="lesson-data">` (and legacy `/build-d` data) from multiple lesson HTML files into one deduplicated multi-chapter course app with search, progress tracking, and cheatsheets. |
| **`/fix <changes>`** | **Targeted Upgrade or Bug Fix** | Upgrades or patches an existing lesson or course HTML file while preserving the Algo Lab tokens and `<script id="lesson-data">` contract. |

---

## 🚀 End-to-End Usage Example

### Step 1: Plan the Curriculum (`/details`)
```text
/details Big-O Notation, Sliding Window, and Rate Limiting
```

### Step 2: Generate an Interactive Lesson (`/build`)
```text
/build [Paste a lesson blueprint from Step 1, a topic, or source code files]
```

### Step 3: Merge Lessons into a Full Course (`/merge`)
```text
/merge [Provide your generated lesson HTML files]
```

### Step 4: Refine or Patch (`/fix`)
```text
/fix Add an Arabic step label adjustment and highlight the error path in Step 4
```

---

## 📦 Repository Structure

```text
Interactive-Sprint-Builder/
├── README.md                              # Documentation, commands, and setup guide
├── SKILL.md                               # Core Agent Skill definition and workflow rules
└── references/
    ├── design-system.md                   # Algo Lab tokens, 3-column & mobile breakpoints, RTL rules
    ├── isometric-svg-guide.md             # 4-layer isometric SVG primitives, animations, and gestures
    └── lesson-data-schema.md              # Unified JSON data contract for /build and /merge
```

---

## ⚡ Installation & Setup

### Option 1: Native Agent Skill (Antigravity / Gemini / Claude Code / Cursor)
1. Clone this repository into your skills directory:
   ```bash
   git clone https://github.com/Hazem-Soliman-dev/Interactive-Sprint-Builder.git
   ```
2. Trigger the skill anytime in chat using `/details`, `/build`, `/merge`, or `/fix`.

### Option 2: Custom Gems / Claude Projects / Custom GPTs
1. Create a new **Gem** (Gemini), **Project** (Claude), or **Custom GPT** (OpenAI).
2. Paste the contents of `SKILL.md` into the **System Instructions** field.
3. Attach all three files from `references/` (`design-system.md`, `isometric-svg-guide.md`, `lesson-data-schema.md`) under **Knowledge / Project Files**.

---

## 📄 License

Distributed under the **MIT License**. Free to use, modify, and share for learners, educators, and software engineers everywhere.
