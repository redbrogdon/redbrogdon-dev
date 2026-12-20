# System Architecture & Principles: redbrogdon.dev

This document defines the architectural standards, design specifications, and content workflows for **redbrogdon.dev**. All contributions, refactors, and automated agent workflows must conform to these principles.

---

## 1. Core Principles

1. **Static & Self-Contained (Zero External CDNs)**
   - The site is pure static HTML/CSS/JS deployed via Firebase Hosting.
   - All assets—including webfonts (Arvo, Plus Jakarta Sans, EB Garamond, JetBrains Mono), icons (FontAwesome solid and brands), stylesheets, and scripts (Prism.js)—must be self-hosted locally under `public/static/`.
   - Never link to external CDNs (e.g., cdnjs, unpkg, Google Fonts).

2. **Mandatory Content Synchronization**
    - Whenever any new content (blog post, spec, poem, talk, podcast, or appearance) is added to the site:
      1. Create or update the content page or entry with `<link rel="canonical" href="...">`.
      2. For blog posts, include `article:published_time`, `article:modified_time`, `article:author`, and `BlogPosting` JSON-LD schema; for specs, include `TechArticle` JSON-LD schema.
      3. Update the corresponding section index (`public/blog/index.html`, `public/media/index.html`, or `public/specs/index.html`).
      4. Prepend a new `<item>` entry to the RSS feed (`public/feed.xml`). Specs prepend `Spec: ` to the title.
      5. Add or update the canonical `<url>` entry in the sitemap (`public/sitemap.xml`) including `<lastmod>`.
    - **Chronological Rule**: Both section indexes and the RSS feed must strictly maintain **descending chronological order** (newest content first).

3. **Layout Stability (Zero Jitter)**
   - Centered layouts (`margin: 0 auto`) shift horizontally when navigating between short pages without scrollbars (e.g., Home, Poetry, Specs) and long pages with scrollbars (e.g., Blog, Media).
   - `scrollbar-gutter: stable;` must be maintained on `html` in `public/static/css/main.css` to guarantee identical viewport metrics across every page.

---

## 2. Design System: Risograph Press (Oxblood, Powder Sky & Ochre)

The visual identity blends indie risograph print craft with clean editorial legibility: warm tactile paper stock, 2px solid ink borders, hard offset drop shadows, powder-sky highlighter sweeps, and bold geometric slab-serif headings paired with humanist sans prose (see [ADR-011](decisions/011-risograph-press-design-system.md)).

