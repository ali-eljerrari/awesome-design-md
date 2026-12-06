---
version: alpha
name: Speedtest-Android-design-analysis
description: "Speedtest by Ookla for Android: a dark, near-black navy app (#0b0c1b) built around one large circular GO button and a speed gauge. Ookla cyan (#1cbfff) is the accent and the color of actionable text. Each test phase has its own gradient: in multi-connection mode, download sweeps #01a3e5→#19bf78 and upload #6b3295→#e97bce. In single-connection mode, download is orange #ff886a and upload green. All UI type is Montserrat (Light to Bold). A custom 'Gauge Mono' face sets the gauge readings."

colors:
  canvas: "#0b0c1b"
  accent: "#1cbfff"
  accent-pressed: "#0077c3"
  navy: "#1a1b2e"
  midnight-navy: "#212539"
  dark-navy: "#26263b"
  dark-blue: "#26253c"
  flat-blue: "#232f4e"
  server-list: "#2a2b3e"
  dialog: "#30334a"
  premium-section: "#313245"
  darker-grey: "#373951"
  blue-gray: "#464a62"
  dark-grey: "#5e5f73"
  grey: "#9193a8"
  mid-grey: "#9193ab"
  text-soft: "#ccd0dd"
  dark-white: "#f9f9fd"
  text-default: "#ffffffb3"
  ookla-green: "#6afff3"
  ookla-yellow: "#fff38e"
  ookla-orange: "#ff886a"
  ookla-purple: "#bf71ff"
  light-purple: "#cf70ff"
  ui-blue: "#01a3e5"
  ui-green: "#19bf78"
  ui-purple: "#6b3295"
  ui-pink: "#e97bce"
  ui-gold: "#ffb834"
  ui-red: "#ff3366"
  success: "#00c174"
  red-accent: "#e01b1b"
  red-pressed: "#c9123f"
  go-multi-0: "#2de5d1"
  go-multi-1: "#1fa4e9"
  go-single-1: "#ffd684"
  upload-single-0: "#9bfb97"
  upload-single-1: "#d9fc84"
  upload-graph-single: "#89ff71"
  chart-download: "#35cabe"
  chart-upload: "#9747ff"
  chart-ping: "#e9a51f"
  dialogs-scrim: "#c40b0c1b"
  divider: "#405e5f73"

typography:
  go-button:
    fontFamily: Montserrat
    fontSize: 36dp
    fontWeight: 600
  go-button-tablet:
    fontFamily: Montserrat
    fontSize: 50dp
    fontWeight: 600
  onboarding-title:
    fontFamily: Montserrat
    fontSize: 24dp
    fontWeight: 600
  prompt-title:
    fontFamily: Montserrat
    fontSize: 18dp
    fontWeight: 600
  connecting:
    fontFamily: Montserrat
    fontSize: 18dp
    fontWeight: 400
  drawer-title:
    fontFamily: Montserrat
    fontSize: 17dp
    fontWeight: 600
  dialog-title:
    fontFamily: Montserrat
    fontSize: 16dp
    fontWeight: 600
  server-title:
    fontFamily: Montserrat
    fontSize: 14dp
    fontWeight: 400
  settings-title:
    fontFamily: Montserrat
    fontSize: 14dp
    fontWeight: 600
  results-header:
    fontFamily: Montserrat
    fontSize: 12dp
    fontWeight: 400
  speed-unit:
    fontFamily: Montserrat
    fontSize: 11dp
    fontWeight: 400
  bottom-bar:
    fontFamily: Montserrat
    fontSize: 8dp
    fontWeight: 400
  gauge-reading:
    fontFamily: Gauge Mono
    fontWeight: 400

rounded:
  xs: 2dp
  sm: 4dp
  pill: 30dp
  full: 50%

spacing:
  card-padding: 10dp
  card-vertical: 15dp
  result-margin: 16dp
  gauge-side: 56dp
  list-item-height: 48dp

components:
  go-button:
    shape: circle
    gradient: "{colors.go-multi-0} → {colors.go-multi-1}"
    outerRing: "{colors.ookla-green}"
    textColor: "#ffffff"
    typography: "{typography.go-button}"
  go-button-single-mode:
    shape: circle
    gradient: "{colors.ookla-orange} → {colors.go-single-1}"
    outerRing: "{colors.ookla-yellow}"
  gauge:
    maxSize: 316dp
    downloadGradient: "{colors.ui-blue} → {colors.ui-green}"
    uploadGradient: "{colors.ui-purple} → {colors.ui-pink}"
    readingColor: "#ffffff"
    unitColor: "{colors.dark-grey}"
  icon-pill-button:
    rounded: "{rounded.pill}"
    typography: "{typography.dialog-title}"
  icon-pill-button-blue:
    textColor: "{colors.navy}"
    rounded: "{rounded.pill}"
  dialog:
    backgroundColor: "{colors.dialog}"
    titleTypography: "{typography.prompt-title}"
    positiveButtonColor: "{colors.accent}"
  results-row:
    height: 48dp
    typography: "{typography.results-header}"
    labelColor: "{colors.dark-grey}"
  side-menu:
    backgroundColor: "{colors.dark-navy}"
    dividerColor: "{colors.darker-grey}"
  bottom-bar:
    typography: "{typography.bottom-bar}"
