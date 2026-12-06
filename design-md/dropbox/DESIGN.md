---
version: alpha
name: Dropbox-design-analysis
description: "A warm, band-driven marketing page that alternates a saturated Dropbox-blue hero (#0b2c9e), warm 'coconut' off-white (#f7f5f2) and 'graphite' near-black (#1e1919) sections on a white base. The action color is Dropbox Blue (#0061fe), on an 8px-radius nav CTA. Display type is Sharp Grotesk at weight 500. Body type is Atlas Grotesk at 400/500. Large section CTAs are 16px-rounded outlined boxes with 2px borders."

colors:
  primary: "#0061fe"
  on-primary: "#f7f5f2"
  primary-deep: "#0a4fd8"
  link-strong: "#0044af"
  hero-blue: "#0b2c9e"
  ocean: "#0077c0"
  navy-slate: "#283750"
  mist-blue: "#b4c8e1"
  canvas: "#ffffff"
  coconut: "#f7f5f2"
  coconut-300: "#faf9f7"
  coconut-500: "#f2eee8"
  coconut-600: "#eee9e2"
  graphite: "#1e1919"
  graphite-200: "#2b2929"
  graphite-300: "#242121"
  graphite-500: "#161313"
  ink-muted: "#524a3ed1"
  accent-lime: "#dff29f"
  accent-pink: "#cd2f7b"
  overlay: "#544a4480"

typography:
  display-xl:
    fontFamily: Sharp Grotesk
    fontSize: 66.24px
    fontWeight: 500
    lineHeight: 71.54px
    letterSpacing: -0.99px
  display-md:
    fontFamily: Sharp Grotesk
    fontSize: 32px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: -0.4px
  headline:
    fontFamily: Sharp Grotesk
    fontSize: 26px
    fontWeight: 500
    lineHeight: 33.8px
    letterSpacing: 0
  card-title:
    fontFamily: Sharp Grotesk
    fontSize: 18px
    fontWeight: 500
    lineHeight: 21.6px
    letterSpacing: 0
  subhead:
    fontFamily: Atlas Grotesk
    fontSize: 20px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0
  body-lg:
    fontFamily: Atlas Grotesk
    fontSize: 20px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0
  body:
    fontFamily: Atlas Grotesk
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  body-sm:
    fontFamily: Atlas Grotesk
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0
  button:
    fontFamily: Atlas Grotesk
    fontSize: 16px
    fontWeight: 500
    lineHeight: 19.2px
    letterSpacing: 0

rounded:
  md: 8px
  lg: 12px
  xl: 16px
  pill: 100px
  full: 50%

spacing:
  xs: 8px
  sm: 16px
  md: 24px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 24px
  button-outline-dark:
    backgroundColor: transparent
    textColor: "{colors.graphite}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: 16px 24px
  button-outline-light:
    backgroundColor: transparent
    textColor: "{colors.coconut}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: 16px 24px
  button-outline-hero:
    backgroundColor: transparent
    textColor: "#ffffff"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: 24px
  announcement-bar:
    backgroundColor: "{colors.accent-lime}"
    textColor: "{colors.link-strong}"
    typography: "{typography.button}"
    height: 56px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.graphite}"
    typography: "{typography.body}"
    height: 72px
  footer:
    backgroundColor: "#000000"
    textColor: "{colors.coconut}"
    typography: "{typography.body}"
---

## Overview

Dropbox's homepage is built from full-width color bands, not cards on one neutral canvas. A deep blue hero (`{colors.hero-blue}` #0b2c9e, with a blue gradient image) gives way to a coconut logo strip (`{colors.coconut}` #f7f5f2). Next come long graphite sections (`{colors.graphite}` #1e1919) for the AI-integrations and security stories, then white feature rows, then coconut again near the footer. The footer is pure black.

The brand names its neutrals like foods. The page's root CSS exposes `coconut` (#f7f5f2 with 300/500/600 steps) and `graphite` (#1e1919 with 200/300/500 steps), and both carry the text color on the opposite band: coconut text on graphite, graphite text on coconut and white.

