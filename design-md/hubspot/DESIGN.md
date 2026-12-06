---
version: alpha
name: HubSpot-design-analysis
description: "HubSpot's 2025 brand on a warm cream canvas (#fcfcfa). Display type is HubSpot Serif at weight 300, and UI and body are HubSpot Sans (300/500). Primary CTAs are near-black (#1f1f1f) 12px-rounded buttons with cream text. A peach band (#fcded2), deep-teal bands (#042729 / #061c1d) and the signature orange (#ff4800 in the palette) add color. The root CSS exposes a full 16-step ramp per hue."

colors:
  primary: "#1f1f1f"
  on-primary: "#f8f5ee"
  ink: "#1f1f1f"
  ink-muted: "#0000009e"
  canvas: "#fcfcfa"
  surface: "#ffffff"
  cream-03: "#f8f5ee"
  peach-band: "#fcded2"
  teal-13: "#042729"
  teal-14: "#061c1d"
  orange-08: "#ff4800"
  orange-07: "#ff7d4c"
  orange-09: "#c93700"
  red-08: "#ff3842"
  yellow-06: "#eeb117"
  sage-08: "#548b62"
  teal-08: "#459195"
  neutral-01: "#f8f7f6"
  neutral-04: "#e7e5e4"
  neutral-08: "#676565"
  hairline: "#0000001c"
  on-dark-muted: "#ffffff9e"

typography:
  display-xl:
    fontFamily: HubSpot Serif
    fontSize: 65px
    fontWeight: 300
    lineHeight: 78px
  display-lg:
    fontFamily: HubSpot Serif
    fontSize: 48px
    fontWeight: 300
    lineHeight: 55.4px
  display-md:
    fontFamily: HubSpot Serif
    fontSize: 40px
    fontWeight: 300
    lineHeight: 44px
  display-sm:
    fontFamily: HubSpot Serif
    fontSize: 28px
    fontWeight: 300
    lineHeight: 30.8px
  card-title:
    fontFamily: HubSpot Sans
    fontSize: 24px
    fontWeight: 500
    lineHeight: 34px
  eyebrow:
    fontFamily: HubSpot Sans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 28px
  body-lg:
    fontFamily: HubSpot Sans
    fontSize: 16px
    fontWeight: 300
    lineHeight: 28px
  body:
    fontFamily: HubSpot Sans
    fontSize: 14px
    fontWeight: 300
    lineHeight: 22px
  button:
    fontFamily: HubSpot Sans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
  button-sm:
    fontFamily: HubSpot Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px

rounded:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  full: 50%

spacing:
  gap-xs: 8px
  gap-sm: 16px
  gap-md: 24px
  gap-lg: 32px
  section-sm: 24px
  section-md: 40px
  section-lg: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 9px 24px
    height: 42px
  button-primary-lg:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 11px 28px
    height: 46px
  button-secondary:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    border: 1.5px inset {colors.ink}
  button-on-dark:
    backgroundColor: "{colors.cream-03}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 11px 28px
  product-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  segment-tab:
    textColor: "{colors.ink}"
    inactiveColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    padding: 8px 16px 4px
  top-nav:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    height: 128px
---

## Overview

HubSpot's homepage uses the **2025 brand system**. The canvas is warm cream (#fcfcfa, `--hubspot-2025-cream-01`, the body background) with white stages. Text is near-black #1f1f1f (`neutral-13`). Headlines are set in **HubSpot Serif at weight 300**, a light, literary serif: "Build demand, win deals, and delight customers — all on one platform." at 65px. All UI and body text is **HubSpot Sans** at 300 for reading and 500 for labels and buttons.

