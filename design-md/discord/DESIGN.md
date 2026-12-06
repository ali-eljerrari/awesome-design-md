---
version: alpha
name: Discord-design-analysis
description: "A dark, starry indigo-to-blurple marketing page. Each section has its own painted texture background over a black base. Headlines are set in ABC Ginto Nord at weight 700–800, all caps. Body is ABC Ginto (the 'Abcgintodiscord' face) at 400/500. Actions come in pairs: a white button and a Blurple (#5865f2) button, both 12px-rounded. Content sits on large rounded glass-like cards that hold product screenshots."

colors:
  primary: "#5865f2"
  on-primary: "#ffffff"
  primary-dark: "#3442d9"
  inverse: "#ffffff"
  on-inverse: "#23272a"
  canvas: "#000000"
  hero-indigo: "#1a2081"
  ink: "#ffffff"
  ink-muted: "#ffffffb3"
  glass: "#ffffff1a"
  spring-green: "#57f287"
  green: "#52f180"
  focus-green: "#35ed7e"
  mint-green: "#43b581"
  greyple: "#99aab5"
  dim-grey: "#50555f"

typography:
  display-xl:
    fontFamily: ABC Ginto Nord
    fontSize: 56px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.56px
  display-lg:
    fontFamily: ABC Ginto Nord
    fontSize: 48px
    fontWeight: 700
    lineHeight: 57.6px
    letterSpacing: -0.48px
  display-md:
    fontFamily: ABC Ginto Nord
    fontSize: 36px
    fontWeight: 800
    lineHeight: 33.48px
    letterSpacing: -0.36px
  body-lg:
    fontFamily: ABC Ginto
    fontSize: 20px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0
  body:
    fontFamily: ABC Ginto
    fontSize: 16px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  button:
    fontFamily: ABC Ginto
    fontSize: 16px
    fontWeight: 500
    lineHeight: 19.2px
    letterSpacing: 0.25px
  button-lg:
    fontFamily: ABC Ginto
    fontSize: 20px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.25px

rounded:
  md: 12px
  lg: 16px
  card: 104px
  card-lg: 120px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.md}"
    padding: 19.5px 24px
    height: 65px
  button-download:
    backgroundColor: "{colors.inverse}"
    textColor: "{colors.on-inverse}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.md}"
    padding: 15px 24px
    height: 65px
  button-nav-login:
    backgroundColor: "{colors.inverse}"
    textColor: "{colors.canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    padding: 10px 16px
  skip-link:
    backgroundColor: "{colors.focus-green}"
    textColor: "{colors.canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 13px 24px
  feature-card:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.card}"
  top-nav:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    height: 80px
---

## Overview

Discord's homepage is a night sky. The body color is deep indigo (`{colors.hero-indigo}` #1a2081). Each of the nine full-height sections paints its own texture image (`Texture Headline`, `Texture 2`…`Texture 7`) over black. The result is a continuous indigo-to-blurple gradient with stars and floating 3D characters. Everything sits on the dark, so text is white or white at 70%.

Headlines are **ABC Ginto Nord** (exposed as `Abcgintodiscordnord`) in all caps at 700–800, with line heights below 1 (56px type on a 48px line). Body copy is **ABC Ginto** (`Abcgintodiscord`) at 20px/26px. Feature sections place copy next to product screenshots inside very large rounded cards (104–120px radius) filled with translucent white.

**Key Characteristics:**
- Dark, textured, gradient-heavy canvas; no white sections.
- All-caps extended display (Ginto Nord), tight leading, slight negative tracking.
- Paired CTAs: a white "Download" button and a Blurple "Open Discord in your browser" button, both 12px radius and 65px tall.
- Brand Blurple `{colors.primary}` #5865f2 is the one action color. Greens from the root palette appear on the skip link and on status accents.
- A large Discord wordmark fills the bottom of the footer.

## Colors

> Source: discord.com home, measured with Playwright (computed styles and `:root` custom properties) at 1440px.

### Brand (from `:root`)
- **Blurple** `--blurple` #5865f2: primary button fill.
- **Dark Blurple** `--dark-blurple` #3442d9.
- **Spring Green** `--spring-green` #57f287, **Green** `--green` #52f180, **Mint Green** `--mint-green` #43b581: green accents. The skip-to-content link uses #35ed7e.
- **Greyple** `--greyple` #99aab5, **Dim Grey** `--dim-grey` #50555f.

### Surface & Text
- **Canvas** #000000 under the section textures. The body background is #1a2081.
- **Glass** rgba(255,255,255,0.1): feature-card fills.
- **Ink** #ffffff for headlines and body, **Ink Muted** rgba(255,255,255,0.7) for footer column heads.
- **On Inverse** #23272a: text on the white download button.

The root also defines named gradient sets (`--bg-gradient-aurora-*`, `blurple-twilight-*`, `chroma-glow-*`, `cotton-candy-*`, `crimson-moon-*`, `forest-*`, `hanami-*` …), which are themes for Nitro and the app.

## Typography

| Token | Family | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| display-xl | Ginto Nord | 56px | 700 | 48px | -0.56px | Hero H1, uppercase |
| display-lg | Ginto Nord | 48px | 700 | 57.6px | -0.48px | Closing H2 ("YOU CAN'T SCROLL ANYMORE.") |
| display-md | Ginto Nord | 36px | 800 | 33.48px | -0.36px | Feature H2s |
| body-lg | Ginto | 20px | 400 | 26px | normal | All paragraphs |
| body | Ginto | 16px | 400 | 20px | normal | Footer links and heads |
| button | Ginto | 16px | 500 | 19.2px | 0.25px | Nav login |
| button-lg | Ginto | 20px | 400 | 26px | 0.25px | Hero CTAs |

Tracking is about -1% of the font size on every display size.

## Layout

- Containers: 1240px for main content, 982px for feature rows. Feature copy columns are 384px.
- The nav is absolutely positioned over the hero, 80px tall, with the wordmark left, links centered and a white "Log In" pill right.
- Each section is about 800–950px tall; the page is about 8,100px.

## Elevation & Depth

No box-shadows. Depth comes from the painted textures, blur on the floating 3D characters and the translucent card fills.

## Shapes

| Token | Value | Use |
|---|---|---|
| md | 12px | Hero CTAs, skip link |
| lg | 16px | Nav "Log In" button, small media |
| card | 104px | Feature cards |
| card-lg | 120px | Largest feature cards |

## Components

- **button-primary**: Blurple fill, white 20px text, 12px radius, 65px tall.
- **button-download**: white fill, #23272a text with a download icon, 12px radius, 65px tall.
- **button-nav-login**: white, black 16/500 text, 16px radius, about 39px tall.
- **skip-link**: green #35ed7e with black text, 12px radius. It is the accessibility skip link.
- **feature-card**: translucent white with very rounded corners, an app screenshot on one side and an all-caps headline plus 20px body on the other.
- **marquee strip**: an all-caps "PLAY • CHAT • HANG OUT • TALK" ticker between sections.

## Do's and Don'ts

- Do keep every section on the dark indigo/blurple field.
- Do set headlines in all-caps Ginto Nord with lines tighter than the font size.
- Do pair a white button with a Blurple button for the main actions.
- Don't introduce light or white page sections.
- Don't use Ginto Nord for body copy.

## Known Gaps

- Desktop 1440px only. The Linux "Download" label comes from the capture platform; it changes per operating system.
- Hover and focus states, and the exact HSL values behind the gradient variables, were not resolved.