**Key Characteristics:**
- Three-band rhythm: blue hero → graphite storytelling → white/coconut product rows.
- One action blue, `{colors.primary}` #0061fe, on the sticky nav "Get started" button.
- Display set in **Sharp Grotesk 500**, body in **Atlas Grotesk** 400/500.
- Section CTAs are large outlined boxes: 2px border in the text color, `{rounded.xl}` 16px corners.
- A lime announcement bar (`{colors.accent-lime}` #dff29f) sits above the nav.

## Colors

> Source: dropbox.com home, measured with Playwright (computed styles and `:root` custom properties) at 1440px.

### Brand & Action
- **Dropbox Blue** ({colors.primary}) #0061fe: nav "Get started" fill and its 2px border.
- **Blue Deep** ({colors.primary-deep}) #0a4fd8 and **Ocean** ({colors.ocean}) #0077c0: large blue panels in the page body.
- **Hero Blue** ({colors.hero-blue}) #0b2c9e: hero section background.
- **Link Strong** ({colors.link-strong}) #0044af: text on the lime announcement bar.

### Neutrals (from `--DWG__TEMP__color__brand__*`)
- **Coconut** #f7f5f2 (300 #faf9f7, 500 #f2eee8, 600 #eee9e2): warm off-white bands, and text on dark bands.
- **Graphite** #1e1919 (200 #2b2929, 300 #242121, 500 #161313): dark bands and primary text on light bands.
- **Ink Muted**: rgba(82,74,62,0.82), a warm brown-gray used for secondary copy.
- **Overlay**: rgba(84,74,68,.5), the utility overlay variable.

### Accents
- **Lime** #dff29f: announcement bar.
- **Pink** #cd2f7b: small inline accents (3 text nodes on the page).
- **Navy Slate** #283750 and **Mist Blue** #b4c8e1: illustration and product-panel backdrops.

## Typography

| Token | Family | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| display-xl | Sharp Grotesk | 66.24px | 500 | 71.54px | -0.99px | Hero H1 |
| display-md | Sharp Grotesk | 32px | 500 | 32px | -0.4px | Section H2 |
| headline | Sharp Grotesk | 26px | 500 | 33.8px | normal | Feature-row H2 |
| card-title | Sharp Grotesk | 18px | 500 | 21.6px | normal | Card / quote H3 |
| subhead | Atlas Grotesk | 20px | 500 | 24px | normal | Logo-strip H2, integration names |
| body-lg | Atlas Grotesk | 20px | 400 | 30px | normal | Lead paragraphs |
| body | Atlas Grotesk | 16px | 400 | 24px | normal | Default paragraph (most common) |
| body-sm | Atlas Grotesk | 14px | 400 | 21px | normal | Fine print |
| button | Atlas Grotesk | 16px | 500 | 19.2px | normal | CTA labels |

Only the hero and the 32px section heads have negative tracking; everything else is set at normal. Atlas Grotesk 700 appears on only a few nodes.

## Layout

- Content max-width: 1344px (the most common container), inside a 1440px frame.
- Text columns cap at 780px / 776px / 568px.
- Sticky top nav: 72px tall, white.
- The full home page is about 10,400px tall at 1440px wide.

## Elevation & Depth

Almost flat. Only one box-shadow was found on the page: `0 16px 32px rgba(0,0,0,0.1)`, on a floating product mock. Depth comes from the color bands and from product screenshots.

## Shapes

| Token | Value | Use |
|---|---|---|
| md | 8px | Nav primary button |
| lg | 12px | Media tiles |
| xl | 16px | Outlined section CTAs, cards |
| pill | 100px / 999px | Small chips |

Organic blob masks (asymmetric `border-radius` percentages, e.g. `56% 44% 41% 59% / 54% 60% 40% 46%`) crop the circular people photos.

## Components

- **button-primary**: #0061fe fill, coconut text, 2px #0061fe border, 8px radius, 8px 24px padding, ~39px tall. In the nav.
- **button-outline-dark / -light**: transparent, 2px border in the text color (graphite on light bands, coconut on dark), 16px radius, 16px 24px padding, ~55px tall ("Learn more", "Try Dropbox free").
- **button-outline-hero**: white 2px border on the hero blue, 16px radius, 24px padding, ~71px tall.
- **announcement-bar**: lime band above the nav with blue 500-weight link text and an arrow.
- **top-nav**: wordmark, Solutions/Products dropdowns, Business, Pricing; Contact sales / Get app / Sign up / Log in plus the blue button on the right.
- **footer**: black, six link columns in coconut, social icons, language selector.

## Do's and Don'ts

- Do alternate full-bleed bands (blue, graphite, white, coconut) to separate stories.
- Do keep #0061fe for the main action; use outlined 16px boxes for section CTAs.
- Do use warm neutrals (coconut, graphite), not cool grays.
- Don't add shadows to cards; the system is flat.
- Don't set body copy in Sharp Grotesk; it is for headings.

## Known Gaps

- Captured at desktop 1440px only; responsive breakpoints were not measured.
- Hover and focus states were not captured.
- No form inputs were present on the home page.
