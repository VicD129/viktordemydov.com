# CLAUDE.md — AI Assistant Guide for viktordemydov.com

This document describes the codebase structure, development workflows, and conventions for AI assistants working on this project.

---

## Project Overview

**viktordemydov.com** is a personal portfolio static website for Viktor Demydov, a Senior Product Designer & Design Engineer. It is built with [Eleventy (11ty)](https://www.11ty.dev/) v3.1.8.

- **Type:** Static site generator (no backend, no database)
- **URL:** https://viktordemydov.com
- **GitHub:** https://github.com/VicD129/viktordemydov.com
- **License:** MIT

---

## Tech Stack

| Layer | Technology |
|---|---|
| Static Site Generator | Eleventy (11ty) v3.1.8 |
| Templating | Liquid (default), Nunjucks also supported |
| Styling | Plain CSS (no preprocessor) |
| Fonts | DM Sans (self-hosted WOFF2) |
| Images | WebP or AVIF |
| PWA | Web App Manifest only (no service worker — `sw.js` is a self-destruct kill switch) |
| SEO | JSON-LD structured data, Open Graph, Twitter Card |
| JavaScript | Inline IIFE only (starfield background in `layout.html`) |

---

## Repository Structure

```
viktordemydov.com/
├── index.html                  # Home page (front matter + content)
├── 404.html                    # Custom error page
├── eleventy.config.mjs         # Eleventy build configuration
├── package.json                # npm scripts and single dependency
├── manifest.json               # PWA manifest
├── sw.js                       # Self-destruct service worker (NOT registered — kill switch only)
├── robots.txt                  # SEO directives
├── _headers                    # Cloudflare Pages security headers (HSTS, CSP, etc.) — see Security headers
├── sitemap.liquid              # Sitemap template — /sitemap.xml is generated every build
│
├── _data/
│   └── assets.js               # Global data — cssVersion (style.css mtime) for cache-busting
│
├── _includes/
│   ├── layout.html             # Master layout — all pages inherit this
│   ├── icon-arrow-up-right.html # Shared SVG partials — use via {% include %}
│   ├── icon-arrow-right.html
│   ├── icon-arrow-left.html
│   └── icon-download.html      # download glyph — used by the hero "Download CV" button
│
├── css/
│   └── style.css               # All styles (single file, no preprocessor)
│
├── fonts/                      # Self-hosted DM Sans WOFF2 files
│   ├── DMSans-ExtraLight.woff2 # weight 200
│   ├── DMSans-Regular.woff2    # weight 400
│   ├── DMSans-Medium.woff2     # weight 500
│   └── DMSans-SemiBold.woff2   # weight 600
│
├── img/                        # All images in WebP or AVIF format
│
├── projects/                   # One .html file per portfolio project
│   ├── clockworx-comeback.html
│   ├── clockworx.html
│   ├── mvr.html                # "Motor Vehicle Services" project — the mvr slug/file/--mvr-color/.mvr-bg keep the legacy abbreviation (orig. "Motor Vehicle Registration"); don't rename them (URL/SEO stability). The internal "Motor Vehicle Registration" sub-service in the page log is a distinct service name — leave it.
│   ├── myabiportal.html
│   └── tourhunter.html
│
├── cv/                         # Résumé PDF source (excluded from build via .eleventyignore)
│   └── cv.html                 # rendered to /Viktor-Demydov-CV.pdf via `npm run build:cv`
│
├── Viktor-Demydov-CV.pdf       # Built résumé — served at the site root (hero "Download CV")
│
└── _site/                      # BUILD OUTPUT — auto-generated, never edit manually
```

---

## Development Workflow

### Prerequisites

- Node.js (any recent LTS version)
- npm

### Install Dependencies

```bash
npm install
```

### Common Commands

| Command | Description |
|---|---|
| `npm start` | Start dev server with live reload |
| `npm run serve` | Same as start |
| `npm run watch` | Watch for changes, rebuild without serving |
| `npm run build` | One-time production build into `_site/` |
| `npm run debug` | Verbose debug mode (`DEBUG=* eleventy`) |
| `npm run build:cv` | Render `cv/cv.html` → `Viktor-Demydov-CV.pdf` via headless Chrome (see [CV / Résumé PDF](#cv--résumé-pdf)) |

### Development Server

`npm start` launches a local server (default: `http://localhost:8080`) with live reload. Changes to `css/` trigger automatic reload via Eleventy's watch targets.

---

## Eleventy Configuration (`eleventy.config.mjs`)

Key settings:

- **Input:** `.` (repo root)
- **Output:** `_site/`
- **Includes:** `_includes/`
- **Template formats:** `html`, `md`, `njk`, `liquid`
- **Default HTML engine:** Liquid
- **Pass-through copies:** `fonts/`, `css/`, `img/`, `vid/`, `manifest.json`, `sw.js`, `robots.txt`, `_headers`, `*.png`, `*.ico`, `*.xml`, `*.pdf` (`vid/` serves inline demo videos like the Clockworx Focus extension clip; `*.pdf` serves the root-level `Viktor-Demydov-CV.pdf`)
- **Watch targets:** `css/` (triggers live reload)
- **Custom filter:** `fileMtime` — returns a template's source mtime as `YYYY-MM-DD`; used by `sitemap.liquid` for `<lastmod>`
- **`.eleventyignore`:** excludes `CLAUDE.md`, `README.md`, `docs/`, `cv/`, and the agent-skill install artifacts (`.agents/`, `skills-lock.json` — created by `npx skills add`; without the ignore Eleventy publishes `/.agents/skills/*/SKILL/` as a page) from the build so internal docs and the CV source are neither published as routes nor leaked into the generated sitemap
- **Sitemap:** `/sitemap.xml` is generated from `sitemap.liquid` (loops `collections.all`) on every build — never hand-edit it

---

## Adding Pages

### New Portfolio Project

1. Create `projects/your-project-name.html` with YAML front matter:

```html
---
title: "Project Title | Viktor Demydov"
description: "Short page description for SEO."
layout: layout.html
---

<!-- page content here -->
```

2. Add a project card to `index.html` in the "Top Projects" section — insert it as a direct child of `div.projects-grid`, **before** the LinkedIn CTA card (last item). Use the icon partials (`{% include "icon-arrow-right.html" %}`) — do not paste raw SVG.
3. Add a brand color variable to `css/style.css` if needed (see Color Conventions below).

The sitemap needs no manual update — `sitemap.liquid` regenerates `/sitemap.xml`
from `collections.all` on every build.

---

## CSS Conventions

**Single file:** All styles live in `css/style.css`. Do not create additional CSS files.

### CSS Custom Properties

Defined at `:root` — always use variables, never hardcode values:

```css
/* spacing — 8-point grid */
--space-1:  0.25rem; /*   4px */
--space-2:  0.5rem;  /*   8px */
--space-3:  1rem;    /*  16px */
--space-4:  1.5rem;  /*  24px */
--space-5:  2rem;    /*  32px */
--space-6:  3rem;    /*  48px */
--space-7:  5rem;    /*  80px */
--space-8:  10rem;   /* 160px */
--space-9:  12rem;   /* 192px */
--space-10: 15rem;   /* 240px — used for inter-section gaps on the home page */

/* brand colors */
--brand-color: #E8A820;         /* site-wide brand yellow (mirror in cv/cv.html --brand + --rule) */

/* project accent colors */
--pegasus-color: #9b3831;       /* Clockworx accent (class: pegasus-bg) */
--abi-color: #f26d1f;
--mvr-color: #f6de41;
--tourhunter-color: #5095e8;

/* theme (dark-mode only) */
--bg-color: #0d0d0d;            /* page background */
--bg-overlay: rgba(13,13,13,0.85); /* translucent dark surface — shared by the fixed nav and the non-glass OUTCOMES statement blocks */
--text-color: #e9e9e9;          /* body text */
--link-color: #e9e9e9;
--link-hover-color: #242424;
--status-color: #4ade80;        /* "Open to work" green */
--text-secondary: #868e96;      /* muted text — ticker dot separators, .text-secondary util (~5.9:1 on --bg-color — AA for small text; was #6c757d at 4.1:1) */
--glass-solid: #1b1b1b;         /* opaque .bg-glass stand-in under prefers-reduced-transparency */

/* corner radius */
--radius-pill: 50rem;           /* fully rounded capsule — buttons (.btn/.hero-cv) */
--radius-lg: 1.25rem;           /* 20px — iOS-style soft corners for cards, glass panels, chat bubbles */

/* layout */
--content-wide: 1200px;         /* wide cap for the .section-wide popout helper (see Layout below) */

/* motion (see Motion & interaction feedback below) */
--ease-out: cubic-bezier(0.22, 1, 0.36, 1); /* critically-damped feel — no overshoot */
--duration-press: 100ms;        /* :active dip */
--duration-hover: 200ms;        /* hover/focus fills, arrow nudges */
--press-scale: 0.97;            /* buttons */
--press-scale-lg: 0.99;         /* cards */
```

### Spacing

Use the **8-point grid system**. Spacing values must be multiples of 8px. Use CSS custom property variables (e.g., `var(--space-3)`) rather than arbitrary pixel values.

### Theming

- **Dark mode only.** The site renders a single dark palette regardless of OS preference. Use the named theme variables — `--bg-color` (`#0d0d0d`), `--text-color` (`#e9e9e9`), `--link-color`, `--link-hover-color`, `--status-color`, `--text-secondary` — rather than hardcoding hex values. They live in `:root` in `css/style.css`.
- Do **not** add `@media (prefers-color-scheme: ...)` blocks or a light theme — light mode was intentionally removed. Use the `:root` theme variables for all colors.

### Corner radius

Two radius tokens drive all rounding — never hardcode a `border-radius`:

- **`--radius-pill` (`50rem`)** — fully rounded capsule. Used by the shared button
  rule (`.btn, .hero-cv`). The nav links are **not** pills — they read as
  plain text (no hover chip; see Site nav below). The skills ticker is **not** a pill
  either — its glass strip is squared and edge-faded (see Skills ticker below).
- **`--radius-lg` (`1.25rem` / 20px)** — iOS-style soft corners. Used by `.card`
  (with `overflow: hidden` so the flush top image clips to the shape), the padded
  project glass panels (`.bg-glass.p-4`), and `.chat-bubble`. `.chat-avatar` is a full
  circle (`border-radius: 50%`).

The global `a:hover`/`a:focus-visible` keeps its own small `0.125rem` brand-yellow fill chip — the
nav links override it to plain brand-yellow text (no fill, no radius). Don't pill-round
inline content images.

### Class Naming

BEM-like naming convention:

```
card               → block
card-body          → element
card-title         → element
card--featured     → modifier (when needed)
```

Utility classes follow a short-hand pattern: `mb-*` (margin-bottom), `mt-*`, `ms-*`, `p-*`.

### Class inventory

A quick map of the class families in `style.css` so existing classes get reused instead
of reinvented (not an exhaustive per-rule reference — read the file for specifics):

- **Typography:** `.display-1`, `.display-hero`, `.section-label`, `.fw-bold` (the single weight-600 helper — `.fw-semibold`/`.text-bold`/`.font-weight-bold` aliases were removed; markup uses `.fw-bold`) / `.fw-medium` / `.fw-normal` / `.fw-extralight`, `.text-center` / `.text-right` / `.text-italic` / `.text-secondary`, `.small`
- **Layout:** `.container-fluid`, `.row`, `.col` / `.col-sm-6` / `.col-md-6` / `.col-md-12`, `.content`, `.footer`, `.section-wide` (the **only** width-popout helper — lets one block break out of the 900px reading column up to `--content-wide` (1200px), capped at `94vw` and auto-centered via a negative `margin-left`; `width: max(100%, min(var(--content-wide), 94vw))` means it is never narrower than its column, so it collapses to a normal in-column block on narrow screens (the `max(100%, …)` also stops the `94vw` from forcing a 1–7px horizontal scroll inside the `1fr` `.content` track under 768px). Relies on no ancestor — `.content`/`.work`/`.work-item` — clipping overflow; used on the OVERVIEW screenshot panel of every project page and on the home "Top Projects" heading + grid wrapper)
- **Media:** `.img-fluid` (`max-width:100%; height:auto` — responsive images), `.work-video` (inline `<video>` demo clip inside a project-log panel — block, centered with `--space-3` top/bottom gaps (`margin: var(--space-3) auto`), `width:100%; max-width:360px; height:auto`, `--radius-lg` corners; sized so a portrait screen-capture doesn't tower over the text. Used on `clockworx-comeback.html` for the `/vid/clockworx-focus.mp4` Chrome-extension clip. The `<video>` carries intrinsic `width`/`height` attrs for CLS and `preload="metadata"` to **lazy-load** — only metadata/the poster frame loads until the user hits play; no `loading="lazy"` (not a `<video>` attribute) and no autoplay/JS. Videos live in `vid/` (Eleventy passthrough — see Eleventy Configuration) in **MP4** (`video/mp4`), the lone non-image media format on the site.)
- **Spacing utilities:** a **sparse** subset of `.mb-*` / `.mt-*` (only the steps actually used — e.g. `.mb-5`, `.mb-6`, `.mt-7`, `.mt-9`, `.p-0` were dropped as unused; `.mb-5` went when the spacing refactor centralized project-page rhythm in CSS), plus `.ms-3`, `.p-3`, `.p-4`, `.px-4`, `.pr-4` — all map to the `--space-*` scale by index (e.g. `.mt-6` = `--space-6`). (`.p-4` = `--space-4` (24px) is the roomier padding for the project-page reading panels — see Project-page vertical rhythm below.)
- **Project-page vertical rhythm (CSS-owned, not inline utilities):** the cadence down a project page is centralized in `style.css`, **not** hand-placed as per-page `mt-*` utilities (which had drifted into three different section gaps). Two rules scoped to `.work-item` drive it: `.work-item h2.section-label { margin-top: var(--space-7); margin-bottom: var(--space-4) }` — every major section label (OUTCOMES / WHAT'S BEEN DONE / RECOMMENDATIONS) sits a uniform **80px** below the previous section and **24px** above its own content (fixing the old inverted proximity where a label hugged the *previous* section); `.work-item h3.section-label { margin-top: var(--space-4) }` — the "Year ####" subheadings sit **24px** down and keep their default 8px to their panel. The hierarchy is **80 ≫ 24 (label→content) ≫ 8 (lines)**. Scoped to `.work-item`, so home-page headings are untouched. **Do not** re-add `mt-5`/`mt-6` on the `h2.section-label`s or `mt-3` on the `h3` year labels — the markup carries none; only the heading-less stacked panels (clockworx "sneak peek", tourhunter's two image panels) keep an explicit `mt-6` for the gap between two consecutive panels with no heading between them. The final closing "Back" `<h3 class="text-center mt-6">` is **not** a `.section-label` and keeps its inline `mt-6`. Relatedly, `.work-item .row { row-gap: var(--space-4) }` supplies the **vertical** gap when a project `.row`'s `.col-md-6` cards stack full-width below 768px (the myabiportal stat cards, the clockworx before/after images) — it replaced the stat cards' old per-col `.mb-5`, which in a flex row stacked on top of the section margin below and bloated the row→OUTCOMES gap to ~128px; on desktop the row is a single flex line so `row-gap` is inert and the horizontal gutters stay owned by the col padding.
- **Sections:** `.work`, `.work-item`, `.work-header`, `.contacts`, `.work-meta` (the project-page metadata block — Role/Skills/Period/Contractor/Website — inside `.work-header`. Authored as `<div class="bg-overlay p-3 work-meta">` so it reads as a solid dark `.bg-overlay` card. `.work-meta` left-aligns it (overriding `.work-header`'s centered default), makes each `<p>` a `display:flex` label/value row, and gives the `.text-secondary` label span a fixed `flex: 0 0 6rem` column — `6rem` fits the longest label, "Contractor:" — so every value starts at the same x and long values hang-indent under the value column; it also resets the `margin-left` the broader `.work-header span` rule would add. No `mb-5` on the inner rows — `.work-header`'s own `margin-bottom` spaces the card from the next section.)
- **Site nav:** `.site-nav` (fixed bar), `.site-nav__inner` (constrained inner row), `.site-nav__left` (left flex group: the home link, plus the availability badge on project pages — see below), `.site-nav__home` (text-only brand link — "Viktor Demydov", `color: var(--text-color)`, no padding), `.site-nav__brand`, `.site-nav__links` (right-side icon group), `.site-nav__icon-link` (icon-only nav link, `color: var(--text-color)`). The home + icon links read as plain text: white by default, and on hover they override the global `a:hover` to brand-yellow text with no background fill and no chip radius (no btn-like padding). There is **no** avatar image in the nav (and no `@media (max-width: 575px)` brand-hiding rule) — the brand text shows at every breakpoint. **Availability badge (currently hidden):** `.site-nav__status` (the green "● Open to work" badge — `inline-flex`, `0.85rem`, `color: var(--status-color)`, mirroring the hero's `.hero-status`) holds a `.site-nav__status-dot` (an 8px `var(--space-2)` green circle) + the plain text "Open to work" (**no** "(Remote)" suffix — the parenthetical is only on the home hero's `.hero-status`). It is rendered in `layout.html` **only on project pages** (`{% if page.url contains "/projects/" %}`), where the hero — which carries this badge elsewhere — is hidden (see Project Page Structure / Layout Template). **Both availability badges (this and the hero `.hero-status`) are currently hidden** — wrapped in `{% comment %} … {% endcomment %}` in `layout.html` while Viktor is not open to work (Liquid comments, so nothing ships in the built HTML; the CSS rules and `--status-color` stay for one-step restoration — just remove the wrappers). Under the existing `@media (max-width: 575px)` block the nav's horizontal padding trims to `var(--space-3)` so the one-row nav (`Viktor Demydov · ● Open to work · [in][gh]`) fits small phones.
- **Buttons:** `.btn` and `.hero-cv` share **one** rule (`inline-flex`, `gap: var(--space-2)`, `--radius-pill`, brand-yellow `:hover/:focus-visible` fill, `:active` press dip). **Pair with `.bg-glass`** in markup for the surface. Reused by the hero "Download CV" button, the project page bottom "Back" link (`.btn.bg-glass` wrapping the `icon-arrow-left` partial + "Back" text), and the footer "Follow me" links (`.btn.bg-glass` with the `icon-linkedin`/`icon-github` brand glyph before the label + the `icon-arrow-up-right` after). Don't re-add a standalone `.hero-cv` block — edit the shared rule. **Icon-only round variant:** `.btn-icon` sizes the pill into a fixed `calc(var(--space-5) + var(--space-2))` (40px) square so a single glyph with **no text** reads as a circle (`--radius-pill`), `font-size: 1.25rem`, `padding: 0`. The 40px height matches the natural height of the text `.btn` so both back affordances line up. Used by the **project-page top-left back link** — `<a class="btn btn-icon bg-glass work-back" aria-label="Back to home">` (icon-only, so it carries an `aria-label`) placed as the first child of `.work-item`, before `.work-header`. `.work-back` makes it block-level `display: flex` (overriding `.btn`'s inline-flex) so it owns its own row at the top-left, with `margin-bottom: var(--space-4)` down to the centered header. Every project page thus has **two** back affordances: this top-left icon button and the original text "Back" button after the content. **No arrow nudge inside `.btn-icon`:** `.btn-icon:hover .bi, .btn-icon:focus-visible .bi { transform: none }` keeps the glyph optically centered in the fixed circle (the global `a:hover .bi-arrow-left` nudge pushed it off-center against the yellow fill); the hover feedback there is the eased fill + `:active` dip. The directional nudge stays on text buttons, where the arrow has room to move.
- **Hero:** the whole `<header class="header">` block (subtitle + `.hero-status` + skills ticker + Download CV) renders on **every page except project pages** — in `layout.html` it is wrapped in `{% unless page.url contains "/projects/" %}` (project pages lead with their own `.work-header` instead and surface availability via the nav `.site-nav__status` badge). `.hero-status` — "Open to work (Remote)" badge below the hero subtitle (color `var(--status-color)`) — **currently hidden** via a `{% comment %}` wrapper in `layout.html` (see the availability-badge note under Site nav above); `.hero-cv` — the "Download CV" button below it (see Buttons above).
- **Skills ticker:** an animated scrolling single-line marquee in the **hero** (in `layout.html`, between the `.hero-status` badge and the `.hero-cv` button, so it shows on **every page except project pages** — the hero block is hidden on `/projects/*`). Markup nests three elements: `.skills-ticker.bg-glass` (the glass strip — **squared, not pilled**; owns the left/right edge-fade `mask-image` so the panel's fill, blur **and** border dissolve at the ends, no hard side borders/corners) > `.skills-viewport` (clips the scrolling overflow) > `.skills-track` (the flex track that scrolls). `.skill` is now **plain text** (no pill surface); skills are joined by a muted `·` dot via `.skill::after` (`content: "\00B7"`, color `var(--text-secondary)`) — the dot also bridges the loop seam, and `.skill:last-child::after { content: none }` drops the trailing dot. The skill list is a single Liquid `{% assign skills = "…" | split: "," %}` array in `layout.html`, looped **twice** into the track (the second copy `aria-hidden="true"`) so the `skills-scroll` keyframe can translate `-50%` for a seamless loop. **`.bg-glass` is now safe here** (unlike the old per-pill design): one **static** glass panel = a single `backdrop-filter` blur, not ~36 moving ones, so the starfield no longer re-blurs every frame. Pauses on hover; under `prefers-reduced-motion` the duplicate pills hide, the mask/overflow reset, the track becomes a static centered wrap, and a `:has(+ .skill[aria-hidden="true"])::after { content: none }` rule suppresses the now-dangling trailing dot. Scroll speed = the `40s` duration on `.skills-track`. The strip caps at `max-width: 900px` (the layout width — matching `.content` and `.site-nav__inner`), centered via `margin: … auto`. Keep the list in sync with the CV skills in `cv/cv.html` (see the CV section). (Remote availability was signalled by the hero `.hero-status` badge — "Open to work (Remote)" — currently hidden; see the availability-badge note under Site nav.)
- **Chat recommendations:** `.chat-thread`, `.chat-sender`, `.chat-avatar` (full circle, `border-radius: 50%`), `.chat-sender-info` / `.chat-sender-name` / `.chat-sender-role`, `.chat-bubble` (`--radius-lg` soft corners; pair with `.bg-glass` for the surface — see below). `.chat-sender` carries `margin-top: var(--space-4)` so stacked recommender blocks (a page can have several `.chat-thread`s) stay separated — but the **first** thread after the RECOMMENDATIONS label zeroes that via `.section-label + .chat-thread > .chat-sender:first-child { margin-top: 0 }`: the thread is a flex column (margins don't collapse into the label), so without this the label→first-bubble gap would double past the standard `--space-4`.
- **Card brand modifiers:** `.abi-bg`, `.pegasus-bg`, `.mvr-bg`, `.tourhunter-bg`, `.brand-bg`
- **Project tags:** `.project-tags` (flex/wrap row) > `.tag` (muted quick-scan labels — three per project: Domain · Audience · Type). Plain dot-separated text reusing the `.skill` pattern (`.tag::after` is a `·` in `var(--text-secondary)`; `.tag:last-child::after { content: none }`) — **not** pills, no JS. Authored inline on the 5 home-grid project cards (after `.card-title`) **and** on each project page (after the `<h1>` in `.work-header`). Not on the LinkedIn CTA or certification cards. Do **not** reuse the `.skill` class itself (it is white + carries ticker semantics). On **cards** the tags inherit the link's hover color (`.card a:hover .tag`) so they stay legible on the colored hover fill (white on dark-accent cards, dark on the light `mvr-bg`). On **project pages** the tags read as white labels (`.work-header .tag` sets `color: var(--text-color)` plus a `margin-left: 0` / `font-weight: 400` reset that neutralizes the broader `.work-header span` rule — `font-weight: 300; margin-left: var(--space-3)`, meant for the h1 accent + metadata label spans — which would otherwise leak a stray indent and extra-light weight onto the tags; the muted `·` dot separators stay, mirroring the skills ticker) rather than the muted grey used on cards, and the spacing is CSS-owned, not utility-class-owned: the work-header `<h1>` carries **no** `mb-5` — `.work-header h1` gives a tight `--space-2` gap to the tags and `.work-header .project-tags` (centered) carries the `--space-6` gap down to the next block (the distance the title's old `mb-5` used to provide).

### Project / Certification grid (`.projects-grid`)

`.projects-grid` is a CSS Grid class used on the home page for both the "Top Projects" cards and the "Latest Certifications" cards. It produces a two-column layout with equal horizontal and vertical gap (`var(--space-3)`), collapsing to a single full-width column below 576px.

- Use `.projects-grid` as the direct parent of `.card` elements — do **not** wrap cards in `col-sm-6` or any other column div.
- **Wide 3-up "Top Projects":** the projects `h2` + its `.container-fluid` are wrapped together in `<div class="section-wide">` (so heading and cards share one left edge and pop out to `--content-wide` 1200px, 94vw cap), and the grid carries the `.projects-grid--3up` modifier — 3 columns at `min-width: 1024px`, falling back to the base 2-up / 1-up below. The 6 cards (5 projects + LinkedIn CTA) read as two even rows; keep the count a multiple of 3 or revisit. The **certifications grid stays plain** `.projects-grid` (2-up, 900px column) — 2 cards would leave a hole in a 3-up row. `.card-desc` (role · date row) is `flex-wrap: wrap` + `column-gap: var(--space-2)` so the pair wraps cleanly in the narrower 3-up cards.
- The 6th card in the projects grid is the LinkedIn CTA. Its `.card-body` carries `.card-body--end` to pin the text to the card bottom. Copy: "Read my posts and see my 11+ years of experience on LinkedIn" — covers both the content angle (posts) and the recruiter-facing experience hook; the `aria-label` on the wrapping `<a>` mirrors the visible `.card-title` text exactly, so update both together if this copy changes.
- The certifications section follows the same structure: `h2` as a direct child of the page's `div.work` wrapper, then `div.container-fluid > div.projects-grid > cards`.

### `.card-body--end` modifier

Pins a `.card-body`'s content to the bottom by overriding `justify-content` to `flex-end`. Works because `.card-body` sets `display: flex; flex-direction: column`. The rule must appear **after** `.card-body` in `style.css` — it relies on source order, not extra specificity.

### Fixed nav and scroll offsets

`body { padding-top: var(--space-7) }` (80px) reserves space for the fixed `.site-nav` bar on every page. Do not remove it.

**Project-page lead-in spacing.** The shared `.content` (`margin-top: var(--space-7)`) and `.work-item` (`margin-top: var(--space-6)`) top margins were sized to sit below the hero. On project pages the hero is gone, so that stacked margin becomes dead space under the fixed nav. `layout.html` tags those pages with `<body class="page-project">` (`{% if page.url contains "/projects/" %}`) and `style.css` collapses the gap: `body.page-project .content { margin-top: 0 }` + `body.page-project .work-item { margin-top: var(--space-4) }`, so the top-left back link / header sit a comfortable ~`--space-4` below the nav (the body still reserves the `--space-7` nav clearance). Keep these overrides if you re-tune project-page top spacing — don't touch the shared `.content`/`.work-item` margins (those still serve the hero on the home page).

Any `<h2 id="…">` used as an anchor target must have `scroll-margin-top: var(--space-7)` so the heading clears the fixed bar when jumped to. This is handled by the rule `h2[id], footer[id] { scroll-margin-top: var(--space-7) }` in `style.css` — extend it if new anchor targets are added at other element types.

The `.site-nav` uses its own dark glass styles (`var(--bg-overlay)` — `rgba(13,13,13,0.85)` — + blur) rather than the `.bg-glass` utility, so its surface can be tuned independently. The OUTCOMES statement blocks reuse the same `--bg-overlay` fill (without the blur, so they stay non-glass).

### Frosted-glass surface (`.bg-glass`)

`.bg-glass` is the single source of truth for the frosted-glass panel surface
(semi-transparent fill + `backdrop-filter: blur()` with `-webkit-` prefix + subtle
border) layered over the starfield. There is no `.bg-dark` — it was replaced by
`.bg-glass`.

Its **non-glass sibling is `.bg-overlay`** — a solid-reading dark surface that paints
`var(--bg-overlay)` (the fixed nav's `rgba(13,13,13,0.85)` fill) with `--radius-lg`
corners and white text, but **no blur**. Use it for cards that should sit opaque over
the starfield rather than frosted. Pair with `.p-3` for padding. Used by the project
stat cards (e.g. the "AB InBev #1 / SoftServe #2" blocks on `myabiportal.html`) and
mirrored by the OUTCOMES statement blocks (which set the same fill/radius inline on
`.bg-glass.p-4 li`).

- Add `bg-glass` in markup to any block that should read as a glass panel.
- `.chat-bubble` carries **only** layout/typography. To give a chat bubble the glass
  surface, add `bg-glass` alongside it: `class="chat-bubble bg-glass"`. Do **not**
  put surface/background styles back on `.chat-bubble`.
- Keep `backdrop-filter` and `-webkit-backdrop-filter` together so Safari renders the blur.
- The material is `blur(12px) saturate(180%)` (saturate = vibrancy, lets the faint nebula colour read through) plus a faint `inset 0 1px 0` white top-edge highlight. The fixed `.site-nav` — the largest surface — is thicker: `blur(20px) saturate(180%)`. Under `prefers-reduced-transparency: reduce` both go solid with no blur (`.bg-glass` → `--glass-solid`, nav → `--bg-color`); under `prefers-contrast: more` their borders strengthen to `rgba(255,255,255,0.4)` and `--text-secondary` lightens to `#adb5bd`. These preference blocks sit at the **end** of `style.css` so they win on equal specificity.
- **Bullet lists inside a padded panel** use rules scoped to `.bg-glass.p-4 ul` (the
  reading-panel padding — the OUTCOMES panel is `.p-4`). The rule sets `list-style:
  none`, no gutter (`padding-left: 0`) plus a `--space-3` top gap, and lays the items
  out as a **responsive two-column card grid** — `display: grid; grid-template-columns:
  repeat(2, 1fr); gap: var(--space-4)` on desktop, collapsing to one column under
  `575px` (mirroring `.projects-grid`); each card has its icon stacked on top (see
  below). The `gap` provides the inter-card spacing, so there is **no**
  `li + li` margin rule. A bold lead-in (`.bg-glass.p-4 li .fw-bold`) renders
  `display: block` at `1.25rem` (the h5/`.section-label` modular-scale step) with a
  `--space-1` gap to its description, so each item reads as a sub-label + payoff. The
  `.p-4` qualifier is deliberate — it keeps the rules off the `.skills-ticker`
  `ul` (which is `.bg-glass` but **not** `.p-4`). Drives the OUTCOMES
  panels on every project page. (The reading panels — OUTCOMES, year logs, image
  showcases — are all `.bg-glass.p-4` (24px); the compact `.bg-overlay` stat/meta
  cards stay `.p-3` (16px) — note `.bg-overlay.p-3`, **not** `.bg-glass.p-3`, so the
  card-grid rules above don't touch them.)
- **OUTCOMES statement blocks + bullet icons** — inside the glass panel the `ul`
  has `list-style: none` and no gutter (`padding-left: 0`); each `<li>` is its own
  **non-glass dark card** — `background: var(--bg-overlay)` (the same
  `rgba(13,13,13,0.85)` fill as the fixed nav, but with no blur),
  `--radius-lg` soft corners, and **uniform** `padding: var(--space-4)`. The cards are
  arranged in a two-column grid (one column on phones) via the parent `.bg-glass.p-4 ul`
  rule, and spaced by its `gap: var(--space-4)` (no per-`li` margin). Every `<li>` opens with
  `<span class="outcome-icon bg-glass">{% include "icon-X.html" %}</span>` before the
  `.fw-bold` lead-in, giving each statement a **distinct** Bootstrap Icon. The icon
  span reads as a **square "app-icon" tile stacked on top** of the text: it carries
  the `.bg-glass` utility in markup (frosted fill + blur + border — reused, *not*
  re-declared on `.outcome-icon`), and `.outcome-icon` adds only the shape/size — a
  fixed `var(--space-6)` (48px) `width`/`height`, `border-radius: var(--radius-lg)`
  (iOS-style squircle), `display: flex; align-items: center; justify-content: center`
  to center its `font-size: 1.5rem` glyph, and `margin-bottom: var(--space-3)` for the
  gap down to the lead-in. `display: flex` makes the span block-level, so the tile sits
  on its own line at the top of the card (normal flow, **no** absolute positioning).
  `color: var(--brand-color)` (brand-yellow) — the rule sits later in source than
  `.bg-glass`, so the glyph color wins over `.bg-glass`'s `#fff`.
  The partials are `bi`-style (16×16, `currentColor`) like the rest of `_includes/`;
  the closing "Impact" bullet on every page reuses `icon-graph-up-arrow.html`. When
  adding a new OUTCOMES bullet, pick (or add) a fitting `icon-*` partial — never an
  inline `<svg>`.

### Motion & interaction feedback (Apple-design polish)

Derived from the `apple-design` skill (WWDC *Designing Fluid Interfaces* — installed via `npx skills add emilkowalski/skills --skill apple-design`). CSS-only, all values from the motion tokens in `:root`:

- **Press feedback on pointer-down:** `.btn`/`.hero-cv` `:active` → `scale(var(--press-scale))`; `.card:active` → `scale(var(--press-scale-lg))`, over `--duration-press`. Respond on press, not release.
- **Directional hints:** on `a:hover`/`a:focus-visible` the link arrows nudge toward where they lead — `.bi-arrow-right` right, `.bi-arrow-left` left, `.bi-arrow-up-right` up-right, `.bi-download` down (by `--space-1` or half of it). Targets the `bi-*` class on the icon partials. Exception: icon-only `.btn-icon` circles suppress the nudge (glyph stays centered — see Buttons).
- **Eased state changes:** the base `a` rule transitions `color`/`background-color` over `--duration-hover` with `--ease-out` (so card/link hover fills ease in); the shared `.btn, .hero-cv` transition list uses the same tokens plus `transform`. Use `--ease-out` (no overshoot) — nothing on this site carries gesture momentum, so no bounce.
- **`:focus-visible`, not `:focus`:** every hover/focus pair uses `:focus-visible` so the brand-yellow fill doesn't stick on a link/button after a mouse click (e.g. after "Download CV"); keyboard focus still gets it. Don't reintroduce bare `:focus` in those pairs.
- **Touch:** `a, button` get `touch-action: manipulation`. Do **not** add `-webkit-tap-highlight-color: transparent` — iOS Safari only applies `:active` on tap when a touch listener exists (there is none, and adding JS for it is off-limits), so the native tap flash is the only tap feedback on iPhone. `.card` carries `isolation: isolate` so its rounded `overflow: hidden` clip survives the `:active` scale in Safari.
- **Reduced motion:** a `prefers-reduced-motion: reduce` block at the end of `style.css` sets `transform: none` on the press and nudge selectors — colour feedback stays. If you add a new press/nudge selector, add it there too.
- **Typography:** headings `text-wrap: balance`, paragraphs `text-wrap: pretty`; tracking is size/case-specific — uppercase `.section-label` is `+0.04em` (caps need air), small text (`.small`, `.tag`, `.hero-status`, `.site-nav__status`, `.chat-sender-role`) is `+0.01em`, large headings stay negative.

### Custom cursor

The site replaces the OS pointer with a custom SVG arrow, defined as two static
`cursor: url(...)` data-URI rules in `css/style.css`:

- `html { cursor: ... default }` — near-white (`#e9e9e9`) arrow, black stroke (the idle/default state).
- `a, button, [role="button"], label[for], select, summary { cursor: ... pointer }` — black arrow, white stroke (links/controls).

**Animated gradient wave:** the **default** arrow plays a brand-yellow (`#E8A820`)
gradient wave sweeping across its fill every **5s** (~1.6s sweep, then idle). Because a CSS
`cursor` image is a frozen raster (CSS/SVG animation inside the data-URI does **not**
run), this is driven by a small **inline IIFE in `layout.html`** (after the starfield
script) that rebuilds the arrow's SVG data-URI frame-by-frame (`requestAnimationFrame`,
~30fps-throttled) and assigns it to `document.documentElement.style.cursor`, resetting to
`''` after each sweep so the stylesheet rule takes back over. Only the **default** state
animates — the link/button `pointer` rule wins on those elements, so the wave shows only
over non-link areas. The IIFE is gated off under `prefers-reduced-motion: reduce`, on
non-fine/hover pointers (touch), and while the tab is hidden. The brand hex `#E8A820` is
**hardcoded** in the JS-built SVG (a cursor data-URI can't read `var(--brand-color)`) —
keep it in sync with `--brand-color` if the brand color changes. Like the starfield, this
JS is **inline-only** by design; don't split it into a `.js` file.

---

## HTML / Templating Conventions

- All pages use YAML **front matter** with `layout: layout.html`
- Templating engine: **Liquid** (default for `.html` files)
- Use **semantic HTML5** — proper heading hierarchy (h1 → h2 → h3)
- All images must have descriptive `alt` text
- Every `<img>` carries intrinsic `width`/`height` attributes (the file's real pixel
  dimensions) so the browser reserves space and avoids layout shift (CLS) — the
  `.img-fluid`/`.card-img-top` CSS keeps them responsive. Get dims via
  `sips -g pixelWidth -g pixelHeight img/<file>`
- Use `loading="lazy"` on non-hero images
- Use `fetchpriority="high"` on the **single** LCP image only (the first home-page
  card) — multiple `high` hints dilute the signal; don't add it to other images
- Prefer WebP or AVIF for all images
- The home page's content wrapper is `<div class="work">`, **not** `<main>` — the
  layout already wraps `{{ content }}` in `<main class="content">`, and nested
  `<main>` elements are invalid HTML

### Icon partials

The SVG glyphs live in `_includes/`: the arrows `icon-arrow-up-right.html`,
`icon-arrow-right.html`, `icon-arrow-left.html`; `icon-download.html` (the hero
"Download CV" button); the social glyphs `icon-linkedin.html` and `icon-github.html`;
and the **OUTCOMES bullet icons** (`icon-magic`, `icon-person-workspace`,
`icon-grid-3x3-gap`, `icon-cpu`, `icon-signpost-split`, `icon-lightning-charge`,
`icon-palette`, `icon-arrow-repeat`, `icon-rocket-takeoff`, `icon-box-seam`,
`icon-emoji-smile`, `icon-search`, `icon-layers`, `icon-code-slash`,
`icon-bounding-box`, `icon-calendar-check`, `icon-graph-up-arrow` — see
`.outcome-icon` in CSS Conventions).
All are Bootstrap Icons (`bi`, 16×16, `fill="currentColor"`, `1em` sized). A global `.bi { vertical-align: -0.125em }` drops inline icons from the text baseline to the letters' optical middle (e.g. the card-title `→`); it's inert inside flex containers (`.btn`, nav links, `.outcome-icon`), which centre via `align-items`. Insert them
with `{% include "icon-arrow-up-right.html" %}` (etc.). **Never paste raw `<svg>` markup
into a page** — reuse the partial so a single edit propagates everywhere.

### Front Matter Fields

```yaml
---
title: "Page Title | Viktor Demydov"   # Used in <title> and OG tags
description: "Page description."       # Used in meta description and OG
layout: layout.html                    # Always this value
---
```

---

## Layout Template (`_includes/layout.html`)

The master layout handles:

- HTML5 document structure
- `<head>` meta tags (SEO, Open Graph, Twitter Card, viewport)
- JSON-LD structured data (schema.org `Person`)
- CSS and font preloads for performance
- Fixed site-wide nav bar (`<nav class="site-nav">`) — left side: name only ("Viktor Demydov", home link, no avatar image) plus, **on project pages only**, the green "● Open to work" `.site-nav__status` badge (no "(Remote)" suffix — that stays on the home hero) — **currently hidden** via a `{% comment %}` wrapper (see the availability-badge note in CSS Conventions / Site nav); right side: icon-only links (LinkedIn, GitHub); constrained to 900px via `.site-nav__inner`
- Site-wide header (hero subtitle + the "Open to work (Remote)" status badge — **currently hidden** via a `{% comment %}` wrapper — + the animated `.skills-ticker` skills marquee + a "Download CV" button — `.hero-cv.bg-glass`, linking to `/Viktor-Demydov-CV.pdf` with the `download` attribute), rendered on every page **except project pages** — wrapped in `{% unless page.url contains "/projects/" %}` so project pages start clean under the nav (availability moves to the nav `.site-nav__status` badge instead)
- `{{ content }}` Liquid placeholder for page-specific content
- Footer ("Follow me" — LinkedIn and GitHub links styled as `.btn.bg-glass` pill buttons, each with its brand glyph before the label; the `<h3>` of buttons gets `mt-3` for the title→content gap matching the home-page sections) plus a `.colophon` credit line ("This site is designed and coded by me — view the source on GitHub", linking to the repo with the up-right arrow partial), a `.privacy` line ("This site sets no cookies of its own and uses no analytics or tracking." — scoped to the site's own code, which self-hosts fonts and ships zero trackers/cookies/storage; wording is deliberately scoped because the Cloudflare Pages edge can set strictly-necessary security cookies and offers an optional Web Analytics beacon — keep that toggle off, or revise this line, if either changes) and, at the very bottom, a `.copyright` line (`© {year} Viktor Demydov`) where the year is rendered at build time via Liquid `{{ "now" | date: "%Y" }}` so it never goes stale. `.colophon`, `.privacy`, and `.copyright` are all utility-only hooks (no dedicated CSS rule — they lean on `.small` / `.text-secondary` / `.ms-3` / `.mt-3`); the copyright text is intentionally minimal (no "all rights reserved").
- Starfield background canvas (`<canvas id="bg-canvas">`) and its IIFE script

**Do not duplicate** any of the above in individual page files — put it in the layout only.

---

## Project Page Structure

Each project page follows a consistent pattern. Pages lead with an **OUTCOMES**
bullet panel followed by an **OVERVIEW** screenshot — there is **no** `CHALLENGE`,
`PROJECT DESCRIPTION`, or `DESIGN PROCESS` section (these were removed across all
project pages; don't re-add them). The header is **clean** (title + tags +
metadata only) — the hero screenshot lives in the OVERVIEW panel, not the header.

**OVERVIEW currently hidden.** On all five project pages the OVERVIEW block
(heading + `.section-wide` screenshot panel) is wrapped in an HTML comment —
`<!-- OVERVIEW (hidden until screenshot is ready) … -->` — so pages flow straight
from OUTCOMES into the year-by-year log. The original markup (real screenshot
`src`/`alt`/caption) is preserved inside the comment; to restore, just remove the
`<!-- … -->` wrapper. The structure below documents the intended (uncommented)
shape — keep it for when the screenshots are added back.

```html
<!-- Work section -->
<section class="work">
  <div class="work-item">
    <!-- Top-left icon-only back link (see .btn-icon / .work-back in Buttons) -->
    <a href="/" class="btn btn-icon bg-glass work-back" aria-label="Back to home">
      {% include "icon-arrow-left.html" %}
    </a>
    <!-- Header: title + tags + metadata only (NO hero image) -->
    <div class="work-header">
      <h1>Title with <span style="color: var(--project-color)">accent</span></h1>
      <p class="project-tags"> … three .tag spans … </p>
      <!-- Right-aligned metadata: role, skills, period, links -->
    </div>

    <!-- OUTCOMES: lead line + claim/payoff bullet list (see .bg-glass.p-4 ul).
         Section labels carry NO mt-* / the panel NO mt-* — the gap is owned by the
         CSS `.work-item h2.section-label` rule (see Project-page vertical rhythm). -->
    <h2 class="section-label brand-color text-center fw-bold">OUTCOMES</h2>
    <div class="text-white bg-glass p-4">
      <p>One-line summary.</p>
      <ul>
        <li>
          <span class="outcome-icon bg-glass">{% include "icon-X.html" %}</span>
          <span class="fw-bold">Claim.</span> Short payoff.
        </li>
        <!-- … last bullet is the product/company impact (icon-graph-up-arrow) … -->
      </ul>
    </div>

    <!-- OVERVIEW: the hero screenshot, popped out via .section-wide -->
    <h2 class="section-label brand-color text-center fw-bold">OVERVIEW</h2>
    <div class="text-white bg-glass p-4 section-wide text-center">
      <img class="img-fluid" src="/img/..." alt="..." loading="lazy">
      <p class="text-center mt-2">Caption</p>
    </div>

    <!-- Year-by-year log with glass panels and recommendation bubbles -->
  </div>
</section>
```

**OUTCOMES copy convention:** first-person, scannable **claim → short payoff**
bullets; the bold lead-in (`.fw-bold`) sits on its own line (one modular-scale
step up — see the `.bg-glass.p-4 ul`/`li` rules) and is **at most three words**
(hyphenated/slashed terms like `UI/UX` count as one word). Close the list with a
short product/company impact bullet — e.g. "Product, company impact." or "Real
product impact." (the old longer "Impact on product and company" wording was
trimmed to fit the 3-word cap).

---

## SEO & Performance Checklist

When adding or updating pages:

- [ ] Unique `<title>` tag (format: `"Page Title | Viktor Demydov"`)
- [ ] Unique `<meta name="description">` (150–160 characters)
- [ ] Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`)
- [ ] Twitter Card tags
- [ ] JSON-LD Person schema (managed in `layout.html` — update if personal info changes)
- [ ] Add URL to `sitemap.xml` with `<lastmod>` and `<priority>`
- [ ] All images in WebP or AVIF format with meaningful `alt` text and intrinsic `width`/`height` attributes
- [ ] Only the single LCP image has `fetchpriority="high"`; secondary images have `loading="lazy"`

---

## Assets

### Images

- Format: **WebP or AVIF**
- Location: `img/`
- Naming: descriptive kebab-case (e.g., `clockworx-dashboard.webp`, `certificate-1.webp`) —
  **no spaces** in filenames (they ship as unencoded URLs); the old `Screenshot … at ….webp`
  files were renamed accordingly
- Every `src="/img/..."` must reference a file that actually exists in `img/`.
  Broken references ship silently — verify the file is present (or produce it)
  before pointing markup at it; prefer AVIF/WebP rather than leaving a stray PNG.
- Deleted images are recoverable from git history:
  `git show <rev>^:img/<file> > img/<file>`

### Fonts

- Format: **WOFF2 only**
- Location: `fonts/`
- Naming: `FontFamily-Weight.woff2` (e.g., `DMSans-Medium.woff2`)
- Declared in `css/style.css` via `@font-face` with `font-display: swap`
- Preloaded in `_includes/layout.html` for performance

---

## CV / Résumé PDF

The downloadable résumé (`Viktor-Demydov-CV.pdf`, served at the site root and linked from
the hero) is **generated from `cv/cv.html`** — a standalone, self-contained HTML source
(inline `<style>`, on-brand dark, A4, **single page**, DM Sans referenced via relative
`../fonts/*.woff2`). It is **not** an Eleventy page: `cv/` is in `.eleventyignore`, so it is
never published as a route or added to the sitemap. It lives in a **git-tracked** folder
(unlike `docs/`, which is git-ignored) so the PDF's source is version-controlled.

### Building

```bash
npm run build:cv
```

Renders `cv/cv.html` → `Viktor-Demydov-CV.pdf` via **headless Chrome**
(`--headless=new --no-pdf-header-footer --print-to-pdf`, into a throwaway `--user-data-dir`).
No new npm/runtime dependency — it reuses the locally installed Chrome (macOS standard path).
The output is a real **selectable-text PDF** (ATS-parseable); DM Sans is subset/embedded
automatically. The `*.pdf` Eleventy passthrough then copies it into `_site/`.

### Editing rules

- Edit copy/layout in `cv/cv.html`, then **always re-run `npm run build:cv`** and **commit
  both** the source and the regenerated `Viktor-Demydov-CV.pdf` (the PDF is a committed
  artifact, since the host serves it directly).
- **Keep it one page.** The left "Experience" column is the height limiter — bumping the
  base font/spacing overflows to a 2nd page fast. Verify after each change:
  `pdfinfo Viktor-Demydov-CV.pdf` → `Pages: 1`; `pdftotext Viktor-Demydov-CV.pdf -` →
  complete, selectable text. (`pdfinfo`/`pdftotext`/`pdftoppm` come from poppler — a dev
  tool, **not** a project dependency.)
- Don't add a separate `@media print` screen variant — the file is rendered straight to PDF,
  so its on-screen styles *are* the print styles (full-bleed dark via `@page { margin: 0 }`
  + `print-color-adjust: exact`).
- **Keep the skills in sync with the hero ticker.** The CV's "Skills" section (grouped
  Design / Engineering / Strategy & Research) and the hero `.skills-ticker` list (the
  Liquid `skills` array in `layout.html`) describe the same skill set — when one changes,
  update the other (and the summary prose if it names a skill being removed).

---

## Starfield Background

An animated Canvas 2D starfield runs on every page. It is self-contained in `_includes/layout.html` — one `<canvas>` element and one inline `<script>` IIFE. No external files, no dependencies. Beyond the dots it also renders a **planet limb + atmosphere glow** at the page bottom, **drifting nebula** blobs, an occasional **meteor**, per-star **twinkle**, and depth **parallax**.

### Structure

| Part | Location | Purpose |
|---|---|---|
| `<canvas id="bg-canvas">` | First child of `<body>` in `layout.html` | Rendering surface |
| `#bg-canvas` CSS rule | `css/style.css` (after `body {}`) | `position: fixed`, full-screen, `z-index: -1`, `pointer-events: none` |
| `<script>` IIFE | Before `</body>` in `layout.html` | All starfield logic |

### Key constants (inside the IIFE)

| Constant | Value | Effect |
|---|---|---|
| `DOT_COUNT` | `300` | Number of dots |
| `INFLUENCE` | `180` | Cursor influence radius in px |
| `MAX_DISP` | `12` | Max dot displacement in px |
| `MOMENTUM_RISE` | `0.12` | How fast momentum builds on fast movement |
| `MOMENTUM_DECAY` | `0.96` | How fast momentum fades when cursor slows |
| `GLOW` | `'150,180,255'` | Shared cool RGB for atmosphere, nebula, meteor (restrained, low-alpha — keeps the monochrome feel) |
| `HORIZON` | `56` | px of planet limb visible above the page bottom |
| `ATMO` | `90` | Atmosphere rim thickness in px |
| `NEBULA_COUNT` | `3` | Number of drifting nebula blobs |
| `METEOR_MIN` / `METEOR_MAX` | `15000` / `30000` | ms between meteors (randomized in range) |
| `PARALLAX` | `0.015` | Cursor depth-parallax strength |
| `TWINKLE` | `0.35` | Star twinkle alpha depth (`0` = no twinkle) |

### How it works

- **Dot generation:** `generateDots()` places dots randomly across the full page — x within `canvas.width`, y within `document.documentElement.scrollHeight`. Each dot stores origin `(ox, oy)`, current `(x, y)`, a `depth`, a `big` flag, and twinkle phase/speed. Dots are only regenerated when the viewport **width** changes. `draw()` translates the canvas by `-scrollY` and skips dots outside the current viewport.
- **Sizes & depth:** `sizeTier()` returns `[radiusMultiplier, depth]` — `[1, 0.25]` (~60%, small/far), `[2, 0.55]` (~30%, mid), `[4, 1.0]` (~10%, big/near). Base radius `0.8 + random * 1.2` is multiplied by the tier. `big = tier[0] === 4`. Used by `generateDots()` **and** the reduced-motion fallback so they stay in sync.
- **Twinkle:** each non-`big` dot modulates its `globalAlpha` by `(1 − TWINKLE) + TWINKLE·sin(t·twSpeed + twPhase)`. The biggest/nearest dots (`d.big`) deliberately do **not** twinkle (steady alpha).
- **Parallax:** cursor displacement force is scaled by `d.depth` and dots get a small horizontal cursor-parallax offset (`pmx · PARALLAX · (depth − 0.35)`). This is **cursor**-parallax only — no scroll-parallax (avoids document-space cull popping).
- **Nebula:** `generateNebula()` creates `NEBULA_COUNT` slow-drifting viewport-fixed blobs. Each blob's soft radial gradient is baked once into an offscreen sprite via `makeBlob()`; `drawNebula()` just `drawImage`s it (no per-frame gradient allocation). Regenerated on every resize.
- **Planet limb + atmosphere:** `buildPlanet()` bakes the visible `HORIZON+ATMO` cap (cool atmosphere rim + near-black body with an upper-left terminator) into one offscreen sprite, rebuilt only when canvas **width** changes. `drawPlanet(bottomY)` blits it with its bottom edge at `bottomY`. In the animation loop it is drawn inside a `translate(0,-scrollY)` block at `pageH` so it sits at the **page bottom** (scroll down to reach it) and tracks the document end.
- **Meteor:** every `METEOR_MIN`–`METEOR_MAX` ms a single streak with a fading gradient tail crosses the upper sky (viewport space, behind the planet). The meteor gradient is the only per-frame gradient and only while a meteor is active.
- **Color:** dots are `#888888` (intentionally dark/subtle); atmosphere/nebula/meteor use the single `GLOW` RGB at low alpha (dark-mode-only site). No `matchMedia`/theme listener.
- **Animation loop:** `draw(ts)` runs via `requestAnimationFrame` with a clamped delta (`min(ts−lastTs, 60)`) so meteor speed/cadence are framerate-independent. Draw order each frame: clear → nebula → dots (twinkle + parallax) → meteor → planet. `pageH` (`document.documentElement.scrollHeight`) is refreshed every 20 frames, not every frame, to avoid a per-frame reflow while still catching lazy-image page growth.
- **Reduced motion:** `prefers-reduced-motion: reduce` skips the rAF loop entirely and draws one static frame — nebula + `DOT_COUNT` static dots + the planet (anchored to the viewport bottom, since this path never scrolls). No twinkle, no meteor.

### Modifying the starfield

- Adjust **density**: change `DOT_COUNT`
- Adjust **reach**: change `INFLUENCE`
- Adjust **strength**: change `MAX_DISP`
- Adjust **size mix / depth**: change the thresholds/return values in `sizeTier()` (`[radiusMultiplier, depth]`)
- Adjust **feel**: change `MOMENTUM_RISE` / `MOMENTUM_DECAY` (higher rise = snappier; higher decay = slower fade)
- Adjust **twinkle / parallax**: change `TWINKLE` (`0` disables) / `PARALLAX`
- Adjust **planet**: change `HORIZON` (how much limb shows) / `ATMO` (rim thickness); the `w * 0.9` in `buildPlanet()` controls limb curvature (flatter on wide screens)
- Adjust **atmosphere/nebula/meteor color**: change the single `GLOW` RGB; meteor cadence via `METEOR_MIN`/`METEOR_MAX`, count via `NEBULA_COUNT`
- After editing `buildPlanet()` / `makeBlob()` or anything gradient-related, remember those sprites are cached — they rebuild on resize (nebula: every resize; planet: width change only)
- Do **not** split the script into a separate `.js` file — inline-only is intentional

---

## Caching

The site **must not** serve stale HTML/CSS after a deploy.

- **No service worker.** A cache-first SW once shipped here and pinned returning
  visitors to old assets forever. `sw.js` is now a **self-destruct kill switch**: on
  activate it deletes all caches, calls `self.registration.unregister()`, and reloads
  open tabs. It is intentionally **not registered** anywhere — do **not** re-add a
  `navigator.serviceWorker.register('/sw.js')` script to `layout.html`. Keep `sw.js`
  served (it is in Eleventy passthrough) so old installed workers can fetch it and die.
- **CSS cache-busting.** `_data/assets.js` exports `cssVersion` from `style.css`'s
  mtime. `layout.html` references the stylesheet as `/css/style.css?v={{ assets.cssVersion }}`
  (both the `preload` and the `stylesheet` link). The token changes only when
  `style.css` actually changes — keep both references in sync and do not hardcode it.
- Source lives on GitHub; the site is served via **Cloudflare Pages**. Cloudflare Pages
  *can* set custom HTTP headers (via a `_headers` file), but the project deliberately
  relies on the query-string `?v=` token as its cache-busting mechanism rather than
  header tuning. Do not reintroduce SW caching as a substitute.

## Security headers (`_headers`)

`_headers` is copied to `_site/` and applied by Cloudflare Pages (the local dev server
ignores it). It is for **security headers only** — not cache tuning (see Caching).

- **CSP** allows same-origin resources, inline `<script>`/`style` (the starfield and cursor
  IIFEs need it) and `data:` images (the cursor SVGs). Adding any third-party embed, font,
  script or remote image requires extending the CSP, or browsers will block it. It also
  blocks Cloudflare's third-party Web Analytics beacon, backing the footer privacy line.
- **HSTS** is one year, without `includeSubDomains`, so other subdomains are unaffected.
- `www` → apex is a Cloudflare Redirect Rule in the dashboard, not in this repo.

## Build Output (`_site/`)

- Generated automatically by Eleventy — **never edit files in `_site/` directly**
- Not committed to git (excluded via `.gitignore`). If it ever shows as tracked, run `git rm -r --cached _site` (do not delete the directory)
- Mirrors the source structure with processed output

---

## No Tests, No CI/CD

There is currently no test suite and no CI/CD pipeline. All builds are run locally. If adding tests or automation, prefer lightweight tooling that doesn't conflict with the single-dependency philosophy.

---

## Workflow for Changes

Non-trivial work follows this sequence — do not skip steps or reorder them:

1. **Brainstorm** — explore the idea, intent, constraints, and 2–3 solution options before any code.
2. **Plan / spec** — write the agreed design to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` (excluded from the build via `.eleventyignore`).
3. **Implementation** — build it, then verify (`npm run build`, syntax-check inline JS).
4. **Code review** — dispatch a reviewer; fix Critical/Important findings before continuing.
5. **Update `CLAUDE.md`** — record any new knowledge, constants, or conventions the change introduced.
6. **Commit** — only after the above, and only with explicit user approval (see constraint 13).

Trivial fixes (typos, single-line tweaks) may collapse steps 1–2, but review, the doc update, and the approval gate still apply.

---

## Key Constraints for AI Assistants

1. **Do not add JavaScript** unless explicitly requested. The only existing JS is the starfield IIFE in `layout.html` — do not add more without a clear reason.
2. **Do not add new CSS files.** All styles go in `css/style.css`.
3. **Do not edit `_site/`** — it is build output.
4. **Do not hardcode pixel values** in CSS; use CSS custom properties and the 8-point grid.
5. **Do not change the font stack** — DM Sans is the intentional brand font.
6. **Dark mode only** — use the `:root` theme variables; never add a light theme or `@media (prefers-color-scheme: ...)` blocks.
7. **Use WebP or AVIF** for new images.
8. **Do not hand-edit `sitemap.xml`** — it is generated from `sitemap.liquid` every build. Internal docs (`README.md`, `docs/`) are excluded via `.eleventyignore`.
9. **Keep dependencies minimal.** The project intentionally has only one dependency (`@11ty/eleventy`). Avoid adding new packages unless strictly necessary.
10. **Follow existing front matter pattern** for all new pages.
11. **Do not mention Claude** at git commit message.
12. **No service worker registration.** `sw.js` is a kill switch only — never re-add a registration script. Bust CSS cache via the `?v={{ assets.cssVersion }}` token, not a SW. See the Caching section.
13. **Never `git commit` or `git push` without explicit user approval.** Finish and verify the work, then stop and ask — committing proactively is not wanted.
14. **Follow the Workflow for Changes** (brainstorm → plan/spec → implementation → code review → update `CLAUDE.md` → commit). See the section above.
