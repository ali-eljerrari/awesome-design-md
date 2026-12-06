---
version: alpha
name: Trello-design-analysis
description: "Atlassian-era Trello marketing page in Charlie Display (500) and Charlie Text (400) with navy ink (#091e42 / #172b4d). The action color is Atlassian Blue (#0065ff) on 4.8px-rounded buttons. One full-bleed blue band (#0065ff) holds the 'From message to action' story, on top of light gray (#f4f5f7) hero and CTA sections."

colors:
  primary: "#0065ff"
  on-primary: "#ffffff"
  link: "#0052cc"
  blue-dark: "#0747a6"
  blue-tint: "#deebff"
  ink: "#091e42"
  ink-2: "#172b4d"
  heading-token: "#101214"
  body-token: "#292a2e"
  canvas: "#ffffff"
  surface: "#f4f5f7"
  surface-2: "#fafbfc"
  tab-active: "#efefef"
  tab-indicator: "#00c7e5"
  hairline: "#dfe1e6"
  footer: "#172b4d"

typography:
  display-xl:
    fontFamily: Charlie Display
    fontSize: 48px
    fontWeight: 500
    lineHeight: 60px
  display-md:
    fontFamily: Charlie Display
    fontSize: 36px
    fontWeight: 500
    lineHeight: 48px
  headline:
    fontFamily: Charlie Display
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
  card-title:
    fontFamily: Charlie Display
    fontSize: 20px
    fontWeight: 500
    lineHeight: 24px
  eyebrow:
    fontFamily: Charlie Display
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px
  lead:
    fontFamily: Charlie Text
    fontSize: 20px
    fontWeight: 400
    lineHeight: 30px
  body:
    fontFamily: Charlie Text
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  caption:
    fontFamily: Charlie Text
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  button:
    fontFamily: Charlie Text
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px

rounded:
  sm: 4px
  md: 4.8px
  lg: 8px
  full: 50%

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 11.2px 16px 12.8px
    height: 50px
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.link}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 11.2px 16px 12.8px
    border: 1px solid {colors.primary}
  nav-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    fontSize: 19.2px
    padding: 8px 24px
    height: 60px
  email-input:
    backgroundColor: "{colors.canvas}"
    textColor: "#000000"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 11.2px 12px 12.8px
    border: 1px solid {colors.hairline}
  feature-tab:
    backgroundColor: transparent
    activeBackground: "{colors.tab-active}"
    indicator: "{colors.tab-indicator}"
    typography: "{typography.lead}"
    rounded: "{rounded.md}"
    padding: 16px 16px 16px 24px
  stat-card:
    backgroundColor: "{colors.blue-dark}"
    textColor: "#ffffff"
    typography: "{typography.display-md}"
---

## Overview

Trello's homepage follows Atlassian's marketing system. Type is the **Charlie** family: Charlie Display at 500 for headings and Charlie Text at 400 for body. Ink is Atlassian navy (#091e42 / #172b4d), and the action color is **Atlassian Blue #0065ff**.

The hero is a light gray band (#f4f5f7) with "Capture, organize, and tackle your to-dos from anywhere." at 48px. Beside it are an inline email field and a blue "Sign up – it's free!" button, with a phone mockup on the right. Below, a feature selector (Inbox / Boards / Planner) uses tall tab cards; the active one is filled #efefef with a cyan #00c7e5 left bar. A full-bleed **#0065ff band** carries "From message to action" with white cards. The page ends with a #0747a6 testimonial and stat carousel, a light gray "Get started with Trello today" CTA and a navy #172b4d footer.

**Key Characteristics:**
- Atlassian Blue #0065ff for buttons, the brand band and outlined secondary borders.
- Small 4.8px radius on buttons, inputs and tabs (0.3em at the 16px base).
- Charlie Display 500 headings; no bold display type.
- Body base is 20px on `<body>`, with paragraphs mostly at 16/24.

## Colors

> Source: trello.com home, measured with Playwright (computed styles, `:root` custom properties, `::after` pseudo-elements) at 1440px.

- **Atlassian Blue** #0065ff: primary buttons, brand band, secondary button borders.
- **Link Blue** #0052cc: secondary button text and links.
- **Blue Dark** #0747a6: testimonial and stat panels. **Blue Tint** #deebff: light highlights.
- **Navy Ink** #091e42 (body color), #172b4d (nav text, footer background).
- **Root tokens**: `--wac-color-heading` #101214, `--wac-color-body` #292a2e.
- **Surfaces**: #f4f5f7 (hero, CTA band), #fafbfc, white.
- **Active tab**: #efefef fill with a #00c7e5 4.8px-radius left indicator (`::after`).
- **Hairline** #dfe1e6: input borders.

## Typography

| Token | Family | Size | Weight | Line height | Use |
|---|---|---|---|---|---|
| display-xl | Charlie Display | 48px | 500 | 60px | Hero H1 |
| display-md | Charlie Display | 36px | 500 | 48px | Section H2, stat quotes |
| headline | Charlie Display | 24px | 500 | 32px | H3 (Integrations…) |
| card-title | Charlie Display | 20px | 500 | 24px | Tab card titles |
| eyebrow | Charlie Display | 16px | 500 | 20px | Uppercase labels ("EMAIL MAGIC") |
| lead | Charlie Text | 20px | 400 | 30px | Tab descriptions, intros |
| body | Charlie Text | 16px | 400 | 24px | Default paragraphs |
| caption | Charlie Text | 12px | 400 | 16px | Footer, fine print |

The font stacks fall back to `--atlassian-recommended-system-fonts` (-apple-system, Segoe UI, Roboto…).

## Layout

- Containers: 1140px (most common) and 1320px.
- Fixed header with a 60px-tall nav CTA block.
- The page is about 4,900px tall: hero, feature tabs, blue band, integration cards, stat carousel, CTA band, footer.

## Elevation & Depth

- Floating cards: `0 8px 16px rgba(9,30,66,0.15)`.
- Small raised elements: `0 3px 5px rgba(9,30,66,0.2), 0 0 1px rgba(9,30,66,0.31)` (Atlassian elevation).

## Shapes

| Token | Value | Use |
|---|---|---|
| sm | 4px | Small chips |
| md | 4.8px | Buttons, inputs, feature tabs (most common) |
| lg | 8px | Cards and media |
| full | 50% | Avatars, carousel dots |

## Components

- **button-primary**: #0065ff, white 16px text, 4.8px radius, 11.2px 16px 12.8px padding, 50px tall.
- **button-secondary**: white with a 1px #0065ff border and #0052cc text ("Browse Integrations").
- **nav-cta**: "Get Trello for free", a full-height 60px #0065ff block at 19.2px.
- **email-input**: white, 1px #dfe1e6 border, 4.8px radius, 50px tall, paired inline with the primary button.
- **feature-tab**: tall tab card, 20px/30px description, 16px 16px 16px 24px padding; active is #efefef with a cyan left bar.
- **stat-card**: #0747a6 panel with white 36px Charlie Display stat statements.

## Do's and Don'ts

- Do use #0065ff for every primary action, with white text.
- Do keep corners tight (4.8px). This is not a pill system.
- Do use navy (#091e42 / #172b4d) for text instead of black.
- Don't bold headings past 500.
- Don't add color beyond blue, navy, gray and the cyan tab indicator.

## Known Gaps

- Desktop 1440px only. Hover and focus states were not captured.
- Board, list and card colors inside the product mockups are images, not CSS.
