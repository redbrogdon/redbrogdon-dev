# 11. Risograph Press Design System (Oxblood, Powder Sky & Ochre)

Date: 2026-12-19
Status: Accepted

## Context
While the initial **Monograph & Broadside** design system (ADR-001) established a clean literary foundation, the warm parchment + classical renaissance serif aesthetic felt overly restrained relative to the site's growing mix of witty technical essays, cut-paper character art (Bumpy, Spring, Stacks), interactive software specifications, and poetry. Additionally, the subtle WebGL Conway's Game of Life background shader added runtime overhead and visual noise behind reading surfaces without contributing to editorial clarity.

After exploring multiple design directions, risograph/indie-press riffs, and 10 color palettes, we selected a tactile **Risograph Press** aesthetic built on a dual-mode **Oxblood, Powder Sky & Ochre** ink palette paired with bold geometric slab-serif headings and crisp humanist sans-serif body prose.

## Decision
We supersede ADR-001 with the **Risograph Press (Oxblood, Powder Sky & Ochre)** design system in `public/static/css/main.css`:

1. **Self-Hosted Open-Source Typography (Zero CDNs)**:
   - **Display & Headings**: `Arvo` (400/700 normal & italic, SIL OFL 1.1) hosted under `public/static/webfonts/arvo-*.woff2`.
   - **Body Prose**: `Plus Jakarta Sans` (variable 400–700 normal & italic, SIL OFL 1.1) hosted under `public/static/webfonts/plus-jakarta-sans-*.woff2`.
   - **Poetry Titles & Verse**: `EB Garamond` (variable 400–700 normal & italic, SIL OFL 1.1) retained under `public/static/webfonts/eb-garamond-*.woff2` exclusively for poem headings and verse (`.poem-page-container h1`, `.poem-title`, `.poem-content`).
   - **Code, Navigation & Metadata**: `JetBrains Mono` (variable 400–700, SIL OFL 1.1) retained under `public/static/webfonts/jetbrains-mono-normal.woff2`.
   - Updated `<link rel="preload">` tags across all HTML pages (with `eb-garamond-*.woff2` preloaded on individual poem pages) and credits in `public/humans.txt`.
2. **Oxblood, Powder Sky & Ochre Dual Palette**:
   - **Light Mode**: Neutral bright white stock (`#fafafa`), pure white cards (`#ffffff`), neutral code surface (`#f4f4f5`), deep oxblood ink & 2px borders (`#33121c`), neutral muted metadata (`#605c60`), crimson wine editorial links (`#9e1b3b`, accessible burnished ochre hover `#a6690c`), powder-sky card/media shadows (`--hl: #8ecae6` with `--hl-ink: #132533`), bold chartreuse yellow-green nav and heading highlights (`--hl-2: #c2e434` with `--hl-2-ink: #1b2408`), and golden ochre secondary shadows (`#d99316`).
   - **Dark Mode**: Deep neutral charcoal (`#141416`), elevated charcoal cards (`#1e1e22`), neutral code surface (`#27272c`), crisp neutral white ink (`#f4f4f5`), luminous powder-sky borders & shadows (`--hl: #7cc6e8` with `--hl-ink: #151c24`), bold chartreuse yellow-green nav and heading highlights (`--hl-2: #bce032` with `--hl-2-ink: #172006`), coral-crimson links (`#e86a7c`), and warm gold hover/callout shadows (`#f0b849`).
   - Syntax highlighting tokens (`--tok-*`) are defined as semantic CSS custom properties aligned with the dual palette.
3. **Tactile Print Grammar & Broadside Layout**:
   - Preserves the proven 2-column sticky sidebar layout (`.broadside-layout`, `280px 1fr`, `max-width: 1060px`) and mandatory `scrollbar-gutter: stable;` anti-jitter rule.
   - Adds `2px solid var(--border)` frames with hard offset drop shadows (`5px 5px 0 var(--hl)` on entry cards, media, and the tilted `-2.5deg` avatar; `5px 5px 0 var(--spark)` on `.agent-prompt-box` and callouts).
   - Uses solid `--hl-2` chartreuse yellow-green highlighter fills with `--hl-2-ink` dark text for `.sidebar-nav a.active`, section index headers (`.section-header h2`), and homepage headers (`.lead-bio h4`), reserving Powder Sky (`--hl`) for structural offset shadows and dark-mode frames.
   - Sidebar navigation and social links intentionally render in dark ink (`var(--text)` at ~80% opacity) rather than `--link` crimson, keeping the navigation column calm and legible. On viewports `<= 860px`, `.sidebar-links` stacks into two accessible rows (`>= 44×44px` touch targets): the 5 page links on top and the 6 icon-backed social/CV/RSS links as `44×44px` Risograph-bordered icon tiles below.
4. **Removal of Conway's Game of Life Background**:
   - Deleted `public/static/js/game-of-life.js`, removed `#game-of-life-canvas` styles, and stripped all `<script defer src="/static/js/game-of-life.js">` tags from every HTML page to leave a crisp, distraction-free paper backdrop and zero background WebGL GPU usage.

## Consequences
- **Positive**: Distinct, tactile indie-press identity that unifies poetry, specs, technical essays, and cut-paper site visuals; identical cross-platform font rendering via self-hosted SIL OFL webfonts (~100 KB total WOFF2); faster page loads and zero idle GPU/CPU usage after removing the WebGL background shader; high WCAG contrast across both Light and Dark modes.
- **Negative**: Local font files (`arvo-*.woff2`, `plus-jakarta-sans-*.woff2`, `eb-garamond-*.woff2`) must be maintained in `public/static/webfonts/`; social preview card (`og-card.png`) remains on the earlier dark motif until intentionally refreshed.
