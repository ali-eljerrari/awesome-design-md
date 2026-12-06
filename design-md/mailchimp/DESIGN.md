---
version: alpha
name: Mailchimp-design-analysis
description: "A warm, editorial marketing page. Headlines are Means (a serif) at weight 400 and body is Tally (sans). The ink is a warm near-black brown (#231e15). The signature action is Cavendish Yellow (#ffe01b) on 26px-radius pill CTAs. Sections alternate white, light gray (#f5f5f5) and brown-black bands, and the footer is a full mustard band (#e7b75f)."

colors:
  primary: "#ffe01b"
  on-primary: "#231e15"
  ink: "#231e15"
  ink-light: "#231e15a6"
  canvas: "#ffffff"
  surface: "#f5f5f5"
  surface-2: "#ededed"
  surface-cool: "#f0f4f6"
  band-dark: "#231e15"
  band-dark-2: "#39352c"
  footer-mustard: "#e7b75f"
  hairline: "#dbd9d2"
  hairline-strong: "#bcbab6"
  cta-disabled: "#dbd9d2"
  teal-accent: "#004e56"
  link-hover-bg: "#ffe01ba6"
  selection: "#ffe01b26"

typography:
  display-xl:
    fontFamily: Means
    fontSize: 64px
    fontWeight: 400
    lineHeight: 76.8px
    letterSpacing: -1.2px
  display-lg:
    fontFamily: Means
    fontSize: 48px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: -1px
  display-md:
    fontFamily: Means
    fontSize: 40px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -0.5px
  copy-jumbo:
    fontFamily: Tally
    fontSize: 38px
    fontWeight: 400
  card-title:
    fontFamily: Tally
    fontSize: 23px
    fontWeight: 400
    lineHeight: 30px
  copy-large:
    fontFamily: Tally
    fontSize: 18px
    fontWeight: 400
  body:
    fontFamily: Tally
    fontSize: 16px
    fontWeight: 400
    lineHeight: 21.6px
  info:
    fontFamily: Tally
    fontSize: 13px
    fontWeight: 400
    lineHeight: 16.25px
  legal:
    fontFamily: Tally
    fontSize: 11px
    fontWeight: 400
    lineHeight: 16px
  button:
    fontFamily: Tally
    fontSize: 13px
    fontWeight: 700
    lineHeight: 19.5px
  button-lg:
    fontFamily: Tally
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px

rounded:
  xs: 3px
  sm: 4px
  md: 16px
  lg: 24px
  pill: 26px
  pill-lg: 40px
  tab: 160px
  full: 50%

spacing:
  s1: 4px
  s2: 8px
  s3: 12px
  s4: 16px
  s5: 24px
  s6: 32px
  s7: 48px
  s8: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
    height: 44px
  button-primary-lg:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill-lg}"
    padding: 12px 24px
    height: 48px
  button-dark:
    backgroundColor: "{colors.band-dark}"
    textColor: "#ffffff"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  tab-selected:
    backgroundColor: "{colors.band-dark}"
    textColor: "#ffffff"
    typography: "{typography.button-lg}"
    rounded: "{rounded.tab}"
    padding: 16px 24px
  select:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 10px 16px
    border: 1px solid {colors.ink-light}
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    height: 68px
---

## Overview

Mailchimp's homepage reads like a friendly magazine. Headlines are set in **Means**, a serif, at regular weight with slight negative tracking. Everything else is **Tally**, a sans (with Graphik as the fallback). All text is a warm brown-black, `{colors.ink}` #231e15, rather than neutral black. The root CSS sets this one value for heading color, copy color, link color, CTA text, CTA stroke and CTA "depth".

The action color is **Cavendish Yellow #ffe01b** (`--cta-background-color`). It fills the pill "Start Free Trial" buttons, the inline arrow chips (as a `::before` circle) and the link hover highlight (yellow at 65%). Text selection is yellow at 15%.

Page rhythm: white hero (an interactive "Make Mailchimp work for you" personalization panel on first load), a #f5f5f5 recommendation grid of white 16px cards, white tour and logo strips, a brown-black #231e15 testimonial band, then a **mustard #e7b75f footer**.

