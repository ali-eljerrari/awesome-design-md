---
version: alpha
name: Calendly-design-analysis
description: "A warm off-white canvas (#fcfbf8) with deep navy ink (#071a31). The hero sits on a soft blue-to-pink gradient panel. Three type families are used: Calendly Sans for big display (72px/500, -2px tracking), Wulkan Text for editorial H2s, and Geist for UI and body. CTAs are navy 20px-rounded buttons. Feature tiles are very round (24–64px) on pastel fills."

colors:
  primary: "#071a31"
  on-primary: "#fcfbf8"
  ink: "#071a31"
  ink-muted: "#5f6d77"
  ink-strong: "#3d464e"
  canvas: "#fcfbf8"
  surface: "#ffffff"
  surface-warm: "#f5f3ee"
  surface-gray: "#e4e6e9"
  accent-blue: "#6bb1ff"
  tint-blue: "#c3dffe"
  tint-lime: "#f2f8de"
  tint-mint: "#baf0ec"
  tint-lavender: "#d4c2ff"
  dark-border: "#0c2d54"
  on-dark-muted: "#fcfbf8b2"

typography:
  display-xl:
    fontFamily: Calendly Sans
    fontSize: 72px
    fontWeight: 500
    lineHeight: 79.2px
    letterSpacing: -2px
  display-lg:
    fontFamily: Calendly Sans
    fontSize: 60px
    fontWeight: 500
    lineHeight: 66px
    letterSpacing: -2px
  editorial:
    fontFamily: Wulkan Text
    fontSize: 48px
    fontWeight: 500
    lineHeight: 52.8px
    letterSpacing: -2px
  stat:
    fontFamily: Calendly Sans
    fontSize: 36px
    fontWeight: 500
    lineHeight: 39.6px
    letterSpacing: -1px
  headline:
    fontFamily: Geist
    fontSize: 36px
    fontWeight: 500
    lineHeight: 39.6px
    letterSpacing: -1px
  card-title:
    fontFamily: Calendly Sans
    fontSize: 28px
    fontWeight: 500
    lineHeight: 33.6px
  quote:
    fontFamily: Wulkan Text
    fontSize: 28px
    fontWeight: 500
    lineHeight: 33.6px
  lead:
    fontFamily: Calendly Sans
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: 400
    lineHeight: 25.2px
  body:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 400
    lineHeight: 22.4px
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 400
    lineHeight: 19.6px
  button:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 500
    lineHeight: 22.4px

rounded:
  xs: 4px
  sm: 8px
  md: 12px
  nav: 16px
  button: 20px
  card: 24px
  card-lg: 48px
  card-xl: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: 12px 20px
    height: 50px
  button-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: 12px 20px
    height: 50px
  nav-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.nav}"
    padding: 12px 16px
    height: 48px
  nav-login:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.nav}"
    padding: 12px 16px
    border: 1px solid {colors.ink}
  integration-card:
    backgroundColor: "{colors.surface-warm}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card-lg}"
    padding: 24px
  feature-tab-card:
    rounded: "{rounded.button}"
    padding: 32px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    height: 68px
---

## Overview

Calendly's page is a warm off-white sheet (`{colors.canvas}` #fcfbf8, also the body background) with deep navy ink (#071a31) and soft pastel accents. The hero is a large rounded panel with a blue-to-violet-to-pink gradient. It holds the white headline "All the work around meetings, handled.", Google and Microsoft sign-up buttons, and a floating product card. A matching gradient panel returns near the bottom of the page above "Connect Calendly with your favorite tools".

The typography has three layers:
- **Calendly Sans** (500) for big display: 72px hero, 60px section heads, 36px stat titles. Tracking is -2px at the large sizes.
- **Wulkan Text** (500) for editorial H2s ("A better way to book your meetings") and 28px quotes.
- **Geist** for UI and body: 400/500, with 600 for emphasis.

