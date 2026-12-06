---
version: alpha
name: Twilio-design-analysis
description: "A deep-navy (#000d25) developer-platform page under a white sticky header. Headlines are Whitney SSm at weight 700 with negative tracking. Body is Whitney SSm 400 on a 28px line. The action color is a saturated blue (#1866ee) on pill buttons. Twilio red (#ef223a) is kept for the logo, metric numbers and a few highlights. Cards are 10–20px-rounded navy panels holding product UI."

colors:
  primary: "#1866ee"
  on-primary: "#ffffff"
  link: "#0263e0"
  brand-red: "#ef223a"
  canvas-dark: "#000d25"
  surface-dark: "#191f36"
  surface-ink: "#0d122b"
  canvas-light: "#ffffff"
  utility-bar: "#f3f4f7"
  cookie-bg: "#e8e8e8"
  ink-light: "#ffffff"
  ink-light-muted: "#cacdd8"
  ink-dark: "#000d25"
  ink-dark-muted: "#565b73"
  hairline-light: "#dde0e6"

typography:
  display-xl:
    fontFamily: Whitney SSm
    fontSize: 56px
    fontWeight: 700
    lineHeight: 66px
    letterSpacing: -1.68px
  display-md:
    fontFamily: Whitney SSm
    fontSize: 40px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.8px
  lead:
    fontFamily: Whitney SSm
    fontSize: 28px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 0
  card-title:
    fontFamily: Whitney SSm
    fontSize: 20px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0
  subhead:
    fontFamily: Whitney SSm
    fontSize: 20px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0
  body:
    fontFamily: Whitney SSm
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  body-sm:
    fontFamily: Whitney SSm
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  caption:
    fontFamily: Whitney SSm
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0
  button:
    fontFamily: Whitney SSm
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0
  stat:
    fontFamily: Buffalo
    fontWeight: 400

rounded:
  xs: 2px
  sm: 4px
  md: 10px
  lg: 20px
  pill: 50px

spacing:
  sm: 8px
  md: 16px
  lg: 24px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 24px
    height: 40px
  button-primary-sm:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 6px 24px
    height: 36px
  button-outline:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 6px 24px
  feature-card:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-light}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
  top-nav:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink-dark}"
    typography: "{typography.body-sm}"
    height: 80px
  utility-bar:
    backgroundColor: "{colors.utility-bar}"
    textColor: "{colors.ink-dark}"
    typography: "{typography.caption}"
    height: 32px
---

## Overview

Twilio's homepage is a long navy page. Almost every section uses `{colors.canvas-dark}` #000d25, with lifted panels in `{colors.surface-dark}` #191f36. Above it is a fixed white header, 112px in total: a 32px gray utility bar (language, Support, Login) and an 80px main nav. The main nav holds the red Twilio logo, centered product menus and two pills: "Contact sales" outlined and "Start for free" filled.

Type is **Whitney SSm** throughout. Headlines are 700 with negative tracking (-3% at 56px). Body text has a generous 28px line height on 16px. A display face called **Buffalo** is loaded for the large metric numerals in the customer-story carousel ("150%", "1min"). Twilio red `{colors.brand-red}` #ef223a colors those metrics and the logo. The interactive blue `{colors.primary}` #1866ee is used for every button.

**Key Characteristics:**
- Dark navy canvas; the only white is the header and the cookie banner.
- One blue action color, on pill buttons (50px radius).
- Red appears only on the brand mark, metric numerals and small "New" tags.
- Product cards (navy panels with UI screenshots) sit in a 3-up grid with blue pill links underneath.

## Colors

> Source: twilio.com home, measured with Playwright (computed styles and `:root` custom properties) at 1440px.

- **Action Blue** #1866ee: "Start for free" and the card CTA pills. The outlined pill uses a 2px inset #1866ee ring.
- **Link Blue** #0263e0: inline links on light surfaces.
- **Twilio Red** #ef223a: logo and metric numbers (19 text nodes).
- **Navy Canvas** #000d25: section backgrounds and dark text on white.
- **Navy Surface** #191f36 and **Ink Navy** #0d122b: cards, and the cookie-banner buttons.
- **Light Text** #ffffff and **Muted Light Text** #cacdd8 (the most common body color on navy).
- **Muted Dark Text** #565b73: secondary text on white.
- **Utility Bar** #f3f4f7, with a 1px bottom rule in #dde0e6.

## Typography

| Token | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| display-xl | 56px | 700 | 66px | -1.68px | Hero H1 |
| display-md | 40px | 700 | 52px | -0.8px | Section H2 |
| lead | 28px | 400 | 36px | normal | Large statements |
| card-title | 20px | 700 | 32px | normal | Card H4 |
| subhead | 20px | 400 | 32px | normal | Hero subhead |
| body | 16px | 400 | 28px | normal | Default paragraph |
| body-sm | 14px | 400 | 20px | normal | Card descriptions, nav |
| caption | 12px | 400 | 18px | normal | Utility bar, fine print |
| button | 16px | 500 | 24px | normal | Pill labels |

The root type scale is defined in rem (`--font-size-00` 1rem … `--font-size-100` 5.6rem) on a 10px base, so 5.6rem = 56px. The root also sets `--font-weight-titles` to the "book" weight, but the computed heading weights were 700.

## Layout

- Container: 1200px (the most common max-width by far; 69 nodes), with 1400/1600px outer wrappers.
- Header: fixed, 32px utility bar plus 80px nav.
- The page is about 5,400px tall. Sections are hero, product grid, customer carousel, analyst stats (Gartner/Omdia/IDC cards), a closing CTA, then the footer.

## Elevation & Depth

Flat. The only shadows are inset 2px rings on outlined buttons (white on navy, blue on white) and a -1px inset bottom rule under the utility bar.

## Shapes

From `:root`: `--radius-small` 2px, `--radius-base` 4px, `--radius-large` 10px, `--radius-extra-large` 20px, `--radius-2x-large` 50px.

| Token | Value | Use |
|---|---|---|
| xs | 2px | Checkboxes |
| sm | 4px | Small tags |
| md | 10px | Product and stat cards (most common) |
| lg | 20px | Hero video frame, large media |
| pill | 50px | All buttons |

## Components

- **button-primary**: #1866ee pill, white 16/500 text, 8px 24px padding, 40px tall (36px in the header).
- **button-outline**: white pill with a 2px #1866ee inset ring and blue text ("Contact sales").
- **Text link CTA**: white text with a 2px underline ("Explore what's possible").
- **feature-card**: navy panel, 10px radius, product screenshot, 20/700 title, 14px muted body, blue pill CTA.
- **stat-card**: navy panel with a logo, a large red Buffalo numeral and a short claim.
- **cookie banner**: #e8e8e8 bar with square-cornered #0d122b buttons.

## Do's and Don'ts

- Do keep the body on #000d25 with #cacdd8 text.
- Do use blue pills for every action and keep red as brand and data emphasis.
- Do use generous body line height (1.75).
- Don't fill buttons with red.
- Don't round cards past 20px.

## Known Gaps

- Desktop 1440px only. Hover, focus and responsive behavior were not captured.
- Buffalo's exact sizes in the carousel were not isolated.
