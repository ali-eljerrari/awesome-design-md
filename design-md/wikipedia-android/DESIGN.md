---
version: alpha
name: Wikipedia-Android-design-analysis
description: "The Wikipedia Android app: a reading-first Material 3 app with four reading themes (Light, Sepia, Dark, Black), all built from one semantic palette. Ink is near-black #202122 on white paper over a #f8f9fa background. The single 'progressive' action blue is #3366cc (#6699ff in dark themes). Text styles are system sans-serif in a bold H1–H5 ladder on 24sp body lines. Buttons are 48dp-tall, blue-filled Material buttons; outlined variants use 8dp and 16dp corners."

colors:
  progressive: "#3366cc"
  progressive-dark: "#6699ff"
  on-progressive: "#ffffff"
  primary-text: "#202122"
  secondary-text: "#54595d"
  placeholder: "#72777d"
  inactive: "#a2a9b1"
  border: "#eaecf0"
  background: "#f8f9fa"
  paper: "#ffffff"
  addition: "#266699ff"
  destructive: "#b32424"
  success: "#14866d"
  warning: "#ac6600"
  highlight: "#ffcc33"
  focus: "#ff9500"
  overlay: "#4d000000"
  dark-paper: "#202122"
  dark-background: "#27292d"
  dark-border: "#2e3136"
  dark-primary-text: "#eaecf0"
  dark-secondary-text: "#c8ccd1"
  dark-destructive: "#ff4242"
  dark-success: "#00af89"
  black-paper: "#000000"
  black-background: "#202122"
  black-border: "#27292d"
  sepia-paper: "#f8f1e3"
  sepia-background: "#f0e6d6"
  sepia-border: "#e1dad1"
  sepia-placeholder: "#646059"
  sepia-inactive: "#cbc8c1"

typography:
  h1:
    fontFamily: sans-serif
    fontSize: 24sp
    fontWeight: 700
    lineHeight: 32sp
  h2:
    fontFamily: sans-serif
    fontSize: 20sp
    fontWeight: 700
    lineHeight: 28sp
  h3:
    fontFamily: sans-serif
    fontSize: 16sp
    fontWeight: 700
    lineHeight: 24sp
  h4:
    fontFamily: sans-serif
    fontSize: 14sp
    fontWeight: 700
    lineHeight: 24sp
  h5:
    fontFamily: sans-serif
    fontSize: 12sp
    fontWeight: 700
    lineHeight: 18sp
  app-bar-title:
    fontFamily: sans-serif
    fontSize: 24sp
    fontWeight: 700
    lineHeight: 24sp
  body:
    fontFamily: sans-serif
    fontSize: 16sp
    fontWeight: 400
    lineHeight: 24sp
  list:
    fontFamily: sans-serif
    fontSize: 14sp
    fontWeight: 400
    lineHeight: 24sp
  button:
    fontFamily: sans-serif
    fontSize: 16sp
    fontWeight: 500

rounded:
  xs: 2dp
  sm: 4dp
  md: 8dp
  m3-medium: 12dp
  lg: 16dp
  full: 50%

spacing:
  xs: 8dp
  md: 16dp
  lg: 24dp
  tablet-margin: 32dp

components:
  button-primary:
    backgroundColor: "{colors.progressive}"
    textColor: "{colors.on-progressive}"
    typography: "{typography.button}"
    height: 48dp
    padding: 0 16dp
  button-outline:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.progressive}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    border: 1dp solid {colors.progressive}
  button-outline-small:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.progressive}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    border: 1dp solid {colors.border}
  button-secondary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.progressive}"
    typography: "{typography.button}"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary-text}"
  toolbar:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary-text}"
    typography: "{typography.app-bar-title}"
    elevation: 4dp
  text-input:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary-text}"
    hintColor: "{colors.progressive}"
    errorColor: "{colors.destructive}"
  list-item:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary-text}"
    typography: "{typography.list}"
    height: 48dp
    padding: 16dp
  bottom-nav:
    backgroundColor: "{colors.paper}"
    height: 72dp
---

## Overview

> **Source:** extracted from the Android app package, not from a website. APK `org.wikipedia` version `r/50621-r-2026-11-30`, the official F-Droid build. Its compiled resources were decoded with androguard: colors, dimensions, theme and style attributes, bundled font files and layout XML. Every value below was read from the package.

The Wikipedia app is a reading tool, and its design system is built around **reading themes**. One set of semantic theme attributes is declared once and remapped in four themes:

- `AppTheme` (Light)
- `ThemeSepia`
- `ThemeDark`
- `ThemeBlack` (true-black, for OLED screens)