**Key Characteristics:**
- Warm off-white canvas (#fcfbf8) with navy text, buttons and the dark band.
- Navy buttons with 20px corners (16px in the nav); off-white buttons on the gradient hero.
- Very round tiles: 24px (most common), 48px and 64px.
- Pastel product tints: blue #c3dffe, lime #f2f8de, mint #baf0ec, lavender #d4c2ff, plus accent blue #6bb1ff.

## Colors

> Source: calendly.com home, measured with Playwright (computed styles) at 1440px.

- **Navy** #071a31: H2/H3 text, primary buttons, the dark testimonial band ("Real customers. Real results.") and the footer.
- **Off-white** #fcfbf8: canvas and nav; text and the light button on dark backgrounds. At 70% it is footer link text; at 10% it is the dividers on navy.
- **Muted text** #5f6d77, **strong body** #3d464e.
- **Surfaces**: white #ffffff cards, warm #f5f3ee integration cards, gray #e4e6e9.
- **Pastels**: #c3dffe, #f2f8de, #baf0ec, #d4c2ff; **accent blue** #6bb1ff.
- **Hairlines**: navy at 5% on light, #0c2d54 on dark.

## Typography

| Token | Family | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| display-xl | Calendly Sans | 72px | 500 | 79.2px | -2px | Hero H1 |
| display-lg | Calendly Sans | 60px | 500 | 66px | -2px | Section H2 |
| editorial | Wulkan Text | 48px | 500 | 52.8px | -2px | Editorial H2 |
| stat | Calendly Sans | 36px | 500 | 39.6px | -1px | Results H3 ("100% attendance rate") |
| headline | Geist | 36px | 500 | 39.6px | -1px | Feature H2 |
| card-title | Calendly Sans | 28px | 500 | 33.6px | normal | Tab card H3 ("Book", "Prep") |
| quote | Wulkan Text | 28px | 500 | 33.6px | normal | Testimonials |
| lead | Calendly Sans | 20px | 500 | 28px | normal | Lead paragraphs |
| body-lg | Geist | 18px | 400 | 25.2px | normal | Intros |
| body | Geist | 16px | 400 | 22.4px | normal | Default copy |
| body-sm | Geist | 14px | 400–500 | 19.6px | normal | Nav, small copy |
| button | Geist | 16px | 500 | 22.4px | normal | CTAs |

## Layout

- Container 1280px. Text columns are 516px (the most common max-width) and 640/672px.
- Sticky 68px nav on the canvas color.
- The page is about 11,300px tall. Sections are tall and alternate text-left and media-right.

## Elevation & Depth

- Floating product cards: three stacked shadows, `0 4px 5px`, `0 10px 15px` and `0 40px 50px`, in rgba(95,109,119) at .04/.04/.1.
- One overlay card: `0 20px 48px -12px rgba(11,53,88,0.16)`.
- Most surfaces are flat. Separation comes from pastel fills and round corners.

## Shapes

| Token | Value | Use |
|---|---|---|
| xs | 4px | Small controls |
| sm / md | 8px / 12px | Chips, small media |
| nav | 16px | Nav buttons (48px tall) |
| button | 20px | Primary CTAs, feature tab cards |
| card | 24px | Most cards (65 elements) |
| card-lg | 48px | Integration cards, large panels |
| card-xl | 64px | Hero and gradient panels |

## Components

- **button-primary**: navy, off-white 16px/500 text, 20px radius, 12px 20px padding, 50px tall ("Start for free").
- **button-light**: off-white button on the gradient hero ("Sign up with Google").
- **nav-cta / nav-login**: 48px-tall nav buttons with 16px radius; the login button is outlined with a 1px navy border.
- **feature-tab-card**: tall expandable tabs (Book, Prep, Capture, Follow up) with 20px radius and 32px padding.
- **integration-card**: #f5f3ee, 48px radius, 24px padding, logo plus title plus description.
- **Footer**: navy with off-white text at 70% and 10% dividers.

## Do's and Don'ts

- Do keep the off-white #fcfbf8 canvas, not pure white.
- Do use Calendly Sans for display, Wulkan Text for editorial moments and Geist for everything else.
- Do round generously (24px and up for cards).
- Don't introduce saturated accent fills; the palette stays pastel plus navy.
- Don't use pure black text; use #071a31.

## Known Gaps

- Desktop 1440px only. Hover states and the exact stops of the gradient images were not extracted (they are image or background-image assets).
