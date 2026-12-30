---
name: Studio Gecko
description: Box-Art Showroom visual design system for Studio Gecko's independent Unity game label.
colors:
  lime: "#6CD320"
  lime-hover: "#7DE334"
  lime-ink: "#0E190B"
  fascia-bg: "#12311A"
  fascia-deep: "#0B2111"
  fascia-elevated: "#1A4324"
  fascia-ink: "#F7F4EC"
  fascia-muted: "#D2E4D5"
  fascia-subtle: "#A8C7AE"
  fascia-border: "rgba(247, 244, 236, 0.16)"
  fascia-border-strong: "rgba(247, 244, 236, 0.34)"
  crimson: "#D9232A"
  crimson-ink: "#FFFFFF"
  stock-bg: "#F6F1E5"
  stock-paper: "#FFFDF8"
  stock-recess: "#ECE5D5"
  stock-hover: "#F2ECDD"
  ink: "#141914"
  ink-muted: "#3F483E"
  ink-subtle: "#576156"
  rule-soft: "#D5CCB9"
  highlight-tint: "#EDF8E3"
  backdrop-scrim: "rgba(11, 24, 14, 0.76)"
typography:
  display:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.85rem, 5.7vw, 5.1rem)"
    fontWeight: 800
    lineHeight: 0.94
    letterSpacing: "-0.035em"
  section:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.9rem, 3.4vw, 2.65rem)"
    fontWeight: 800
    lineHeight: 1.04
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.5rem, 2.6vw, 2.15rem)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  heading:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 800
    lineHeight: 1.2
  lead:
    fontFamily: "Work Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.0625rem, 1.45vw, 1.2rem)"
    fontWeight: 400
    lineHeight: 1.58
  body:
    fontFamily: "Work Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
  ui:
    fontFamily: "Work Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.55
  data:
    fontFamily: "Chivo Mono, ui-monospace, Cascadia Mono, monospace"
    fontSize: "0.875rem"
    fontWeight: 700
    lineHeight: 1.4
    fontFeature: "tnum"
  stamp:
    fontFamily: "Chivo Mono, ui-monospace, Cascadia Mono, monospace"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.04em"
    fontFeature: "tnum"
rounded:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "18px"
  xl: "22px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "20px"
  lg: "28px"
  xl: "32px"
  section-y: "clamp(56px, 6.5vw, 88px)"
  container-max: "1180px"
components:
  button-lime:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.lime-ink}"
    rounded: "{rounded.md}"
    padding: "13px 26px"
    height: "50px"
  button-lime-hover:
    backgroundColor: "{colors.lime-hover}"
  button-forest:
    backgroundColor: "{colors.fascia-elevated}"
    textColor: "{colors.fascia-ink}"
    rounded: "{rounded.md}"
    padding: "13px 24px"
    height: "50px"
  button-forest-hover:
    backgroundColor: "rgba(108, 211, 32, 0.08)"
    textColor: "{colors.lime}"
  button-steam:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.stock-paper}"
    rounded: "{rounded.md}"
    padding: "12px 24px"
    height: "48px"
  button-steam-hover:
    backgroundColor: "{colors.fascia-bg}"
    textColor: "{colors.crimson-ink}"
  header-email:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.lime-ink}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    height: "42px"
  header-email-hover:
    backgroundColor: "{colors.lime-hover}"
  stamp-live:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.lime-ink}"
    typography: "{typography.stamp}"
    rounded: "{rounded.xs}"
    padding: "4px 9px"
  stamp-dev:
    backgroundColor: "{colors.stock-paper}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.stamp}"
    rounded: "{rounded.xs}"
    padding: "4px 9px"
  stamp-active:
    backgroundColor: "{colors.fascia-bg}"
    textColor: "{colors.lime}"
  platform-filter:
    backgroundColor: "{colors.stock-paper}"
    textColor: "{colors.ink}"
    typography: "{typography.stamp}"
    rounded: "{rounded.sm}"
    padding: "7px 14px"
    height: "40px"
  platform-filter-active:
    backgroundColor: "{colors.fascia-bg}"
    textColor: "{colors.lime}"
  edition-box:
    backgroundColor: "{colors.stock-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  edition-banner:
    backgroundColor: "{colors.crimson}"
    textColor: "{colors.crimson-ink}"
    typography: "{typography.stamp}"
    padding: "10px 22px"
  hero-crest:
    backgroundColor: "{colors.crimson-ink}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "24px 26px 20px"
  pillar-stamp:
    backgroundColor: "{colors.fascia-bg}"
    textColor: "{colors.lime}"
    rounded: "{rounded.md}"
    size: "52px"
  modal-box:
    backgroundColor: "{colors.stock-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    width: "640px"