Each theme defines the same roles: `paper_color`, `background_color`, `primary_color`, `secondary_color`, `placeholder_color`, `inactive_color`, `border_color`, `progressive_color`, `destructive_color`, `success_color`, `warning_color`, `highlight_color`, `focus_color` and `addition_color`. All Material 3 slots point at these roles. For example, `colorPrimary` and `colorAccent` resolve to `?attr/progressive_color`, `colorSurface` and every `colorSurfaceContainer*` to `?attr/paper_color`, and `colorError` to `?attr/destructive_color`. `elevationOverlayEnabled` is false, so dark surfaces are never tinted.

The palette is the Wikimedia neutral gray ramp (`gray100` #f8f9fa … `gray700` #202122) plus the "progressive" blue. These are the same values Wikipedia uses on the web.

**Key Characteristics:**
- **One accent:** progressive blue #3366cc (light and sepia) or #6699ff (dark and black).
- **Paper on background:** content sits on `paper` (white) over a `background` that is one step darker (#f8f9fa).
- **Four complete reading themes**, each a different mapping of the same roles.
- **System typography** in the XML UI (`sans-serif`, `sans-serif-medium`, `serif`). Bold H1–H5 styles all sit on 24sp-based line heights.
- **Material 3 base** (`Theme.Material3.Light.NoActionBar`) with app-specific button, card, toolbar and input styles.

## Colors

### Theme role map

| Role | Light (`AppTheme`) | Sepia | Dark | Black |
|---|---|---|---|---|
| paper_color | white #ffffff | beige100 #f8f1e3 | gray700 #202122 | black #000000 |
| background_color | gray100 #f8f9fa | beige300 #f0e6d6 | gray675 #27292d | gray700 #202122 |
| border_color | gray200 #eaecf0 | beige400 #e1dad1 | gray650 #2e3136 | gray675 #27292d |
| primary_color (text) | gray700 #202122 | gray700 #202122 | gray200 #eaecf0 | gray200 #eaecf0 |
| secondary_color | gray600 #54595d | gray600 #54595d | gray300 #c8ccd1 | gray300 #c8ccd1 |
| placeholder_color | gray500 #72777d | taupe600 #646059 | gray400 #a2a9b1 | gray400 #a2a9b1 |
| inactive_color | gray400 #a2a9b1 | taupe200 #cbc8c1 | gray500 #72777d | gray500 #72777d |
| progressive_color | blue600 #3366cc | blue600 #3366cc | blue300 #6699ff | blue300 #6699ff |
| addition_color | blue300 @15% | blue300 @15% | blue600 @30% | blue600 @30% |
| destructive_color | red700 #b32424 | red700 #b32424 | red500 #ff4242 | red500 #ff4242 |
| success_color | green700 #14866d | green700 #14866d | green600 #00af89 | green600 #00af89 |
| warning_color | yellow700 #ac6600 | yellow700 #ac6600 | orange500 #ff9500 | orange500 #ff9500 |
| highlight_color | yellow500 #ffcc33 | yellow500 #ffcc33 | yellow500 @40% | yellow500 @40% |
| focus_color | orange500 #ff9500 | orange500 #ff9500 | orange500 @50% | orange500 @50% |
| overlay_color | black @30% | black @30% | black @70% | black @70% |

### Palette ramps (color resources)
- **Gray:** 100 #f8f9fa · 200 #eaecf0 · 300 #c8ccd1 · 400 #a2a9b1 · 500 #72777d · 600 #54595d · 650 #2e3136 · 675 #27292d · 700 #202122
- **Blue:** 300 #6699ff · 600 #3366cc
- **Beige / Taupe (sepia):** beige100 #f8f1e3 · beige300 #f0e6d6 · beige400 #e1dad1 · taupe200 #cbc8c1 · taupe600 #646059
- **Status:** red500 #ff4242 · red700 #b32424 · green600 #00af89 · green700 #14866d · green800 #196551 · yellow200 #ffe49c · yellow500 #ffcc33 · yellow700 #ac6600 · orange200 #ffc894 · orange500 #ff9500
- **Category tints** (pairs of a 300 light and an 800 dark shade): maroon #dcb5b3 / #854848 · pink #d9b4cd / #82456a · purple #c5b9dd / #534fa3
- **Splash and launcher:** splash background #f8f9fa with foreground #27292d in light; #27292d with #f8f9fa in night. Launcher background is #f3f4f5 in light and #222428 in night.
- **Home-screen widget:** background #f8f9fa, border #eaecf0, paper #ffffff, primary #202122, placeholder #72777d; the night variants follow the dark theme.

## Typography

The text-appearance styles defined in the app:

| Style | Size | Weight | Line height | Family |
|---|---|---|---|---|
| H1 | 24sp | bold | 32sp | sans-serif |
| H1.AppBar | 24sp | bold | 24sp | sans-serif (toolbar title) |
| H2 | 20sp | bold | 28sp | sans-serif |
| H3 | 16sp | bold | 24sp | sans-serif |
| H4 | 14sp | bold | 24sp | sans-serif |
| H5 | 12sp | bold | 18sp | sans-serif |
| P | 16sp | regular | 24sp | sans-serif |
| List | 14sp | regular | 24sp | sans-serif, `primary_color` |
| App.Button | 16sp | (Material medium) | n/a | white on progressive |

**Font usage in layout XML** (`android:fontFamily` counts across all compiled layouts): `sans-serif-medium` 42, `sans-serif` 17, `serif` 14, `sans-serif-condensed` 1, `sans-serif-light` 1. The `serif` uses are where the app echoes Wikipedia's serif title style.

**Bundled font files:** **Roboto Flex** (Regular and Bold) and **EB Garamond** Regular, exposed as the font resources `robotoflex`, `robotoflex_regular`, `robotoflex_bold` and `ebgaramond_regular`. No XML style or layout references them, so they are presumably used from Kotlin or Compose code, which was not decompiled.

## Layout

- `activity_horizontal_margin` / `activity_vertical_margin`: 16dp on phones. Larger-screen configurations raise the horizontal margin to 32dp, 64dp and 128dp.
- `margin`: 8dp. `list_item_header_padding`: 8dp.
- List items: 48dp minimum height, 16dp horizontal and vertical padding (24dp horizontal on larger screens).
- Bottom navigation height: 72dp.

## Elevation & Depth

- Toolbar: 4dp elevation (`toolbar_default_elevation`), `paper_color` background. On API 28+ its outline shadow colors are set to black.
- `elevationOverlayEnabled = false`: dark-theme surfaces stay the flat `paper_color`, with no Material tonal lift.
- CardView defaults: 2dp elevation, 2dp radius, `paper_color` background (`CardViewStyle`).
- Dividers and shadows come from theme drawables (`divider_light`, `shadow_light` and their dark variants).

## Shapes

| Token | Value | Source |
|---|---|---|
| xs | 2dp | `corner_radius_smaller`, CardView default |
| sm | 4dp | `corner_radius` |
| md | 8dp | `App.Button.Outline` cornerRadius |
| m3-medium | 12dp | M3 `Corner.Medium` |
| lg | 16dp | `App.Button.Outline.Small` cornerRadius, M3 `Corner.Large` |
| full | 50% | M3 `Corner.Full`: buttons, search bar, nav indicator, switches |

The rest of the M3 scale ships unchanged: ExtraSmall 4dp, Small 8dp, LargeIncreased 20dp, ExtraLarge 28dp, ExtraLargeIncreased 32dp, ExtraExtraLarge 48dp.

## Components

- **App.Button** (default `materialButtonStyle`): `backgroundTint` progressive, white 16sp text and white 24dp icon, 48dp minimum height, 16dp horizontal padding, ripple in `placeholder_color`. The corners are the Material 3 default (fully rounded).
- **App.Button.Outline**: paper fill, 1dp progressive stroke, 8dp corners, icon in `inactive_color`.
- **App.Button.Outline.Small**: 16dp corners, 1dp `border_color` stroke, progressive icon.
- **App.Button.Secondary / Tertiary**: `background_color` fill with a progressive or placeholder icon.
- **App.Button.Text / Text.Secondary**: no elevation, progressive or placeholder icon.
- **ToolbarStyle**: `paper_color` background, `primary_color` title and navigation icon, title in H1.AppBar, 4dp elevation.
- **TextInputLayoutStyle**: Material 3 filled box on `background_color`; hint in progressive, error stroke and text in destructive, helper and counter in placeholder. The stroke uses a per-theme color state list (`color_state_input_field_light`, `_dark`, `_sepia`).
- **CardViewStyle**: `paper_color` card.
- **Dialogs**: `AlertDialogTheme` with variants `.Delete`, `.Icon`, `.Icon.Secondary`, `.Icon.NegativeInactive`, `.Input` and `.Black`.
- **Bottom sheets**: `App.BottomSheetDialogTheme`, with `.BelowStatusBar` and `.EdgeToEdgeContent` variants.

## Do's and Don'ts

- Do style through the semantic roles (`paper`, `background`, `primary`, `progressive` …), never raw hex values, so all four reading themes work.
- Do keep one action color, progressive blue, and switch it to #6699ff on dark surfaces.
- Do keep dark surfaces flat (no elevation tint), with borders one gray step away from the background.
- Do give text 24sp lines at body sizes.
- Don't put white text on #6699ff in dark themes without checking contrast; the button tint follows `progressive_color`.
- Don't add a second accent color; status colors are only for status.

## Known Gaps

- Taken from compiled resources only. Kotlin and Compose code was not decompiled, so styles defined in code (including where Roboto Flex and EB Garamond are used) are not documented.
- No screenshots: the app was not run on a device or emulator, so on-screen layouts are not described.
- The article reading view is rendered as HTML and CSS inside a WebView. Its styles live in the page library, not in Android resources, and are not covered here.
