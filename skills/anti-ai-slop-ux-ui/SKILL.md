---
name: anti-ai-slop-ux-ui
description: >-
  UX/UI visual design and responsive mobile layout skill for anti-ai-slop. Covers design
  direction, color palettes, gradients, typography, layout rhythm, components, app shells,
  empty/loading/error states, motion, web performance, and mobile reflow (breakpoints,
  fluid grids, overflow prevention, 44px tap targets, and mobile navigation). Use when
  building or reviewing any web UI, landing page, or app interface. Load with anti-ai-slop.
---

# anti-ai-slop-ux-ui

> Applicability: **UX/UI & Responsive Mobile Layout**. Combines `antislop-ui` and `antislop-layoutmobile` from `miqdadbadjuber/anti-slop`. Load together with `anti-ai-slop` (core) whenever building or editing any interface.

---

## 1. Direction Before Layout

Direction is mandatory for shippable UI. Check for `DESIGN.md` or `design.md` before building (`DESIGN.md` wins if both exist).

- **With direction:** follow it and apply these rules as a filter. When `design.md` carries a measured `:root` CSS token block from `anti-ai-slop-pixel`, use those custom properties directly.
- **Without direction:** ask once whether the user has a `DESIGN.md`, a `design.md`, a reference, or none.
  - If they provide a reference (screenshot, live link, or recording) and want it built, offer `anti-ai-slop-pixel` once.
  - If they decline or have no reference, continue and label the result *"draft without direction"* with honest default dials **ENERGY 1 / RHYTHM 1 / MOTION 1** (`R-37`).

---

## 2. Visual & Color

- **Generic Blue-Purple Gradients (`R-01`):** No blue-purple, blue-cyan, purple-pink gradients, neon/pastel blocks, or radial orbs as defaults. Only use gradients when part of brand identity or hierarchy, with a written one-line reason.
- **Palette Discipline (`R-29`):** Cap active palette at 2-3 core colors + 1 accent (neutrals excluded). Reserve the accent for 1-2 key focal moments; an accent everywhere is slop.
- **Dark Mode (`R-21`, `R-34`):** Choose dark/light based on product and audience, or ship a working light/dark toggle verified in both modes.
- **Typography (`R-06`):** Choose typefaces for brand character and readability, not AI defaults (monospace hero headings, wide-tracked uppercase labels).
- **Glassmorphism (`R-10`), Shadow (`R-12`), Glow (`R-13`), Radius (`R-11`):**
  - `backdrop-filter` blur on at most 1-2 elements, never navbar + cards + modals + sidebar together.
  - Shadow marks elevation hierarchy selectively; do not float every component.
  - Glow is a focus accent on at most 1-2 key elements.
  - Vary border radius deliberately; never make every button, card, input, and badge pill-shaped.
- **Backgrounds & Sterile Defaults (`R-07`, `R-37`):** No stock grid/blueprint/dot backgrounds without identity purpose. Never settle for a sterile flat-white void; use the Design Read and Liveliness dials.

---

## 3. Layout, Components & App Shells

- **No Monotonous Templates (`R-05`, `C-3`):** Reject default sequences (Hero -> 2 CTAs -> Screenshot -> 3-card grid -> "How It Works" 3 steps -> "Trusted By" logo bar -> Bento grid -> Fake terminal -> 3 pricing tiers -> 4-column footer). Match section variety to the declared **RHYTHM** dial.
- **Copy-Paste Cards & Nested Boxes (`R-14`, `R-31`):** Vary card size/treatment by hierarchy; not every feature needs a card. Flatten nested bordered cards inside bordered containers; use whitespace and typography to group content.
- **Uniform Spacing:** Vary spacing between sections to create rhythm rather than identical padding everywhere.
- **Icons, Badges & Illustrations (`R-04`, `R-08`, `R-09`, `R-22`):** No default Sparkle/Star/Magic/Lightning/Robot icons, no decorative `→`/`↗` on every button, no "AI Powered"/"Beta"/"New" eyebrow pills above H1, no generic Undraw/Storyset/3D blobs.
- **App Screens & Navigation (`R-24`, `R-26`, `C-3`):** Build around the user's primary decision, not a default sidebar + stat row + chart + table. Design the navigation shell (grouping, active marker, working collapse, mobile trigger). Pick table columns for the decision the user makes; remove dead row-menu items.
- **Real Data & Honest States (`R-17`, `R-18`, `R-23`, `R-27`, `R-38`):** Keep empty cells empty or use honest placeholders (`Your Name`, `email@example.com`, `[REAL DATA]`), never `John Doe` or fake metrics. Every data view must ship **empty**, **loading**, and **error** states that explain cause and next action.

