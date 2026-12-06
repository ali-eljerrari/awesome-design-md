---
version: alpha
name: Duolingo-design-analysis
description: "A playful white and sky-blue page set entirely in bold rounded type (duolingo-sans 700, with the 'feather' display face for headlines). Feather Green (#58cc02) is the brand and action color. Buttons are tactile: 12px-rounded, uppercase, with a solid darker 'lip' shadow (0 4px 0 #58a700) that makes them look pressable. The page ends in a fully green footer, after a dark-navy (#100f3e) Super Duolingo band."

colors:
  primary: "#58cc02"
  primary-lip: "#58a700"
  on-primary: "#ffffff"
  secondary: "#1cb0f6"
  canvas: "#ffffff"
  sky: "#ddf4ff"
  super-navy: "#100f3e"
  super-ink: "#000437"
  ink: "#4b4b4b"
  ink-body: "#3c3c3c"
  ink-muted: "#777777"
  ink-subtle: "#afafaf"
  hairline: "#e5e5e5"
  navy-heading: "#042c60"
  footer-link: "#a5ed6e"
  footer-heading: "#d7ffb8"

typography:
  display-xl:
    fontFamily: feather
    fontSize: 64px
    fontWeight: 700
    lineHeight: normal
    letterSpacing: -1.28px
  display-lg:
    fontFamily: feather
    fontSize: 48px
    fontWeight: 700
    lineHeight: normal
    letterSpacing: 0
  headline:
    fontFamily: duolingo-sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: normal
    letterSpacing: 0
  body:
    fontFamily: duolingo-sans
    fontSize: 17px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  button:
    fontFamily: duolingo-sans
    fontSize: 15px
    fontWeight: 700
    lineHeight: normal
    letterSpacing: 0.8px

rounded:
  md: 12px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 50px
    shadow: 0 4px 0 #58a700
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.secondary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 50px
    border: 2px solid #e5e5e5
    shadow: 0 2px 0 #e5e5e5
  button-super:
    backgroundColor: "#ffffff"
    textColor: "{colors.super-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 50px
    shadow: 0 4px 0 rgba(255,255,255,0.5)
  store-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 9.5px 14px
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.footer-link}"
    typography: "{typography.button}"
---

## Overview

Duolingo's logged-out homepage is a full-height white hero. A cluster of characters and the owl sit on the left; on the right are the H1 "The most fun way to learn languages, chess, and more!" and two stacked buttons. A course carousel (flag icons with uppercase labels) sits on a hairline-bordered strip at the bottom of the hero. Below, the page turns light sky blue (`{colors.sky}` #ddf4ff). Each section is a lowercase green headline in the **feather** display face ("free. fun. effective.", "backed by science", "stay motivated", "personalized learning") paired with an illustration. A dark navy Super Duolingo band (`{colors.super-navy}` #100f3e) and a solid green footer close the page.

All interface type is **duolingo-sans** at 700 (128 of about 135 text nodes are bold). Buttons are uppercase with 0.8px tracking.

**Key Characteristics:**
- Feather Green `{colors.primary}` #58cc02 is the brand, the action and the footer color.
- **Tactile 3D buttons**: the fill sits on a `::before` layer with a solid, unblurred bottom shadow in a darker shade (0 4px 0 #58a700 on green, 0 2px 0 #e5e5e5 on white).
- Lowercase, chunky feather headlines in green or navy (#042c60).
- Soft sky-blue content canvas, white hero, navy promo band, green footer.

## Colors

> Source: duolingo.com home, measured with Playwright (computed styles, including `::before` pseudo-elements) at 1440px. No `:root` custom properties are exposed.

- **Feather Green** #58cc02: primary button, feather headlines, footer background.
- **Green Lip** #58a700: bottom-edge shadow of the green button.
- **Macaw Blue** #1cb0f6: secondary button text ("I ALREADY HAVE AN ACCOUNT", "CERTIFY YOUR ENGLISH").
- **Sky** #ddf4ff: background of the feature sections (the largest painted area).
- **Super Navy** #100f3e and **Super Ink** #000437: Super Duolingo band and its button text.
- **Ink** #4b4b4b for the H1 and store badges, **Body** #3c3c3c, **Muted** #777777 for paragraphs, **Subtle** #afafaf for the site-language selector.
- **Hairline** #e5e5e5: secondary button border and lip, carousel rule.
- **Navy Heading** #042c60: "learn anytime, anywhere".
- **Footer** text: #a5ed6e links and #d7ffb8 headings on green.

## Typography

| Token | Family | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| display-xl | feather | 64px | 700 | -1.28px | Big H1 statements ("learn a language with duolingo") |
| display-lg | feather | 48px | 700 | normal | Feature H2s, lowercase |
| headline | duolingo-sans | 32px | 700 | normal | Hero H1 |
| body | duolingo-sans | 17px / 24px | 400 | normal | Feature paragraphs |
| button | duolingo-sans | 15px | 700 | 0.8px | Uppercase buttons and labels |

Line heights on headings compute as `normal`. The body base is 17px rather than 16px.

## Layout

- Hero: 100vh (900px at the capture size), two columns, content max-width 988px, button column 330px wide.
- Feature sections alternate illustration and text sides in the 988px column.
- The page is about 7,800px tall.

## Elevation & Depth

No blurred shadows anywhere. The only depth is the solid "lip" offset under buttons: 4px for filled buttons, 2px for outlined ones. This lip is what makes the buttons look pressable.

## Shapes

Only one radius is used: **12px**, on every button and badge. Illustrations are free-form.

## Components

- **button-primary** ("GET STARTED"): 12px radius, #58cc02 fill on `::before`, white uppercase 15/700 text with 0.8px tracking, 50px tall, `0 4px 0 #58a700` lip.
- **button-secondary** ("I ALREADY HAVE AN ACCOUNT"): white fill, 2px #e5e5e5 border, `0 2px 0 #e5e5e5` lip, blue #1cb0f6 text.
- **button-super** ("TRY 1 WEEK FREE"): white on the navy band, `0 4px 0 rgba(255,255,255,0.5)` lip, #000437 text.
- **store-badge**: App Store / Google Play buttons with the same 2px-border, 12px treatment.
- **course carousel**: flag icon plus an uppercase 700 label, with chevrons at both ends.
- **footer**: full green, link columns in light green.

## Do's and Don'ts

- Do give every button a solid, darker bottom lip, not a blurred shadow.
- Do set buttons in uppercase bold with positive tracking.
- Do write feature headlines in lowercase feather, in green.
- Don't use any radius other than 12px on controls.
- Don't use light weights; the voice is bold.

## Known Gaps

- Desktop 1440px only, logged-out marketing page. Pressed states (the lip collapsing) and responsive behavior were not captured.
- The feather and duolingo-sans faces are proprietary.