---

## Overview

> **Source:** extracted from the Android app package, not from a website. APK `org.zwanoo.android.speedtest` version **7.1.5** (build 266304, armeabi-v7a), downloaded from APKMirror. The signing certificate is Ookla, Seattle WA, SHA-256 `2033A8E5…2DD0EDCB`. Colors, dimensions, styles, fonts and layout references were decoded with androguard, and every value below was read from the package. The resource names are not obfuscated, so the token names are Ookla's own.

Speedtest is a single-purpose, dark-only app. The theme's `colorPrimary` and the window background both resolve to `ookla_black_blue` **#0b0c1b**. `colorAccent` resolves to **Ookla cyan #1cbfff**, which is also the color of actionable text (`ookla_actionable_text_normal`, pressed #0077c3), the "change server" link, "Test again" and the positive dialog button.

The center of the design is the **GO button and the gauge**. Each changes color with the connection mode:

| Element | Multi-connection (default) | Single-connection |
|---|---|---|
| GO button gradient | #2de5d1 → #1fa4e9 | #ff886a → #ffd684 |
| GO outer ring | #6afff3 (`ookla_green`) | #fff38e (`ookla_yellow`) |
| "Connecting" pulse | #6afff3 | #ff886a |
| Gauge, download | #01a3e5 → #19bf78 | #ff886a → #ffd684 |
| Gauge, upload | #6b3295 → #e97bce | #9bfb97 → #d9fc84 |
| Live graph, download | #6afff3 | #ff886a |
| Live graph, upload | #bf71ff | #89ff71 |
| Result icon, download / upload | #6afff3 / #cf70ff | #ff886a / #89ff71 |

