---
version: alpha
name: Asana-design-analysis
description: "A monochrome, light-weight marketing page set entirely in TWK Lausanne. The hero H1 is 102px at weight 300 with tight negative tracking. The page is white with near-black (#0d0d0d) pill CTAs and charcoal (#3d3d3d) and black bands for product showcases. Color comes from product illustrations and one pastel pink (#ffc9ff) selected-tab chip, not from the chrome."

colors:
  primary: "#0d0d0d"
  on-primary: "#ffffff"
  ink: "#0d0d0d"
  ink-hero: "#0d0e10"
  ink-muted: "#6e6e6e"
  canvas: "#ffffff"
  surface-soft: "#fafafa"
  surface-muted: "#f3f3f3"
  hairline: "#e7e7e7"
  hairline-input: "#cfcfcf"
  band-charcoal: "#3d3d3d"
  band-black: "#0d0d0d"
  accent-pink: "#ffc9ff"
  brand-coral: "#f06a6a"
  gray-1: "#f6f8f9"
  gray-4: "#d5dce0"
  gray-8: "#646f79"
  gray-10: "#151b26"

typography:
  display-xl:
    fontFamily: TWK Lausanne
    fontSize: 102px
    fontWeight: 300
    lineHeight: 91.8px
    letterSpacing: -2.55px
  display-lg:
    fontFamily: TWK Lausanne
    fontSize: 54px
    fontWeight: 300
    lineHeight: 54px
    letterSpacing: -1.08px
  headline:
    fontFamily: TWK Lausanne
    fontSize: 30px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 0
  lead:
    fontFamily: TWK Lausanne
    fontSize: 26px
    fontWeight: 300
    lineHeight: 33.8px
    letterSpacing: 0
  card-title:
    fontFamily: TWK Lausanne
    fontSize: 24px
    fontWeight: 500
    lineHeight: 28.8px
    letterSpacing: 0
  body-lg:
    fontFamily: TWK Lausanne
    fontSize: 20px
    fontWeight: 300
    lineHeight: 30px
    letterSpacing: 0
  body:
    fontFamily: TWK Lausanne
    fontSize: 16px
    fontWeight: 300
    lineHeight: 24px
    letterSpacing: 0
  caption:
    fontFamily: TWK Lausanne
    fontSize: 13px
    fontWeight: 300
    lineHeight: 19.5px
    letterSpacing: 0
  eyebrow:
    fontFamily: TWK Lausanne
    fontSize: 13px
    fontWeight: 300
    lineHeight: 19.5px
    letterSpacing: 0.26px
  button:
    fontFamily: TWK Lausanne
    fontSize: 14px
    fontWeight: 500
    lineHeight: 21px
    letterSpacing: 0
  button-lg:
    fontFamily: TWK Lausanne
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0

rounded:
  xs: 3px
  sm: 4px
  md: 8px
  card: 10px
  lg: 16px
  xl: 20px
  tab: 64px
  pill: 100px
  full: 50%

spacing:
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 0 16px
    height: 44px
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 0 16px
    height: 44px
  button-primary-lg:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: 12px 32px
  button-ghost-lg:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: 16px 32px
  tab-selected:
    backgroundColor: "{colors.accent-pink}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.tab}"
    padding: 16px 32px
  tab-default-dark:
    backgroundColor: "{colors.band-charcoal}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.tab}"
    padding: 16px 32px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 50px
  link-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-hero}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.card}"
    padding: 32px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    height: 68px
---

## Overview

Asana's homepage is almost colorless. It is white with #0d0d0d type, black pill buttons and two dark bands: charcoal `{colors.band-charcoal}` #3d3d3d and near-black #0d0d0d. The dark bands frame product UI. Color comes from the illustrations (AI-teammate avatars, connector lines, labeled sticky tags) and from one pastel-pink selected tab (`{colors.accent-pink}` #ffc9ff).

The typographic signature is **TWK Lausanne at weight 300** for display and body. The hero "Supercharge your teams with AI" is set at 102px with a 0.9 line height and -2.55px tracking. Weight 500 is kept for buttons, nav and card titles.

**Key Characteristics:**
- One family (TWK Lausanne) at three weights: 300 for reading, 400 for mid heads, 500 for UI.
- Black pill CTAs (`{rounded.pill}` 100px) with a white outlined pill as the secondary action.
- White canvas with charcoal and black product-showcase bands.
- The sign-up form sits in the hero: Google/Microsoft pill buttons, an email field and a black "Continue" pill.