---

# Design System: Studio Gecko

## Overview
**Creative North Star: "Box-Art Showroom"**

Studio Gecko presents itself as a boutique physical-edition game label rather than an anonymous dark-mode indie template. The interface pairs deep gecko-forest storefront fascias with warm, uncoated collector-box cardstock, crisp print-black ink rules, and tactile packaging components that treat a shipping digital title with the care of a boxed release.

This visual world deliberately refuses two worn defaults: the dark charcoal-and-gold gamer showcase and sterile SaaS startup minimalism. Instead, it unites Studio Gecko's bright signal-lime mascot identity and *Bottle Sorter*'s crimson key art under one cohesive collector-craft roof built for both console platform reviewers verifying studio credibility and players discovering the game.

**Key Characteristics:**
- Deep gecko-forest green fascias (`#12311A`) frame the opening hero and closing contact band, bookending warm uncoated box stock (`#F6F1E5`) across the core showroom.
- Crisp print-black ink borders (`#141914`, `1.5px` to `3px`) and forest-tinted drop shadows give cards, stamps, and buttons the weight of printed packaging.
- Signal lime (`#6CD320`) is reserved for primary actions, live storefront stamps, and focus/selection highlights, while edition crimson (`#D9232A`) strictly frames flagship game packaging.
- Expressive display headlines (`Bricolage Grotesque`), clear editorial body copy (`Work Sans`), and tabular monospace specs (`Chivo Mono`) separate narrative copy from technical metadata.
- Honest visual hierarchy distinguishes confirmed storefront targets (solid borders, lime stamps) from in-development console work (dashed borders, recessed neutral fill).

## Colors
A tactile print-and-packaging palette balancing deep forest green fascias and warm cream stock against high-contrast signal lime actions and controlled crimson edition framing.

### Primary
- **Signal Lime** (`#6CD320`): Primary call-to-action fills (`.btn-lime`, `.header-email`, `.contact-cta`), live platform status stamps, text selection background, fascia focus rings, and interactive hover accents.
- **Electric Lime** (`#7DE334`): Hover state fill for Signal Lime buttons and email CTAs.
- **Deep Moss Ink** (`#0E190B`): High-contrast foreground ink paired exclusively on Signal Lime and Electric Lime surfaces.

### Secondary
- **Gecko Forest** (`#12311A`): Full-bleed opening header/hero fascia, closing contact band, privacy modal header, active filter/stamp pills, pillar icon stamps, and light-surface focus rings.
- **Pine Shadow** (`#0B2111`): Deepest forest tone used solely for the site footer grounding band.
- **Canopy Green** (`#1A4324`): Elevated fascia surface for secondary dark-band buttons (`.btn-forest`, `.copy-btn`), modal close controls, and scrollbar thumbs.
- **Chalk Cream** (`#F7F4EC`): Primary headline and link ink on Gecko Forest and Canopy Green surfaces.
- **Sage Mist** (`#D2E4D5`): Secondary body copy, navigation links, and footer links on dark forest bands.
- **Lichen Grey** (`#A8C7AE`): Metadata notes, modal timestamps, and copyright copy on dark forest bands.
- **Fascia Hairline** (`rgba(247, 244, 236, 0.16)`): Subtle `1px` structural dividers inside dark forest surfaces (header bottom rule, footer top rule).
- **Fascia Trim** (`rgba(247, 244, 236, 0.34)`): Stronger border for dark-band secondary buttons, modal close button, and footer separators.

### Tertiary
- **Edition Crimson** (`#D9232A`): Flagship packaging banner header on `.edition-box` and hover accent for inline text links on light stock.
- **Edition White** (`#FFFFFF`): Foreground ink on Edition Crimson banners and pure white collector-crest cardstock behind the studio logo badge and animated mascot stage.