### Typography
- **Display & Section Headings**: `Arvo` (400/700 normal & italic, fallback: `Georgia, serif`).
- **Body Prose**: `Plus Jakarta Sans` (variable 400–700 normal & italic, fallback: `system-ui, -apple-system, sans-serif`).
- **Poetry Titles & Verse**: `EB Garamond` (variable 400–700 normal & italic, `--font-poetry`, fallback: `Garamond, Georgia, serif`), giving poems a dedicated chapbook register on `/poetry/*.html`.
- **Code, Navigation, Labels, & Metadata**: `JetBrains Mono` (variable 400–700, fallback: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`).

### Dual Color Palette
Colors dynamically adjust via standard CSS custom properties and `@media (prefers-color-scheme: dark)`:

| Token | Light Mode | Dark Mode | Description |
| :--- | :--- | :--- | :--- |
| `--bg` | `#fafafa` | `#141416` | Neutral bright white paper / Deep neutral charcoal |
| `--surface` | `#ffffff` | `#1e1e22` | Pure white card / Elevated neutral charcoal card |
| `--code-bg` | `#f4f4f5` | `#27272c` | Neutral light / dark code block background |
| `--text` | `#33121c` | `#f4f4f5` | Deep oxblood ink / Crisp neutral white ink |
| `--muted` | `#605c60` | `#a1a1aa` | Neutral secondary labels, dates, metadata |
| `--border` | `#33121c` | `#7cc6e8` | Crisp 2px ink borders (oxblood / luminous sky) |
| `--link` | `#9e1b3b` | `#e86a7c` | Crimson wine / Coral-crimson inline links |
| `--link-hover` | `#a6690c` | `#f0b849` | Burnished ochre / Warm gold hover state |
| `--hl` | `#8ecae6` | `#7cc6e8` | Powder-sky highlighter sweeps & hard card shadows |
| `--hl-ink` | `#132533` | `#151c24` | High-contrast dark ink on `--hl` highlighter blocks |
| `--spark` | `#d99316` | `#f0b849` | Golden ochre secondary shadow (Agent Prompt / callout boxes) |

### Tactile Print Motifs & Page Layout
- **Broadside Grid**: `.broadside-layout` retains `max-width: 1060px; margin: 0 auto; display: grid; grid-template-columns: 280px 1fr; gap: 4.5rem;` over a clean flat paper backdrop (the previous WebGL Game of Life shader was removed).
- **Sticky Sidebar (280px)**: Anchors the tilted headshot avatar (`transform: rotate(-2.5deg); border: 2px solid var(--border); box-shadow: 5px 5px 0 var(--hl);`), `Arvo` site title, navigation links, and social links. Responsive breakpoints collapse the sidebar to a stacked header below `860px`.
- **Risograph Surface Grammar**: Entry cards (`.editorial-list li`), code blocks (`pre`), blog headers, and spec media use `2px solid var(--border)` with hard offset drop shadows (`5px 5px 0 var(--hl)` or `5px 5px 0 var(--spark)` on `.agent-prompt-box`).
- **Highlighter Accents**: Active sidebar navigation items (`.sidebar-nav a.active`) and homepage section headings (`.lead-bio h4`) render with solid `--hl` powder-sky highlighter fills and `--hl-ink` dark text.

### Navigation & Identity Links
The sidebar navigation and social links are uniform across all pages:
- **Navigation**: `Home` (`/`), `Blog` (`/blog/`), `Media` (`/media/`), `Specs` (`/specs/`), and `Poetry` (`/poetry/`). Inactive sidebar links and social links render in dark ink (`var(--text)` at ~80% opacity, never `--link` crimson), switching to `--link` on hover; active links display the `--hl` highlighter badge.
- **Social & Syndication Links**: GitHub, Bluesky, LinkedIn, X / Twitter, CV, and RSS feed (`<i class="fa-solid fa-rss"></i>`, `/feed.xml`).
- **CV Link**: Must use the document icon `<i class="fa-solid fa-file-lines"></i>` with label `"CV"`, linking to the official Google Drive document. Never use generic PDF paths or Google Drive brand icons.
- **Mobile Tap Targets (`<= 860px`)**: `.sidebar-links` stacks into two rows separated by a dashed hairline—the 5 page links above (`min-width: 44px; min-height: 44px`) and the 6 social/CV/RSS links below as `44×44px` Risograph-bordered icon tiles (`border: 1.5px solid var(--border); box-shadow: 3px 3px 0 var(--hl);`).

---

## 3. Code Blocks & Syntax Highlighting

1. **Zero-FOUC Execution**
   - Syntax highlighting uses a self-hosted Prism.js bundle (`public/static/js/prism.min.js`) supporting Python, JSON, Bash, and Markup.
   - The script must be included synchronously directly before `</body>` without `async` or `defer`. This ensures that code tokenization occurs synchronously before the browser\'s First Contentful Paint, eliminating any flash of unstyled code.
2. **Integrated Token Styling**
   - Token styles are embedded in `public/static/css/main.css`, loaded in `<head>`.
   - Token colors strictly follow the Risograph Press (Oxblood, Powder Sky & Ochre) palette via `--tok-*` custom properties (crimson/rose keywords, ochre/gold functions, teal/sky strings, violet/lavender numbers and booleans, muted oxblood-slate comments).
3. **Markup Convention**:
   - Wrap snippets in `<pre><code class="language-{lang}">...</code></pre>`.
   - ASCII trees and unstructured logs omit the language class to render as clean, neutral monospace text.

---

## 4. Media, Social Assets & Site Visuals

1. **Editorial Illustrations & Blog Header Images**
   - Created via `.agents/skills/generate-site-visuals/` in the **Literary Interface Curations** style (pochoir stencil and matte cut-paper collage on warm unbleached parchment `#fbf9f4` with delicate drop shadows and stippled gouache texture).
   - **Interactive Sizing Mandate:** Agents must always prompt the user for their preferred image size/aspect ratio (suggesting `16:9` / `1200×630` for headers, `3:2` for article figures, `1:1` for cards/avatars) rather than silently defaulting.
   - **10-Variant Batch Mandate:** Agents must never generate only a single image. Always generate a batch of **10 diverse conceptual variants** for user review and selection before committing the final asset.
   - **Canonical Character Trio:** Illustrative scenes feature the site's recurring non-human shape characters (see ADR-007):
     - **Bumpy (The Thinker & Observer):** Slate teal pear/gumdrop shape with surface bumps (no band-aids), round wire reading spectacles, and bare feet.
     - **Spring (The Catalyst & Energy):** Single contiguous column of terracotta paper coils, smooth domed head with eyes and smile, no metal embellishments, and bare feet.
     - **Stacks (The Curious Learner):** Three stacked stones (Blue top, Yellow middle, Red bottom), each with its own distinct eyes and mouth. Legs with bare feet on red bottom stone only; arms on yellow middle stone only.
   - **Blog Header Embedding (Inverted Contrast):**
     - On article pages, headers are rendered via `<picture>` using **inverted contrast**:
       - Light mode page displays the **dark** image banner.
       - Dark mode page (`media="(prefers-color-scheme: dark)"`) displays the **light** image banner.
     - The display size on the page is capped to `max-width: 600px; height: auto;` to preserve broadside proportions and keep the banner compact.
     - The `<picture>` element is wrapped in `<h1 class="article-title-image">` with descriptive `alt` text to serve as the document title without duplicating text.
2. **Social Cards (Open Graph / Twitter)**
   - Every page must specify `og:image`, `og:image:width: 1200`, `og:image:height: 630`, and `twitter:card: summary_large_image`.
   - General site pages point to `/static/images/og-card.png`.
   - Blog posts point to their tailored 1200×630 header card.
3. **Diagrams & Visual Schematics**
   - Architecture, flow, and pipeline diagrams are created as vector SVGs adhering to the **Risograph Press** palette using `.agents/skills/generate-site-visuals/scripts/generate_diagram.py` (see ADR-004, ADR-007, ADR-008, and ADR-011).
   - **Visual Anatomy:** High-contrast rectilinear grid (`rx="3"`), slab-serif titles (`Arvo` 22–24px), humanist sans node headers (`Plus Jakarta Sans`) with uppercase indicator pills and status beacons (`JetBrains Mono` 10–11px + `<circle r="4">`), and crisp connectors (`stroke-width: 1.5px`).
   - **Text-Wrapping Rule:** All multi-line prose in node cards must be authored across explicit stacked `<text>` lines with coordinated `y` coordinates to prevent bounding box overflows.
   - Dual variants must be generated: `<slug>-light.svg` (neutral white `#fafafa`, card `#ffffff`, oxblood ink `#33121c`, crimson `#9e1b3b`, powder sky `#8ecae6`, ochre `#d99316`) and `<slug>-dark.svg` (charcoal `#141416`, card `#1e1e22`, ivory `#f4f4f5`, coral-crimson `#e86a7c`, bright sky `#7cc6e8`, gold `#f0b849`).
   - Embed within `<figure>` using `<picture>` for dynamic theme switching:
     ```html
     <figure>
       <picture>
         <source srcset="/static/images/blog/<slug>-dark.svg" media="(prefers-color-scheme: dark)">
         <img src="/static/images/blog/<slug>-light.svg" alt="..." width="720" height="460">
       </picture>
       <figcaption>...</figcaption>
     </figure>
     ```
4. **Embedded Screenshots & Raster Media**
   - Stored as PNG under `public/static/images/blog/`.
   - Bounded with `max-width: 100%; border-radius: 6px; border: 1px solid var(--border);` inside `<figure>` with `<figcaption>`.

---

## 5. Software Specifications & Agent Distribution

Specifications are standardized software blueprints designed to be consumed directly by autonomous coding agents (Google Antigravity, Cursor, Claude Code, Gemini CLI) and human builders (see [ADR-010](decisions/010-specifications-content-category-and-distribution.md)).

1. **Directory & File Hierarchy**
   - Each spec lives in `public/specs/<slug>/`.
   - **`spec.md` (Mandatory Root):** The primary machine-readable specification document.
   - **Sub-resources & Media:** Auxiliary domain files (`domain/schema.md`, `domain/architecture.md`) live under `public/specs/<slug>/domain/`, while spec images and diagrams live under `public/static/images/specs/<slug>/` (matching `public/static/images/blog/`). Link both from `spec.md` using relative paths so an agent can traverse the full document graph starting at `spec.md`.
2. **Serving & CORS Rules**
   - Configured in `firebase.json` under `**/*.md`:
     - `Content-Type: text/markdown; charset=utf-8`
     - `Access-Control-Allow-Origin: *`
     - Allows direct `curl` and client-side agent fetch operations without CORS failures.
3. **Human-Readable Presentation Page (`index.html`)**
   - Built with the Broadside 2-column layout, Arvo headings, and Plus Jakarta Sans prose.
   - **Hero Media:** Screenshot or demo video of Andrew's reference implementation inside `<figure class="spec-hero-media">` with `<figcaption>`.
   - **Agent Prompt Box:** Styled callout (`.agent-prompt-box`) with copy-ready prompt instructions pointing an agent to `https://redbrogdon.dev/specs/<slug>/spec.md`.
   - **Executive Overview & Problem Statement:** Contextual background and design goals.
4. **Syndication & Feed Formatting**
   - RSS channel title: `Andrew Brogdon · Blog, Media, and Specs`.
   - Spec feed items strictly prefix the title with `Spec: ` (e.g. `<title>Spec: [Project Name]</title>`) and link to the human-readable landing page (`https://redbrogdon.dev/specs/<slug>/`).

---

## 6. SEO, Structured Data & Analytics

1. **Canonical URLs**
   - Every valid page must declare `<link rel="canonical" href="https://redbrogdon.dev/...">` in `<head>`.
   - The 404 page omits a canonical link and includes `<meta name="robots" content="noindex, nofollow">`.
2. **Schema.org Structured Data (JSON-LD)**
   - Homepage (`/`): `WebSite` and `Person` schema with `sameAs` entity links.
   - Section Indexes (`/blog/`, `/media/`, `/specs/`, `/poetry/`): `CollectionPage` schema with author attribution.
   - Blog Posts (`/blog/*.html`): `BlogPosting` schema with headline, dates, author, and featured image.
   - Specifications (`/specs/<slug>/index.html`): `TechArticle` schema with name, description, author, and datePublished.
   - Poems (`/poetry/*.html`): `CreativeWork` schema with title, author, and description.
3. **Article Open Graph Tags**
   - Blog posts must specify `article:published_time`, `article:modified_time`, and `article:author`.
4. **Google Analytics (GA4)**
   - `G-K7H22E9BGS` must be included asynchronously in `<head>` on all pages (including the 404 error page and redirect dispatcher).
5. **Shortlinks & Analytics Redirects (`/go/*`)**
   - Inbound shortlinks (`https://redbrogdon.dev/go/<slug>`) route to `public/go/index.html` via a wildcard rewrite in `firebase.json` (`"source": "/go/**", "destination": "/go/index.html"`).
   - To track shortlink usage in GA4 without server-side compute, the client-side dispatcher fires a `share_link_redirect` event via beacon transport and invokes `window.location.replace()` upon `event_callback` (backed by a 300ms safety timeout).
   - Unrecognized slugs or root `/go/` requests immediately redirect to `/404.html`.
   - Shortlinks are registered declaratively in `public/go/index.html` (see [ADR-009](decisions/009-client-side-analytics-redirect-dispatcher.md)).

---

## 7. Background Automation (Sidecars)

Background automation runs via Google Antigravity managed sidecars:
- Located under `.agents/sidecars/` (e.g. `blog-watcher`).
- **Multi-Source Coverage**:
  - **Blog Articles**: Monitors `blog.flutter.dev` and `dart.dev/blog` for articles authored by Andrew Brogdon, updating `public/blog/index.html` and `public/feed.xml`.
  - **YouTube Media**: Monitors the official Flutter YouTube channel (`@flutterdev`) by merging both the Atom RSS feed (latest 15 uploads) and `@flutterdev/videos` (`ytInitialData`, latest 30 long-form videos so Shorts bursts cannot hide talks), pre-filtering for Andrew Brogdon / Andrew mentions, verifying attribution via Gemini, and updating `public/media/index.html`, `public/feed.xml`, and `public/sitemap.xml`.
- **Architectural Division**:
  - **Deterministic Plumbing**: Python scripts handle feed fetching, fallback HTML scraping, diff checking, branch name validation (`bot/blog-*` and `bot/media-*` <= 25 chars), git commits, rotating logs (`watcher.log`), and GitHub App RS256 JWT minting.
  - **Agentic Synthesis**: Gemini (`gemini-3.8-flash`) synthesizes tailored title refinements, 1-2 sentence editorial summaries in the monograph voice, and pull request descriptions.
- **Safety**: Sidecars must run on scheduled cron intervals (`0 */6 * * *`) via `"builtin": "schedule"` in `sidecar.json`, avoiding persistent daemon memory overhead.
