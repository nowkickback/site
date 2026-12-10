---
name: Kickback
description: Paper under glass — the platform's Liquid Glass system carried onto the marketing site, platform at the center
colors:
  kickback-mark-red: "#DE4444"
  fire-600: "#C62F2F"
  fire-700: "#A32121"
  brimstone-page: "#F5F3F0"
  brimstone-surface: "#FFFFFF"
  brimstone-sunken: "#F0ECE8"
  brimstone-rule: "#EAE6E1"
  brimstone-rule-strong: "#D9D3CC"
  ink-1: "#1A1614"
  ink-2: "#423C36"
  ink-3: "#5C554E"
  ink-4: "#ABA39A"
  mark-costing: "#587A26"
  mark-follow-up: "#336077"
  mark-warehouse: "#4F5B6C"
  mark-labs: "#4C5382"
  dark-page: "#14110F"
  dark-surface: "#1C1815"
  dark-sunken: "#221D19"
  dark-rule: "#2A2522"
  dark-ink-1: "#F4F1EE"
typography:
  display:
    fontFamily: "Space Grotesk, Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(40px, 7vw, 86px)"
    fontWeight: 700
    lineHeight: 1.03
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Space Grotesk, Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(28px, 4vw, 40px)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Space Grotesk, Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "21px"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "normal"
  label:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "normal"
  mono:
    fontFamily: "Space Mono, ui-monospace, SF Mono, Menlo, Consolas, monospace"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "normal"
rounded:
  xs: "6px"
  control: "12px"
  card: "18px"
  panel: "20px"
  window: "24px"
  pill: "999px"
spacing:
  "1": "4px"
  "2": "8px"
  "3": "12px"
  "4": "16px"
  "5": "20px"
  "6": "24px"
  "8": "32px"
  "10": "40px"
  "14": "56px"
  "20": "80px"
  "28": "112px"
components:
  button-primary:
    backgroundColor: "{colors.fire-600}"
    textColor: "{colors.brimstone-surface}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    height: "44px"
    padding: "0 20px"
  button-secondary:
    backgroundColor: "{colors.brimstone-surface}"
    textColor: "{colors.ink-1}"
    rounded: "{rounded.pill}"
    height: "44px"
    padding: "0 20px"
  card:
    backgroundColor: "{colors.brimstone-surface}"
    textColor: "{colors.ink-1}"
    rounded: "{rounded.card}"
    padding: "32px"
  nav:
    backgroundColor: "glass"
    rounded: "{rounded.pill}"
    height: "60px"
---

# Design System: Kickback

## Overview

**Creative North Star: "Paper under glass."**

The site wears the same system as the redesigned Kickback platform (`nowkickback/platform`, `next`: `DESIGN.md`, `docs/design/kb-glass.css`, `app/components/kb`). Content is warm paper: solid white cards on a brimstone page, hairline rings, quiet type. The navigation layer floats above it on glass: the nav capsule, its menus, and the toolbars and sidebars inside product shots. A low wash of the page accent sits behind the paper for the glass to refract.

Everything is framed around the platform. The homepage tells only the platform's story; Kickback Labs gets a quieter band below pricing that shows its sliding scale from work on top of the platform to fully custom.

**Key characteristics:**
- Glass only on the navigation and control layer; cards, lists, tables and page sections are solid.
- One radius ladder: control 12, card 18, panel 20, window 24, pill 999.
- Space Grotesk for headlines and titles; Inter for everything read; Space Mono only for codes, IDs, job numbers and `kbd`.
- No eyebrows above headings and no uppercase monospace labels. Group labels are sentence case, Inter 600, 12–13px.
- Light and dark follow the OS. There is no toggle.

## Colors

Tokens live in `css/tokens.css`; dark values in `css/theme.css` under `:root[data-theme="dark"]`. Components read tokens, never literals.

### Surfaces
- **Page** (`--bg-page`, brimstone `#F5F3F0`; dark `#14110F`) with a fixed radial wash of `--accent-rgb` at 10% top-left and a warm ochre wash bottom-right.
- **Surface** (`--bg-surface`): every card, the CTA's buttons, inputs.
- **Sunken** (`--bg-sunken`): wells and tracks. **Hover** (`--bg-hover`): a 5–6% ink wash.
- **Rules**: `--border-subtle` (hairline ring on cards, section rules) and `--border-default` (control outlines).

### Accent
The page accent is Kickback mark red, so Book a Demo stays red on platform surfaces. `body[data-product]` remaps `--accent-*` and every brand-derived token: costing (moss), follow_up (tide), warehouse (steel), labs (dusk). Pages set it with `dataProduct` in front matter or in product data.

### Marks
Product tile colours are defined once: `--mark-platform`, `--mark-costing`, `--mark-follow-up`, `--mark-warehouse`, `--mark-labs`. A mark is the accent fill with a white glyph and `inset 0 1px 0 rgba(255,255,255,.25), inset 0 -1px 0 rgba(0,0,0,.12)`. Text that names a mark colour mixes it toward `--fg-1` (`color-mix(in srgb, var(--app-color) 70–80%, var(--fg-1))`) so it holds contrast in both themes.