### Neutral
- **Uncoated Box Stock** (`#F6F1E5`): Primary page canvas (`body`), manifest background, recessed tag/stamp chips, and spec table backgrounds.
- **Sleeve Paper** (`#FFFDF8`): Elevated light container surface for `.edition-box`, `.pillar-ledger`, `.platform-board`, `.spec-list`, `.platform-filter-btn`, and `.modal-box`.
- **Ledger Kraft** (`#ECE5D5`): Recessed warm band surface for the About specification section (and at `42%` alpha on in-development platform rows).
- **Warm Hover Tint** (`#F2ECDD`): Subtle surface feedback on interactive ledger rows, platform rows, and filter buttons.
- **Print Black** (`#141914`): Primary text ink on all light stock surfaces, `.btn-steam` fill, and aliased to `--rule` for every crisp structural border across the site.
- **Graphite Moss** (`#3F483E`): Secondary body paragraphs, subtitles, platform details, and in-development badge text on light surfaces.
- **Catalog Slate** (`#576156`): Technical specification labels (`dt`) and Steam App ID captions.
- **Perforation Tan** (`#D5CCB9`): Soft internal dividers between specification rows, ledger items, platform rows, and dashed packaging seams.
- **Selected Spec Tint** (`#EDF8E3`): Pale lime-tinted highlight fill applied to the selected row in the target platform readiness board (`.platform-row.is-highlighted`).
- **Modal Forest Scrim** (`rgba(11, 24, 14, 0.76)`): Full-viewport backdrop overlay behind the Privacy Policy modal, paired with a `4px` backdrop blur.

### Named Rules
**The Forest-and-Stock Sandwich Rule.** Every page opens on a full-bleed Gecko Forest (`#12311A`) fascia bounded by a `3px` `#141914` rule, conducts its showcase and specification work on warm Uncoated Box Stock (`#F6F1E5`) and Ledger Kraft (`#ECE5D5`), and closes on a matching Gecko Forest contact band and Pine Shadow (`#0B2111`) footer. Never invert the middle showcase to dark mode or let warm stock bleed into the top navigation fascia.

**The Edition Crimson Containment Rule.** Edition Crimson (`#D9232A`) belongs strictly to the *Bottle Sorter* collector-box banner and subtle inline text-link hover states. Never use crimson for studio-level buttons, navigation chrome, or general warning banners so the studio brand remains unmistakably forest-and-lime while the game art stays framed.

**The High-Contrast Ink Rule.** Signal Lime (`#6CD320`) surfaces always pair with Deep Moss Ink (`#0E190B`) rather than white, and light-stock focus rings use Gecko Forest (`#12311A`) while dark-fascia focus rings switch to Signal Lime (`#6CD320`). Audit test: every interactive control passes WCAG AA text and focus contrast on its parent surface.

## Typography
**Display / Body / Data-Mono Fonts:** `Bricolage Grotesque` (weights 700, 800; fallback `system-ui, -apple-system, 'Segoe UI', sans-serif`) delivers expressive, ink-heavy display headlines with characterful curves; `Work Sans` (weights 400, 500, 600, 700; fallback `system-ui, -apple-system, 'Segoe UI', sans-serif`) carries clean, approachable reading copy and navigation; `Chivo Mono` (weights 500, 700; fallback `ui-monospace, 'Cascadia Mono', monospace`) renders release dates, Steam App IDs, spec values, and platform stamps with tabular numerals (`font-variant-numeric: tabular-nums`).