## Colors

> Source: asana.com home, measured with Playwright (computed styles and `:root` custom properties) at 1440px.

- **Ink / Primary** #0d0d0d: headlines, body text, primary button fill, black band.
- **Ink Hero** #0d0e10: hero H1 and link cards (also `--darkmode-button-text-primary`).
- **Ink Muted** #6e6e6e: eyebrows (H6) and secondary text; also the border on the large ghost pill.
- **Surface Soft** #fafafa, **Surface Muted** #f3f3f3: subtle fills and the most common borders.
- **Hairline** #e7e7e7, **Input Border** #cfcfcf.
- **Charcoal Band** #3d3d3d: dark product band and the unselected tab pills on it.
- **Accent Pink** #ffc9ff: selected product tab.
- **Brand Coral** #f06a6a: defined as `--darkmode-button-primary-hover`. The logo dots use the coral family.
- **Legacy gray scale** in `:root` (`--gray-1` #f6f8f9 … `--gray-10` #151b26): the body `color` resolves to `--gray-8` #646f79.

## Typography

| Token | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| display-xl | 102px | 300 | 91.8px | -2.55px | Hero H1 |
| display-lg | 54px | 300 | 54px | -1.08px | Section H2 |
| headline | 30px | 400 | 36px | normal | H4 ("85% of Fortune 100…", "Try the Asana demo") |
| lead | 26px | 300 | 33.8px | normal | Large quote copy |
| card-title | 24px | 500 | 28.8px | normal | H5 accordion titles |
| body-lg | 20px | 300 | 30px | normal | Hero subhead, intros |
| body | 16px | 300 | 24px | normal | Paragraphs |
| caption | 13px | 300 | 19.5px | normal | Card body (the most common paragraph size) |
| eyebrow | 13px | 300 | 19.5px | 0.26px | H6 labels like "Skills" |
| button | 14px | 500 | 21px | normal | Nav and header buttons |
| button-lg | 16px | 500 | 24px | normal | Section CTAs and tabs |

All text is TWK Lausanne (fallback `Helvetica Neue, Helvetica, sans-serif`).

## Layout

- Main container: 1312px inside a 1440px frame. Hero copy and form column: 520px.
- Sticky nav, 68px tall.
- The full page is about 8,400px tall, in roughly ten stacked `<section>`s plus the footer.

## Elevation & Depth

- Floating hero tags and cards: `0 2px 8px rgba(0,0,0,0.15)`.
- Large product frame: `0 50px 60px rgba(36,50,66,0.15)`, using `--shadow-color` rgb(36,50,66).
- An inset 1px #0d0d0d ring is used once, as an outline.

## Shapes

| Token | Value | Use |
|---|---|---|
| xs | 3px | `--border-radius`, small toggles |
| sm | 4px | Text input |
| md | 8px | Cards; 8px 8px 0 0 tops on product frames |
| card | 10px | Link cards ("Try the Asana demo") |
| lg / xl | 16px / 20px | Panels |
| tab | 64px | Product tab pills |
| pill | 100px | All buttons |
| full | 50% | Avatars |

## Components

- **button-primary**: #0d0d0d pill, white 14/500 text, 44px tall ("Get started" in the nav).
- **button-secondary**: white pill with a 1px #0d0d0d ring ("Contact sales").
- **button-primary-lg**: black pill, 12px 32px padding, 50px tall ("Continue" in the hero form).
- **button-ghost-lg**: #fafafa pill, 1px #6e6e6e border, 16px 32px padding ("Explore AI Teammates").
- **tab-selected / tab-default-dark**: 64px-radius tabs on the black band; the selected tab is pink #ffc9ff with dark text, the others are charcoal #3d3d3d with white text.
- **text-input**: white, 1px #cfcfcf border, 4px radius, 12px 16px padding, 16px/300 text, 50px tall.
- **link-card**: white 10px-radius card with 32px padding, a title, a subline and a round black arrow button.

## Do's and Don'ts

- Do set display type light (300) and large, with tight negative tracking.
- Do keep the chrome black, white and gray; let illustrations carry the color.
- Do use full pills for every button.
- Don't use the pastel pink for anything except selection.
- Don't use heavy weights; nothing on the page goes above 500.

## Known Gaps

- Desktop 1440px only. Hover and focus states and responsive behavior were not captured.
- The coral brand color appears only as a dark-mode hover variable and in the logo; it is not used on light-mode marketing chrome.