### Named Rules
**The One Mark Rule.** Platform chrome and Book a Demo speak in Kickback red. Product and service accents appear only on their own pages and their own marks.
**The Brimstone Rule.** Neutrals stay warm. No cool grey paper.

## Typography

- **Hero H1**: Space Grotesk 700, `clamp(40px, 7vw, 86px)`, tracking -0.04em, static copy.
- **Section headline** (`.kb-h2`, `.ks-h1`): Space Grotesk 600, `clamp(28px, 4vw, 40px)`, balanced.
- **Card title**: Space Grotesk 600, 19–21px. **Step/feature title**: Inter 600, 17–20px.
- **Body**: Inter 400, 14–17px, line-height 1.55, measure under 75ch.
- **Group label**: Inter 600, 12–13px, sentence case, `--fg-3`. Never above a heading.
- **Figures and prices**: Space Grotesk 600 or Inter 600 with tabular numbers.

**The Two-Voice Rule.** Space Grotesk for titles; Inter for reading. Mono is for data, never a costume.

## Layout

Content sits in a 1280px container with 24px gutters. Sections sit on the paper with generous vertical rhythm (`--section-y`, `--section-y-compact`); separation comes from space and, where a page runs long, a hairline rule (`.section-ruled`). There are no alternating white bands.

The nav is a fixed glass capsule, 60px tall, 10px from the top, as wide as the container. Below 900px the middle links fold into a strong-glass sheet under the capsule.

## Elevation and materials

- **Solid** (`--shadow-sm`): surface plus a hairline ring and a faint lift. The resting state of all content.
- **Raised** (`--shadow-md`, `--shadow-lg`, `--shadow-xl`): hover lift, product-shot windows, the CTA band.
- **Glass** (`.kb-glass`, `.kb-glass--strong`): translucent, blurred and saturated, with a bright rim, a hairline edge and a soft lift. Honours `prefers-reduced-transparency`.

**The Glass Rule.** Glass is for the nav capsule, its menus, and the toolbars, sidebars, launchers and toasts inside product shots. A card is never glass.

Shadows always carry an offset and a blur. No zero-offset glow halos, no text-shadow glows.

## Shapes

One concentric ladder: `--radius-sm` 12 (controls, icon tiles, menu rows), `--radius-md` 18 (cards), `--radius-lg` 20 (menus, sheets), `--radius-xl` 24 (product-shot windows, CTA band), `--radius-pill` (buttons, badges, chips, segmented controls, the nav). Marks smaller than a control scale their radius with size: 32px → 10px, 44px → 13px.

## Components

- **Buttons** (`.kb-btn`, `.ks-btn`): pills, 44–48px. Primary is the accent fill with an inner highlight and a soft accent drop; secondary is surface with a strong-rule ring. Focus is a 2px accent outline, offset 2px. Press scales to 0.97.
- **Nav capsule** (`partials/nav.njk`): wordmark, a Platform disclosure menu (Overview, then each app with its mark and tagline), Labs, Pricing, FAQ; Sign In and Book a Demo on the right. The current page is an accent wash pill.
- **Cards**: solid, `--radius-md`, `--shadow-sm`. Feature and step cards carry a soft accent icon tile; suite cards carry a product mark.
- **Engine card** (homepage `#platform`): one card, figures across the top, principles below, separated by hairlines.
- **Platform pricing card** (homepage `#pricing`): price and actions beside the app list. **Pricing line**: one card with the price in the accent.
- **Labs sliding scale** (`partials/labs-scale.njk`): three milestones on one track that darkens toward fully custom, a dot per milestone filling in as it goes, prices in Space Grotesk, and an axis line (less cost, faster → more cost, longer). It runs down the left edge below 720px. The colour follows `--app-color`, else the page accent.
- **Case studies** (`sections/case-studies.njk`): anonymized project cards with accent tag pills.
- **CTA band**: a solid dark panel at window radius with an accent wash in one corner.
- **Product shots** (`src/_includes/shots/`, `css/shots/`): screenshots of the redesigned platform — glass sidebar and toolbar, solid cards, pill badges — at window radius.

## Do's and Don'ts

### Do
- Consume tokens from `css/tokens.css`; set accents through `body[data-product]`.
- Keep Book a Demo the primary on platform surfaces and Talk to Us on Labs.
- Check every page at 390px and 1280px, in light and dark.

### Don't
- Don't put an eyebrow or kicker above a heading, or set a label in uppercase mono.
- Don't put glass on content, or use a radius off the ladder.
- Don't add a manual theme switcher.
- Don't feature HUD, Coach or Foreman, or put status badges (Beta, Preview, Live) on apps.
- Don't name Labs clients, or invent testimonials, logos or metrics.