### Hierarchy
- **Display** (800, `clamp(2.85rem, 5.7vw, 5.1rem)`, line-height `0.94`, tracking `-0.035em`): Hero tagline (`Adapt. Evolve. Create.`) with `text-wrap: balance` and stacked word blocks; tightens to `clamp(2.5rem, 11vw, 3.6rem)` below `720px`.
- **Section** (800, `clamp(1.9rem, 3.4vw, 2.65rem)`, line-height `1.04`, tracking `-0.03em`): Top-level section headings (`Our Games`, `About Studio Gecko`, `Target Platforms`, `Contact`).
- **Title** (800, `clamp(1.5rem, 2.6vw, 2.15rem)`, line-height `1.1`, tracking `-0.025em`): Flagship game title and modal title (`clamp(1.35rem, 2vw, 1.6rem)` inside modal headers).
- **Heading** (800, `1.25rem`, line-height `1.2`): Studio wordmark, pillar row headings, and card subheadings (`1.15rem` on platform row labels).
- **Lead** (400, `clamp(1.0625rem, 1.45vw, 1.2rem)`, line-height `1.58`, measure `48ch`): Hero introduction and closing contact summary copy.
- **Body** (400, `1rem`, line-height `1.65`, measure `44ch`–`60ch`): Editorial descriptions, studio overview, and pillar explanations using `text-wrap: pretty`.
- **UI** (600, `0.9375rem`, line-height `1.55`): Header navigation links, platform descriptions, Steam CTA label, and Privacy Policy prose.
- **Data** (700, `0.875rem`, line-height `1.4`, tabular numerals): Back-of-box specification values (`dd`), header email CTA (`0.8125rem`), and contact note metadata.
- **Stamp** (700, `0.75rem`, line-height `1.2`, tracking `0.04em`–`0.08em`, uppercase, tabular numerals): Edition banners, genre tags, platform filter chips, and crest stamps (`0.7rem` inside compact stamp rows and view switches).

### Named Rules
**The Mono-for-Specs Rule.** Reserve `Chivo Mono` strictly for factual metadata—dates (`Jan 25, 2027`), identifiers (`Steam App 5373820`), direct email addresses, packaging tags, and interactive spec toggles—and always enable `tabular-nums`. Never set multi-sentence prose or hero paragraphs in monospace.

## Layout
A single centered container (`1180px` max-width, `28px` desktop inline padding tightening to `20px` at `<=720px`) anchors every band, with `overflow-x: clip`, `scrollbar-gutter: stable`, and `scroll-margin-top: 24px` on all `<section>` landmarks. Vertical pacing follows a consistent `clamp(56px, 6.5vw, 88px)` section rhythm on showroom bands and `clamp(44px, 5.2vw, 68px)` top / `clamp(52px, 6vw, 76px)` bottom inside the opening hero fascia.

Asymmetric two-column CSS Grids establish clear visual hierarchy on desktop while collapsing cleanly to single columns on tablet and mobile:
- **Hero Grid:** `minmax(0, 1.15fr) minmax(0, 0.85fr)` with `40px 52px` gap, pairing display copy on the left with the framed studio collector crest on the right.
- **Edition Box Grid:** `minmax(0, 1.32fr) minmax(0, 1fr)` showcasing `616 / 353` capsule key art beside the switchable front-sleeve/back-specs panel.
- **About Specification Grid:** `minmax(0, 0.84fr) minmax(0, 1.16fr)` with `36px 52px` gap pairing the studio spec list (`dl`) with the three-row pillar ledger.
- **Platform Board Rows:** `minmax(0, 240px) minmax(0, 1fr) auto` with `14px 28px` gap aligning platform identity, detail prose, and right-aligned status stamps.
- **Breakpoints:** `960px` collapses multi-column hero, edition, about, and platform-row grids into single-column layouts and moves the edition art divider from inline-end to bottom; `720px` tightens container gutters to `20px`, hides the duplicate header email pill, expands touch targets to `44px` minimum height, and stacks action buttons full-width.

## Elevation & Depth
Depth behaves like physical cardstock and boxed goods resting on a showroom shelf: surfaces rely on crisp `#141914` borders (`2px`–`2.5px`) paired with directional, dark-forest-tinted shadows rather than soft grey SaaS glows. Interactive buttons and the flagship edition box lift subtly (`translateY(-2px)` to `-3px`) on hover and press back to `translateY(0)` on `:active`; all transforms are flattened to `none` under `prefers-reduced-motion: reduce`.

