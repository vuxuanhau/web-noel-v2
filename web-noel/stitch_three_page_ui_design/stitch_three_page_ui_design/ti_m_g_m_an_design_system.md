---
name: "Tiệm Gốm An"
description: "Warm terracotta and crisp editorial design system for a minimalist Vietnamese ceramics store and pottery workshop app."
---

## Overview

**Tiệm Gốm An** is a mobile-first ceramics storefront and pottery workshop booking experience crafted for lovers of minimalist, tactile living. The visual language balances earthy warmth with crisp editorial precision: warm terracotta and cream surfaces ground the handcrafted pottery photography, while sharp corners, hairline borders, and structured typographic hierarchy keep browsing, inspection, and booking calm and effortless.

## Colors

The palette pairs a rich terracotta primary (`#88270F` / `#A83E24`) with warm alabaster-cream surfaces (`#FFF8F6` and `#FFFFFF`), deep espresso ink (`#241916`), and a warm amber accent (`#D9822B`) reserved for highlights and workshop availability cues.

```yaml
colors:
  accent: "#D9822B"
  success: "#2D6A4F"
  light:
    primary: "#88270F"
    on-primary: "#FFFFFF"
    primary-container: "#A83E24"
    on-primary-container: "#FFD3C8"
    secondary: "#884F41"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEB5A3"
    on-secondary-container: "#7A4436"
    tertiary: "#005069"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#241916"
    surface: "#FFF8F6"
    surface-dim: "#EBD5D1"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E4"
    surface-container-high: "#F9E4DF"
    surface-container-highest: "#F3DED9"
    on-surface: "#241916"
    surface-variant: "#FBDCD4"
    on-surface-variant: "#57423D"
    outline: "#8B716B"
    outline-variant: "#DEC0B9"
    inverse-surface: "#3A2D2A"
    inverse-on-surface: "#FFEDE9"
    inverse-primary: "#FFB4A2"
  dark:
    primary: "#FFB4A2"
    on-primary: "#621100"
    primary-container: "#A83E24"
    on-primary-container: "#FFD3C8"
    secondary: "#FEB5A3"
    on-secondary: "#512318"
    secondary-container: "#6F3B2E"
    on-secondary-container: "#EFA795"
    tertiary: "#85D0F5"
    on-tertiary: "#003547"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1B110E"
    on-background: "#F3DED9"
    surface: "#1B110E"
    surface-dim: "#1B110E"
    surface-bright: "#433633"
    surface-container-lowest: "#160C09"
    surface-container-low: "#241916"
    surface-container: "#281D1A"
    surface-container-high: "#332724"
    surface-container-highest: "#3F322F"
    on-surface: "#F3DED9"
    surface-variant: "#57423D"
    on-surface-variant: "#DEC0B9"
    outline: "#A68B84"
    outline-variant: "#57423D"
    inverse-surface: "#F3DED9"
    inverse-on-surface: "#3A2D2A"
    inverse-primary: "#A53C22"
```

## Typography

**Space Grotesk** leads all display and section headlines with geometric clarity. **Instrument Sans** handles body copy, descriptions, and UI labels for effortless legibility on 390px mobile screens. **Space Mono** renders prices, dimensions, workshop time slots, and order codes with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column fluid grid (`390px` viewport) with generous `16px` horizontal page margins and a strict `4px` / `8px` spacing rhythm. Sections breathe with `24px`–`32px` vertical spacing so editorial photography and key pricing/booking actions remain scannable.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Flat editorial hierarchy without drop shadows. Depth is communicated strictly through surface container steps (`surface` -> `surface-container-lowest` -> `surface-container-low`) paired with crisp `1px` hairline borders (`outline-variant`). Interactive cards shift background tone subtly on press or hover rather than floating.

## Shapes

Crisp editorial geometry: sharp `4px` corners on cards, product frames, and input fields; `8px` on primary and secondary action buttons; `9999px` pill radius reserved exclusively for compact filter chips and status badges.

```yaml
rounded:
  sm: 4px
  DEFAULT: 4px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and tactile. Button presses and filter chip toggles respond within `120ms` (`ease-out`). Quantity steppers and summary bars update immediately without layout-shifting transitions. Honour `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Warm, unhurried, and craft-focused Vietnamese copy. Sentence case on all headings, chips, and buttons. Action labels use clear Vietnamese verb phrases ("Đặt lịch ngay", "Thêm vào giỏ", "Xác nhận đặt lịch") rather than generic labels. Prices are formatted in Vietnamese Dong with dot separators and `đ` suffix (e.g., `480.000đ`), using `tabular-nums` in monospace.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Stepper** → `@components/stepper.html` — `stepper-standard`, `stepper-invalid`
