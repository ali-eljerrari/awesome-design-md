---
version: alpha
name: Grammarly-design-analysis
description: "A clean white page with deep-teal brand green (#027e6f) for primary CTAs and one full-bleed ROI band. Headlines are 'matter' at an unusual variable weight of 670 with slight negative tracking. UI and body are Glyph (400/700). Buttons are 6px-rounded and 60px tall in content, with outlined teal and black variants. Cards are flat with 8px corners and 1px #ebebeb borders and no shadows."

colors:
  primary: "#027e6f"
  on-primary: "#ffffff"
  green-text: "#0d8065"
  mint: "#00e0ac"
  lime: "#d5ff00"
  ink: "#1f243c"
  ink-deep: "#0e101a"
  ink-ui: "#1c1c1c"
  ink-2: "#2e2e2e"
  ink-muted: "#4d536e"
  gray: "#545454"
  gray-2: "#707070"
  canvas: "#ffffff"
  surface: "#f5f5f5"
  hairline: "#ebebeb"
  hairline-2: "#d9d9d9"
  border-input: "#6d758d"
  border-cool: "#c6cbde"
  promo-bar: "#1c1c1c"

typography:
  display-xl:
    fontFamily: matter
    fontSize: 52px
    fontWeight: 670
    lineHeight: 58px
    letterSpacing: -0.52px
  display-lg:
    fontFamily: matter
    fontSize: 46px
    fontWeight: 670
    lineHeight: 50px
    letterSpacing: -0.46px
  display-md:
    fontFamily: matter
    fontSize: 36px
    fontWeight: 670
    lineHeight: 40px
    letterSpacing: -0.36px
  card-title:
    fontFamily: Matter
    fontSize: 20px
    fontWeight: 600
    lineHeight: 24px
  body-lg:
    fontFamily: Glyph
    fontSize: 18px
    fontWeight: 400
    lineHeight: 26px
  body:
    fontFamily: Glyph
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
  button:
    fontFamily: Glyph
    fontSize: 14px
    fontWeight: 400
    lineHeight: 24px
  nav:
    fontFamily: Glyph
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  pill: 999px
  full: 50%

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
    height: 60px
  button-primary-nav:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.nav}"
    rounded: "{rounded.sm}"
    padding: 0 8px
    height: 34px
  button-outline-green:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
    border: 1px solid {colors.primary}
  button-google:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    border: 1px solid {colors.border-input}
    height: 60px
  button-dark:
    backgroundColor: "{colors.ink-ui}"
    textColor: "{colors.surface}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 16px 24px
  feature-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    border: 1px solid {colors.hairline}
  nav-link:
    textColor: "{colors.ink-ui}"
    typography: "{typography.nav}"
    rounded: "{rounded.xs}"
    padding: 0 12px
    height: 32px
---

## Overview

Grammarly's homepage is white and quiet, with one brand color: **deep teal-green #027e6f**. It fills the "Sign up – It's free" CTAs and the full-width "What's the ROI on better work?" band, which holds white customer-result cards (Databricks, Zoom…). A #1c1c1c promo bar runs across the top ("Cyber Week Only"), with a **lime #d5ff00** highlight.

Headlines are set in **matter** at a variable weight of **670**, between semibold and bold, with tracking of -1% of the size. Body and UI use **Glyph** (400, 700 for emphasis). Text is a cool navy-black (#1f243c), with #0e101a for the hero H1.

Near the bottom of the page, a card says "Grammarly is now a part of Superhuman".

**Key Characteristics:**
- Single brand green, #027e6f, used for CTAs and one band.
- matter 670 display with -0.01em tracking; Glyph body.
- 6px-radius buttons, 60px tall in content and 34px in the nav. Variants: green, outlined green, white with a gray border (Google), black.
- Flat cards: 8px radius, 1px #ebebeb border, no shadows (no box-shadow was found on the page).

## Colors

> Source: grammarly.com home, measured with Playwright (computed styles) at 1440px. No `:root` custom properties are exposed.

- **Brand green** #027e6f: primary buttons, ROI band, outlined button border and text.
- **Green text** #0d8065; **mint** #00e0ac (small accents); **lime** #d5ff00 (promo highlight).
- **Ink** #1f243c (body color, most headings), **deep ink** #0e101a (H1, stats), **UI ink** #1c1c1c (nav, dark button, promo bar), #2e2e2e.
- **Muted** #4d536e (Google button text), #545454, #707070.
- **Surfaces**: white, #f5f5f5.
- **Borders**: #ebebeb (cards), #d9d9d9, #6d758d (Google button), #c6cbde.

## Typography

| Token | Family | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| display-xl | matter | 52px | 670 | 58px | -0.52px | Pricing and closing H2, stats ("20 days") |
| display-lg | matter | 46px | 670 | 50px | -0.46px | Hero H1, ROI H2 |
| display-md | matter | 36px | 670 | 40px | -0.36px | Section H2, prices |
| card-title | Matter | 20px | 600 | 24px | normal | Feature card H3 |
| body-lg | Glyph | 18px | 400 | 26px | normal | Section body |
| body | Glyph | 14px | 400 | 21px | normal | Small copy |
| button / nav | Glyph | 14px | 400 (700 for "Request a demo") | 20–24px | normal | Buttons, nav |

Inter appears in carousel copy at 16/24.

## Layout

- Container 1280px.
- Static 65px white nav.
- The page is about 8,800px tall: hero with sign-up, feature carousel, alternating "Better writing" sections, pricing (Free / Pro / Enterprise), ROI band, Superhuman card, closing CTA, footer.

## Elevation & Depth

Fully flat: no box-shadows were measured. Separation comes from 1px borders (#ebebeb) and the green band.

## Shapes

| Token | Value | Use |
|---|---|---|
| xs | 4px | Nav link hit areas |
| sm | 6px | All buttons (most common) |
| md | 8px | Cards; 8px on one side for joined carousel cards |
| lg | 10px | Larger media |
| pill | 999px | Toggles and badges |
| full | 50% | Avatars, carousel arrows |

## Components

- **button-primary**: #027e6f, white 14px text, 6px radius, 16px 24px padding, 60px tall. Two-line label: "Sign up" plus "It's free".
- **button-primary-nav**: the same at 34px tall in the nav.
- **button-outline-green**: transparent, 1px #027e6f border and text ("Create Account").
- **button-google**: white, 1px #6d758d border, #4d536e text, 60px tall.
- **button-dark**: #1c1c1c with #f5f5f5 text ("Learn more"). On the green band there is a white outlined variant ("Contact Sales").
- **feature-card**: white, 1px #ebebeb, 8px radius; product screenshot plus 20px Matter title.
- **pricing-card**: three columns; the featured Pro plan has a green top label.

## Do's and Don'ts

- Do use #027e6f for every primary action and nothing decorative except the ROI band.
- Do set display type in matter at 670 with -0.01em tracking.
- Do keep cards flat with hairline borders.
- Don't round buttons into pills; keep 6px.
- Don't add drop shadows.

## Known Gaps

- Desktop 1440px only. Hover and focus states were not captured.
- The promo bar is seasonal ("Cyber Week") and may not always be present.