### Shadow Vocabulary
- **Fascia Card** (`0 22px 44px -12px rgba(4, 14, 7, 0.56), 0 6px 14px -4px rgba(4, 14, 7, 0.34)`): Deep grounded lift for the white `.hero-crest` sitting over Gecko Forest.
- **Collector Box** (`0 18px 36px -12px rgba(16, 30, 18, 0.2), 0 4px 10px -2px rgba(16, 30, 18, 0.1)`): Resting elevation for major bordered containers (`.edition-box`, `.pillar-ledger`, `.platform-board`).
- **Collector Box Hover** (`0 24px 44px -12px rgba(16, 30, 18, 0.26), 0 8px 16px -4px rgba(16, 30, 18, 0.14)`): Lifted hover state on `.edition-box` paired with `translateY(-3px)`.
- **Action Button** (`0 8px 18px -6px rgba(6, 18, 9, 0.36), 0 2px 5px rgba(6, 18, 9, 0.2)`): Tactile resting shadow on primary and storefront CTAs (`.btn-lime`, `.btn-steam`, `.header-email`, `.contact-cta`).
- **Action Button Hover** (`0 12px 24px -6px rgba(6, 18, 9, 0.44), 0 4px 8px rgba(6, 18, 9, 0.24)`): Expanded lift on CTA hover paired with `translateY(-2px)`.
- **Modal Dialog** (`0 30px 70px -12px rgba(5, 16, 8, 0.6)`): Highest elevation layer for `.modal-box` floating above the blurred forest scrim.

### Named Rules
**The Ink-Bound Elevation Rule.** Every shadowed card, button, or dialog must carry an explicit `2px` or `2.5px` Print Black (`#141914`) border. Never use borderless ambient drop shadows to separate surfaces on Uncoated Box Stock.

## Shapes
Corners step cleanly from tactile micro-stamps up to generous die-cut packaging enclosures, never using razor-sharp `0px` corners on interactive surfaces or fully circular pills for rectangular buttons:
- **Micro Stamps & Tags (`6px`):** `.stamp`, `.tag-edition`, and `.motion-toggle` read like printed specification stickers.
- **Compact Controls (`8px`):** `.header-email`, `.platform-filter-btn`, `.modal-close`, `.skip-link`, `.crest-stage`, and `.edition-specs`.
- **Primary Actions & Spec Cards (`12px`):** `.btn-lime`, `.btn-forest`, `.btn-steam`, `.contact-cta`, `.copy-btn`, `.spec-list`, and `.pillar-stamp` (with `10px` on `.platform-icon-box` and `11px` on `.logo-mark` for optical nesting).
- **Major Showroom Containers (`18px`):** `.edition-box`, `.pillar-ledger`, `.platform-board`, and `.modal-box` with `overflow: hidden` so internal crimson or forest banners clip cleanly to the outer ink border.
- **Hero Die-Cut Crest (`22px`):** Largest container radius reserved for `.hero-crest`, giving the mascot showcase an unmistakable collector-card silhouette.
- **Scrollbar Thumb (`999px`):** Full pill rounding used exclusively for the custom WebKit scrollbar thumb.

Border style carries semantic meaning: solid `2px`–`2.5px` `#141914` rules frame confirmed content and live platforms, dashed `1.5px`–`2px` borders denote in-development status (`.stamp-dev`, `.platform-row-dev .platform-icon-box`), and `2px dashed #D5CCB9` rules create tear-strip perforation seams above `.crest-stamps` and `.game-action`.

## Components

### Primary, Secondary & Storefront Buttons
Tactile, ink-bordered packaging actions that lift crisply on hover and press flat on click.
- **Primary Lime (`.btn-lime`, `.contact-cta`):** `12px` radius, `#6CD320` fill, `#0E190B` ink, `2.5px solid #141914` border, `13px 26px` padding (`50px` min-height; `14px 26px` and `54px` on `.contact-cta`), Action Button shadow. Hover shifts to `#7DE334` with `translateY(-2px)` and Action Button Hover shadow; `:active` returns to `translateY(0)`; `:focus-visible` shows a `2.5px` outline (`#6CD320` on dark bands, `#12311A` on light stock).
- **Secondary Forest (`.btn-forest`, `.copy-btn`):** `12px` radius, `#1A4324` fill, `#F7F4EC` ink, `2px solid rgba(247, 244, 236, 0.34)` border, `13px 24px` padding (`50px` min-height; `14px 20px` and `54px` on `.copy-btn`). Hover tints border and text to `#6CD320` (`rgba(108, 211, 32, 0.08)` background on `.btn-forest`).
- **Storefront Steam (`.btn-steam`):** `12px` radius, `#141914` fill, `#FFFDF8` ink with `#6CD320` inline Steam SVG icon, `2px solid #141914` border, `12px 24px` padding (`48px` min-height). Hover shifts to `#12311A` fill with `#FFFFFF` ink and `translateY(-2px)`.