**Key Characteristics:**
- Serif display (Means 400) over sans body (Tally); no bold headlines.
- One warm ink, #231e15, used for type, strokes and dark bands.
- Yellow pill CTAs with brown text; dark pills (#231e15 with white text) as the alternate.
- Soft large shadows on cards: `0 15.5px 44px rgba(0,0,0,0.086)`.

## Colors

> Source: mailchimp.com home, measured with Playwright (computed styles, `:root` custom properties, `::before` pseudo-elements) at 1440px.

- **Cavendish Yellow** #ffe01b: CTA fill (`--cta-background-color`); disabled is #dbd9d2.
- **Ink** #231e15: headings, copy, links, CTA stroke and depth, dark band. Light copy is ink at 65%.
- **Surfaces**: white, #f5f5f5 (recommendation and pricing bands), #ededed, #f0f4f6. Dark band #231e15 / #39352c; cookie bar #241c15.
- **Mustard** #e7b75f: footer band.
- **Hairlines**: #dbd9d2 (most common border, also input borders), #bcbab6.
- **Teal** #004e56: a few accent text nodes.
- **Elevation tint**: `--elevation-shadow-color` rgba(35,30,21,.15).

## Typography

| Token | Family | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| display-xl | Means | 64px | 400 | 76.8px | -1.2px | Hero H1 |
| display-lg | Means | 48px | 400 | 48–56px | -1px / normal | Section H2 |
| display-md | Means | 40px | 400 | 40–45px | -0.5px | H2, pricing plan name |
| card-title | Tally | 23px | 400 | 30px | normal | Card H3 |
| body | Tally | 16px | 400 | 21.6px (also 24/28px) | normal | Default copy |
| info | Tally | 13px | 400 | 16.25px | normal | Card bullets, meta (`--copy-info-size`) |
| legal | Tally | 11px | 400 | 16px | normal | Disclaimers (`--copy-legal-size`) |
| button | Tally | 13px | 700 | 19.5px | normal | Pill CTAs |
| button-lg | Tally | 15–16px | 600 | 24px | normal | Large CTAs, tabs |

The root also defines `--copy-jumbo-size` 2.375rem and `--copy-large-size` 1.125rem.

## Layout

- Spacing scale (`--spacing-1…8`): 4, 8, 12, 16, 24, 32, 48, 64px.
- Container 1280px inside 1600px wrappers; nav height `--nav-height` 4.125rem (66px), measured as 68px and sticky.
- The page is about 7,300px tall.

## Elevation & Depth

- Cards: `0 15.547px 44px rgba(0,0,0,0.086)` (34 elements).
- Small lifts: `0 4px 16px rgba(0,0,0,0.06)`, `0 2px 8px rgba(35,30,21,0.05)`, `0 8px 32px rgba(35,30,21,0.2)`.
- Outlined controls: a 1px #231e15 ring. One control adds a hard 3.25px #231e15 bottom offset, the CTA "depth".

## Shapes

| Token | Value | Use |
|---|---|---|
| xs / sm | 3px / 4px | Nav dropdown triggers, selects, inputs |
| md | 16px | Feature cards, arrow chips |
| lg | 24px | Larger panels |
| pill | 26px | Standard CTAs (44px tall) |
| pill-lg | 40px | Large CTA |
| tab | 160px | Product-tour tab pills |
| full | 50% | Radio inputs, avatars |

## Components

- **button-primary**: #ffe01b, #231e15 13px/700 text, 26px radius, 12px 24px padding, 44px tall.
- **button-primary-lg**: 15px/600 text, 40px radius, 48px tall.
- **button-dark**: #231e15 fill, white text, same pill.
- **Ghost pill**: transparent, ink text, 26px radius ("No thank you", "Customize my experience").
- **tab-selected / tab**: 160px pills, 16px 24px padding, 56px tall; selected is dark with white text, the others ink on transparent.
- **select / input**: white, 1px ink at 65% (or 2px #dbd9d2), 4px radius, 16px text.
- **Arrow link chip**: inline text link followed by a yellow 16px-radius circle with an arrow.

## Do's and Don'ts

- Do set headlines in Means at 400; let the serif carry the personality.
- Do use #231e15 instead of black for every dark element.
- Do keep yellow for CTAs and highlights only.
- Don't bold the display type.
- Don't use cool grays for text.

## Known Gaps

- Desktop 1440px only. A personalization modal overlays the hero on first visit, so the hero beneath was only partly visible.
- Hover and focus states beyond the CSS variables were not captured.