Buttons are **near-black with cream text** (#1f1f1f / #f8f5ee) and a 12px radius. On dark bands they invert to cream with black text. Color comes in bands:
- a three-photo hero strip
- a **peach** #fcded2 AI-agents section
- a **deep teal** #042729 closing CTA, then a #1f1f1f footer
- teal #061c1d cards for the "Market, sell, and serve" panel

The brand orange #ff4800 (`orange-08`) is in the palette but used sparingly: on the sprocket logo and small icons.

**Key Characteristics:**
- Light serif display (300) over light sans body (300).
- Monochrome CTAs (black on light, cream on dark) instead of orange buttons.
- Warm neutrals: cream ramp 01–16 and a warm gray "neutral" ramp.
- 16px cards with 1px black hairlines at 11%.

## Colors

> Source: hubspot.com home, measured with Playwright (computed styles and `:root` `--hubspot-2025-*` custom properties) at 1440px.

### In use on the page
- **Ink / Primary** #1f1f1f: text, primary buttons, footer.
- **Cream** #fcfcfa (canvas), #f8f5ee (`cream-03`: button text on black, the button on dark, text on dark).
- **Peach band** #fcded2. **Teal bands** #042729 (`teal-13`), #061c1d (`teal-14`).
- **Muted** black at 62% (inactive tabs); white at 62% on dark.
- **Hairline**: black at 11%.

### Palette ramps (root variables, 01 = lightest, 16 = darkest)
- **Orange**: 06 #ffa581 · 07 #ff7d4c · **08 #ff4800** · 09 #c93700 · 10 #9f2800
- **Red**: 07 #ff7b70 · 08 #ff3842 · 09 #d9002b · 10 #ac0020
- **Yellow**: 05 #fccb57 · 06 #eeb117 · 07 #d39913
- **Sage**: 06 #9cbaa4 · 08 #548b62 · 10 #1b582a
- **Teal**: 04 #b2e9eb · 08 #459195 · 13 #042729 · 14 #061c1d
- **Cream**: 01 #fcfcfa · 03 #f8f5ee · 05 #ece6d9 · 09 #bcaf8d
- **Neutral**: 01 #f8f7f6 · 04 #e7e5e4 · 08 #676565 · 13 #1f1f1f · 16 #141414

## Typography

| Token | Family | Size | Weight | Line height | Use |
|---|---|---|---|---|---|
| display-xl | HubSpot Serif | 65px | 300 | 78px | Hero H1 |
| display-lg | HubSpot Serif | 48px | 300 | 55.4px | Closing CTA H2 |
| display-md | HubSpot Serif | 40px | 300 | 44px | Section H2 (also 40/44 at 500 for pull quotes) |
| display-sm | HubSpot Serif | 28px | 300 | 30.8px | Panel H2 |
| card-title | HubSpot Sans | 24px | 500 | 34px | Agent and feature H3 |
| eyebrow | HubSpot Sans | 18px | 500 | 28px | Hub names, "TRUSTED BY 311,000+" |
| body-lg | HubSpot Sans | 16px | 300 | 28px | Lead copy |
| body | HubSpot Sans | 14px | 300 | 22px | Card copy (most common) |
| button | HubSpot Sans | 16–17px | 500 | 24px | CTAs |
| button-sm | HubSpot Sans | 14px | 500 | 20px | Nav CTA |

Fallback for the sans is Lexend Deca. No negative tracking was measured.

## Layout

- Content widths: `--cl-content-max-width-default` 1080px, `-lg` 1220px (most used), enhanced layout 1460px.
- Section padding: 16, 24, 40, 64px. Block gaps: 8, 16, 24, 32px. Tile gaps: 8, 12, 16, 24px.
- The header is 128px including the utility row; `--global-nav-header-height` is 56px.
- The page is about 6,600px tall.

## Elevation & Depth

- Secondary buttons: 1.5px inset ring in #1f1f1f (cream on dark).
- Card lift: `0 2px 4px rgba(33,51,67,0.12)`.
- Modal and chat: `0 8px 28px rgba(0,0,0,0.28)`.
- `--cl-card-border-width` is 0. Cards rely on fills and hairlines.

## Shapes

| Token | Value | Use |
|---|---|---|
| xs | 4px | Inputs |
| sm | 8px | Small panels |
| md | 12px | All buttons, skip link |
| lg | 16px | Cards (most common) |
| full | 50% | Carousel controls (48px and 32px circles) |

## Components

- **button-primary**: #1f1f1f, #f8f5ee 16px/500 text, 12px radius, 9px 24px padding, 42px tall ("Get a demo"). There is a larger 46px variant at 17px with 11px 28px padding.
- **button-secondary**: transparent with a 1.5px inset #1f1f1f ring ("Get started free").
- **button-on-dark**: #f8f5ee with #1f1f1f text on teal and black bands.
- **segment-tab**: text tabs (Enterprise / Mid-Sized / Small Business); inactive at 62% black.
- **product-card**: white 16px card per Hub with an icon, 18px/500 title, 14px/300 bullets and a "Learn more" link.
- **Carousel controls**: white circles, 48px and 32px.

## Do's and Don'ts

- Do set headlines in HubSpot Serif 300, never bold.
- Do keep CTAs monochrome: black on light, cream on dark.
- Do use the cream and neutral ramps for surfaces instead of pure gray.
- Don't fill large areas with orange #ff4800; it is an accent.
- Don't use cool blue-grays; the palette is warm.

## Known Gaps

- Desktop 1440px only. Hover states, high-contrast mode and the remaining green ramp steps were not captured.