### Header Navigation & Email Action
A compact studio fascia bar uniting the die-cut mascot badge, anchored navigation, and direct partner email access.
- **Structure:** Sits on `#12311A` with a `1px solid rgba(247, 244, 236, 0.16)` bottom divider and `18px` vertical padding (`14px` below `720px`).
- **Brand Mark (`.logo-mark`):** `42px` square white tile (`#FFFFFF`), `11px` radius, `2px solid #141914`, `4px` inner padding, `0 4px 10px rgba(4, 14, 7, 0.32)` shadow.
- **Nav Links (`.nav-links`):** `Work Sans` 600 at `0.9375rem` in `#D2E4D5`, `24px` gap (`16px` and `44px` tap height on mobile); hover/focus shifts text to `#F7F4EC` and reveals a `2px` `#6CD320` bottom underline scaling from `left`.
- **Header Email (`.header-email`):** `8px` radius, `#6CD320` fill, `#0E190B` `Chivo Mono` `0.8125rem` text, `2px solid #141914`, `8px 16px` padding (`42px` min-height), hidden below `720px` to keep mobile nav uncluttered.

### Die-Cut Studio Collector Crest
The hero's signature framed collector card housing the animated mascot stage and interactive platform stamps.
- **Structure:** Pure white (`#FFFFFF`) container, `22px` radius, `2.5px solid #141914`, `24px 26px 20px` padding (`18px 18px 16px` on mobile), Fascia Card shadow.
- **Media Stage (`.crest-stage`):** `16 / 9` aspect ratio, `8px` radius, `overflow: hidden`, progressive-enhancement `<video>` over `hero_poster.jpg` with an accessible top-right `.motion-toggle` (`6px` radius, `rgba(246, 241, 229, 0.9)` fill, `1.5px solid #D5CCB9`, hover turns `#6CD320` with `#141914` border; expands to `44px` touch target on mobile).
- **Stamp Rail (`.crest-stamps`):** Separated by `2px dashed #D5CCB9`, carrying interactive `.stamp-btn` triggers that jump to and highlight the corresponding platform row below.

### Edition Box Showcase
The flagship packaging centerpiece framing *Bottle Sorter* key art beside an interactive front-sleeve and back-specs view.
- **Structure:** `#FFFDF8` container, `18px` radius, `2.5px solid #141914`, Collector Box shadow lifting `translateY(-3px)` on hover with gentle `scale(1.025)` on the `616 / 353` key art.
- **Crimson Banner (`.edition-banner`):** `#D9232A` fill, `#FFFFFF` `Chivo Mono` `0.75rem` uppercase text, `2.5px solid #141914` bottom border, `10px 22px` padding. Houses the `.edition-switch` segmented toggle (`rgba(20, 25, 20, 0.28)` well, `1.5px solid rgba(255, 255, 255, 0.45)`, active button flips to `#FFFDF8` fill with `#141914` ink).
- **Body & Specs (`.game-body`, `.edition-specs`):** `28px 32px` padding (`24px 20px` on mobile); Front Sleeve displays title, `6px`-radius `#F6F1E5` genre tags, and narrative copy; Back Specs swaps cleanly to a `#F6F1E5` bordered `<dl>` spec table (`1.5px solid #141914`, `8px` radius); footer separates `.btn-steam` and `Steam App 5373820` via `2px dashed #D5CCB9`.

### Status Stamps & Platform Filters
Compact monospace stickers and tactile filter toggles communicating honest release status.
- **Live Stamp (`.stamp-live`):** `6px` radius, `#6CD320` fill, `#0E190B` ink, `1.5px solid #141914`, `4px 9px` padding.
- **In-Dev Stamp (`.stamp-dev`):** `6px` radius, `#FFFDF8` fill, `#3F483E` ink, `1.5px dashed #141914`, `4px 9px` padding.
- **Pressed Stamp / Filter (`.stamp-btn[aria-pressed="true"]`, `.platform-filter-btn[aria-pressed="true"]`):** Inverts to `#12311A` fill with `#6CD320` ink and solid `#141914` border. Filter buttons use `8px` radius, `2px solid #141914`, `7px 14px` padding (`40px` min-height, `44px` on mobile).