**Key Characteristics:**
- Dark only: navy surfaces from #0b0c1b up to #30334a for dialogs. No light theme exists in the resources.
- One cyan accent for anything you can tap that is text.
- Saturated neon gradients reserved for the live test (GO button, gauge, graphs).
- Montserrat in every weight from Light to Bold, plus a bundled **Gauge Mono** for gauge readings and a **Roboto Medium "numbers"** font.
- Gray labels (#5e5f73 / #9193a8) under white numbers.

## Colors

### Surfaces (dark ladder)
| Token | Hex | Used for (resource names) |
|---|---|---|
| canvas | #0b0c1b | `colorPrimary`, `app_window_background`, `ookla_black_blue`; at 77% alpha it is the dialog scrim |
| navy | #1a1b2e | `ookla_navy`, speed tab while testing; text on blue pill buttons |
| midnight-navy | #212539 | `ookla_midnight_navy` |
| dark-navy | #26263b | side menu and bottom-drawer stroke |
| server-list | #2a2b3e | server list background |
| dialog | #30334a | `dialog_background` |
| premium-section | #313245 | premium products section |
| darker-grey | #373951 | side-menu dividers, results header background, unselected survey star |
| blue-gray | #464a62 | `ookla_blue_gray`; #464964 is the drawer handle |
| card loading | #535678 | card loading animation |

### Text
- **White** for readings: `ookla_speedtest_speed_display_reading_text_color`.
- **Default text**: white at 70% (`defaultTextColor`).
- **Soft** #ccd0dd: ISP name and results header.
- **Grey** #9193a8: app-bar description, light results labels, main prompt button text.
- **Dark grey** #5e5f73: speed units, top-bar text, results value labels, inactive items; at 25% alpha it is the divider.

### Accent & status
- **Ookla cyan** #1cbfff (pressed #0077c3).
- **Network status**: connecting #1cbfff, success #00c174, unstable #fff38e, error #ff3366.
- **Red** #e01b1b (pressed #c9123f): the premium product border.
- **UI set**: blue #01a3e5, green #19bf78, purple #6b3295, pink #e97bce, gold #ffb834, red #ff3366.

### Data visualization
- Bar charts: download #35cabe, upload #9747ff, ping #e9a51f.
- Device-type chart: phone #1cbfff, tablet #bf71ff, web #ff886a.
- Downdetector pie slices: #1cbfff, #00c174, #89ff71, #ff886a, #f860fc, #bf71ff, #ff3366, #ec3209, #0eead8, #fff38e. Status levels: normal #0aafbe, warning #fcaf17, problem #f21823.
- Coverage map (50% alpha): 5G #1cbfff, LTE #6afff3, 2G/3G #fff38e, no coverage #ff3366.
- Heat map: #6da2f5 → #62f7b8 → #fce83f → #dd1e28 → #7c171b.

## Typography

**Bundled fonts** (identified from the font files' name tables): Montserrat Light, Regular, Medium, SemiBold and Bold, each with an italic; **GaugeMono-Regular** (OTF, font resources `gauge_mono` and `gauge_mono_bold`); and Roboto Medium (`roboto_medium`, `roboto_medium_numbers`). Text views choose their face through a custom `ooklaFont` attribute.

| Style / dimen | Size | Face |
|---|---|---|
| GO button (`pulse_button_text_size`) | 36dp (50dp on tablet) | Montserrat |
| Suite-complete GO | 24sp (28dp on tablet) | Montserrat |
| Mini onboarding title | 24dp (27dp on tablet) | Montserrat |
| GDPR title / subtitle | 24dp / 16dp (30sp / 20sp on tablet) | Montserrat |
| Prompt title (`O2PromptTitle`) | 18dp | Montserrat SemiBold |
| Connecting label | 18dp (22dp on tablet) | Montserrat |
| Bottom drawer title | 17dp | Montserrat |
| Dialog title | 16dp | Montserrat |
| Top-bar logo text | 16dp | Montserrat |
| Server title / subtitle | 14dp | Montserrat |
| Settings title (`_O2SettingsTitleText`) | 14dp | Montserrat SemiBold |
| Prompt secondary button | 14dp | Montserrat SemiBold, cyan |
| Results header / results text | 12dp | Montserrat Regular |
| Speed unit (Mbps) | 11dp (16dp on tablet) | Montserrat, #5e5f73 |
| Bottom bar labels | 8dp | Montserrat |

Base styles: `O2TextView` uses Montserrat Light, `O2MediumText` SemiBold and `O2BoldText` Bold. `DefaultTextAppearance` is Montserrat SemiBold. Tab text is SemiBold and not all-caps.

## Layout

- Gauge: up to 316dp (`ookla_speedtest_gauge_max_size`; `gauge_max_size` is 220dp in compact layouts), with 56dp side margins and its bottom edge 180dp from the screen bottom (150dp in the ad-free layout).
- Connecting/gauge container: 20dp top and bottom margin.
- Minimum supported screen: 320×533dp; tablet layouts from 600dp.
- Cards: 425dp tall, 10dp padding, 15dp top and bottom padding.
- Results history: 48dp rows. Columns are type 64dp, date 64dp, download 90dp and upload 90dp.
- Result detail: 16dp margins, 32dp graph height, 12dp icons.

## Shapes

| Token | Value | Source |
|---|---|---|
| xs | 2dp | bottom-sheet handle strip |
| sm | 4dp | coverage spinner |
| pill | 30dp | `IconPillButton` cornerRadius (the Blue/White/Google/Email/Downdetector pill buttons) |
| full | circle | GO button and gauge |

## Components

- **GO button**: circular gradient button with an outer ring and white Montserrat 36dp text. Colors by mode are in the table above.
- **Gauge**: arc gauge up to 316dp, with a gradient needle (white at 78% → #324470 at 50% → #2c6db7 at 5%). The arc gradient follows the test phase. The live reading is white; the unit is #5e5f73 at 11dp.
- **IconPillButton** family: Material button with 30dp corners and the icon at text start. Blue variant: navy #1a1b2e text. White variant: white text.
- **Dialogs** (`OoklaDialogTheme`): #30334a surface over a #0b0c1b scrim at 77%. Positive button in cyan; main prompt button text in #9193a8 Montserrat SemiBold.
- **Results history**: 48dp rows on the dark canvas, 12dp Montserrat headers in #ccd0dd, value labels in #5e5f73.
- **Side menu**: #26263b panel with #373951 dividers.
- **Server list**: #2a2b3e background; ISP name in #ccd0dd.

## Do's and Don'ts

- Do keep everything on the #0b0c1b canvas. The app has no light mode.
- Do use cyan #1cbfff for tappable text and links only.
- Do keep the neon gradients for live-test elements and switch the whole set when the connection mode changes.
- Do put white numerals over small gray units.
- Don't use neon gradients on static UI such as cards, lists or settings.
- Don't mix in other fonts. Use Montserrat for UI and Gauge Mono for readings.

## Known Gaps

- Taken from compiled resources only; Kotlin code and Compose UI were not decompiled.
- No screenshots of the real app, because it was not run. Layouts are described from dimension resources, not observed.
- Some dimensions decode as resource references or fractions and were left out.
- Ad and third-party SDK resources (OneTrust "OT", Firebase in-app messaging, Mapbox) were excluded.