---

## 4. Responsive & Mobile Layout (`R-03`)

**Mobile layout is a different layout, not desktop shrunk down.**

- **Breakpoints:** Place breakpoints where content actually breaks, not at arbitrary device widths. Define intermediate states (e.g. 1-col -> 2-col -> multi-col) so tablet/small-laptop widths (600-1024px) do not look stretched or crammed.
- **Scale & Sizing:** Give mobile its own type scale (`clamp()` or smaller step), tighter section padding, and smaller gaps. Use `auto` or `dvh` instead of `100vh` so sections do not overflow mobile browser chrome.
- **Grids & Stacking:** Collapse multi-column grids cleanly; use `minmax()` / `auto-fit` / `auto-fill` instead of fixed-px tracks. Do not force 12-column spans onto mobile.
- **Overflow Prevention:** Zero horizontal scroll at narrow widths. Wrap code blocks, reflow/scroll tables, set `max-width: 100%` on media, and `min-width: 0` on flex/grid children. Avoid `overflow: hidden` that clips text or controls.
- **Tap Targets & Touch:** Minimum **44 x 44 px** hit area for every interactive target, with clear spacing between adjacent targets. Give every hover-only menu/tooltip a tap equivalent and visible `:active` feedback.
- **Mobile Navigation:** Reflow desktop top bars into a mobile nav/menu. Label hamburger triggers ("Menu") or keep primary destinations visible. Reserve height/safe-area padding for fixed bottom navs so they never cover content; keep sticky headers compact.

---

## 5. Motion & Performance

- **Motion (`R-19`):** Match the declared **MOTION** dial. No endless pulse/float loops and no stacked Fade Up + Float + Scale + Bounce on every element. Respect `prefers-reduced-motion: reduce`.
- **Performance (`R-40`):** Give every `<img>`, `<video>`, and `<iframe>` intrinsic `width`/`height` or `aspect-ratio`; reserve space for late content. Put the hero `<img>` in HTML with `fetchpriority="high"` and never `loading="lazy"`. Defer/async non-critical third-party scripts. Never report unmeasured Lighthouse/Web Vitals scores (`R-36`).
- **Deep References:** Read [references/CORE-WEB-VITALS.md](references/CORE-WEB-VITALS.md) when real field metrics exist, and [references/WEB-BASELINE.md](references/WEB-BASELINE.md) for production web-quality reviews.

---

## UX/UI & Mobile Checklist

Run alongside the core Delivery Gate when building or reviewing UI:

- [ ] Direction loaded (`DESIGN.md` / `design.md`) or output labeled *"draft without direction"* (`R-37`).
- [ ] Palette capped at 2-3 core colors + 1 accent used at key moments (`R-01`, `R-29`).
- [ ] Section compositions match the RHYTHM dial; no monotonous AI templates, nested boxes, or eyebrow pills above H1 (`R-05`, `R-09`, `R-14`).
- [ ] Every nav item and control has real behavior (no placebo controls) and empty/loading/error states name cause and next action (`R-24`, `R-26`, `R-27`).
- [ ] No fabricated metrics, testimonials, or fake-realistic table/form data (`R-17`, `R-18`, `R-38`).
- [ ] Glass, glow, shadow, and radius stay within dose caps (`R-10`, `R-11`, `R-12`, `R-13`).
- [ ] Motion matches the MOTION dial with no endless loops (`R-19`).
- [ ] Layout reflows across phone, tablet, and desktop with zero horizontal overflow, 44x44px spaced tap targets, touch equivalents for hover, and non-obscuring mobile nav (`R-03`, `R-35`).
- [ ] Media sized, hero `fetchpriority="high"` (not lazy), no render-blocking `<head>` scripts (`R-40`).