### Specification & Pillar Ledgers
Printed back-of-box tables pairing factual studio parameters with three icon-stamped craft pillars.
- **Spec List (`.spec-list`):** `#FFFDF8` container, `12px` radius, `2px solid #141914`; rows pad `13px 18px` with `1.5px solid #D5CCB9` dividers, `#576156` keys (`dt`), and `#141914` `Chivo Mono` values (`dd`).
- **Pillar Ledger (`.pillar-ledger`):** `#FFFDF8` container, `18px` radius, `2.5px solid #141914`, Collector Box shadow; rows pad `26px 30px` (`22px 20px` on mobile) with `2px solid #D5CCB9` dividers and `#F2ECDD` hover tint. Each `.pillar-stamp` (`52px` square, `12px` radius, `#12311A` fill, `#6CD320` icon, `2px solid #141914`) inverts to `#6CD320` fill with `#0E190B` icon on row hover.

### Target Platform Readiness Board
A unified bordered hardware ledger with interactive row highlighting and honest in-development differentiation.
- **Structure:** `#FFFDF8` container, `18px` radius, `2.5px solid #141914`, Collector Box shadow; rows pad `24px 30px` with `2px solid #D5CCB9` dividers.
- **Platform Icon Box (`.platform-icon-box`):** `44px` square, `10px` radius, `#F6F1E5` fill, `#12311A` icon, `2px solid #141914` (switches to `dashed` border and `#3F483E` icon on `.platform-row-dev`, whose row uses `rgba(236, 229, 213, 0.42)` fill).
- **Interactive States:** Hover tints to `#F2ECDD`; selected row (`.is-highlighted`) highlights with `#EDF8E3` fill and `inset 0 0 0 2.5px #12311A`; non-matching rows dim to `opacity: 0.56` (`.is-dimmed`).

### Privacy Policy Modal
An accessible forest-capped dialog with focus trapping, `inert` background handling, and scrollbar-shift compensation.
- **Overlay (`.modal-overlay`):** Fixed full-screen `rgba(11, 24, 14, 0.76)` scrim with `blur(4px)` and `20px` padding.
- **Dialog (`.modal-box`):** `#FFFDF8` surface, `18px` radius, `2.5px solid #141914`, `640px` max-width, `84dvh` max-height, Modal Dialog shadow; animates from `translateY(12px) scale(0.985)` to rest on open (disabled under reduced motion).
- **Header & Close (`.modal-header`, `.modal-close`):** `#12311A` header with `2.5px solid #141914` bottom rule, `22px 28px` padding; `40px` square close button in `#1A4324` (`8px` radius, `1.5px solid rgba(247, 244, 236, 0.34)`), flipping to `#6CD320` / `#0E190B` / `#141914` on hover and focus.

## Do's and Don'ts

### Do:
- **Do** frame opening and closing studio bands in Gecko Forest (`#12311A`) and core showroom sections in Uncoated Box Stock (`#F6F1E5`) or Ledger Kraft (`#ECE5D5`) separated by `2.5px`–`3px` Print Black (`#141914`) rules.
- **Do** pair Signal Lime (`#6CD320`) buttons and live stamps exclusively with Deep Moss Ink (`#0E190B`) text and `2px`–`2.5px` `#141914` borders.
- **Do** use `Chivo Mono` with `tabular-nums` for release dates, Steam App IDs, email CTAs, tags, and technical specification values.
- **Do** mark unshipped or in-development platform targets with dashed `#141914` borders (`.stamp-dev`, `.platform-row-dev`) so confirmed storefronts remain visually distinct from work in progress.
- **Do** honor `prefers-reduced-motion: reduce` by removing hover/modal transforms and pausing autoplay media, and preserve `2px solid CanvasText` borders under `forced-colors: active`.

### Don't:
- **Don't** fall back to dark charcoal-and-gold gamer palettes, neon outer glows, or borderless grey-shadow SaaS cards on Uncoated Box Stock.
- **Don't** place white text on Signal Lime (`#6CD320`) or Electric Lime (`#7DE334`) surfaces.
- **Don't** spread Edition Crimson (`#D9232A`) onto studio-level navigation, primary buttons, or general UI badges outside game edition framing and text-link hover accents.
- **Don't** set multi-sentence narrative copy in `Chivo Mono` or replace `Bricolage Grotesque` headings with generic neutral sans-serif fonts.
- **Don't** imply unconfirmed console certifications or platform partner badges with solid Signal Lime stamps; keep console readiness honest and dashed until confirmed.
