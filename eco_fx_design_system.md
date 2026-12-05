---
name: "ECO FX Design System"
description: "Apple-inspired minimalist warm-neutral and vibrant-orange design system for the ECO FX universal personal device ecosystem."
---

## Overview

ECO FX is a personal device ecosystem connecting Android phones, Windows PCs, MacBooks, and iPhones as one unified workspace. The interface pairs Apple-inspired minimalist clarity with warm neutral surfaces and a signature energetic orange brand identity.

- **Brand Personality:** Welcoming, reliable, effortless, and refined.
- **Visual Direction:** Warm neutral canvases (`#FAF8F6` light, `#171615` dark), crisp elevated cards with soft warm-grey borders, generous whitespace, and a signature warm orange gradient header (`#FF8A3D` to `#D94E00`).
- **Restraint:** Avoid generic AI dashboard clutter, neon glows, heavy drop shadows, glassmorphism, or decorative badges.

## Colors

The palette anchors on warm neutral surfaces paired with vibrant Brand Orange (`#FF6A13` in light mode, `#FF7830` in dark mode) and a deep accessible orange (`#D94E00`) for high-contrast primary actions and gradient endpoints. Secondary Accent Yellow (`#FFD23F`) is reserved sparingly for key highlights and active badges.

```yaml
colors:
  brand-orange: "#FF6A13"
  brand-orange-light: "#FF8A3D"
  brand-orange-deep: "#D94E00"
  brand-yellow: "#FFD23F"
  orange-tint: "#FFEDE7"
  orange-tint-dark: "#361E12"
  yellow-tint: "#FFEFCC"
  success-tint: "#E6F5EE"
  error-tint: "#FDECEB"
  info-tint: "#EBF3FC"
  light:
    background: "#FAF8F6"
    surface: "#FFFFFF"
    surface-secondary: "#F4F1EE"
    on-surface: "#242321"
    on-surface-muted: "#76716C"
    primary: "#C54600"
    on-primary: "#FFFFFF"
    brand-accent: "#FF6A13"
    divider: "#EEEAE6"
    success: "#287A55"
    error: "#B74843"
    info: "#3E78BE"
  dark:
    background: "#171615"
    surface: "#232220"
    surface-secondary: "#2B2927"
    on-surface: "#F8F6F3"
    on-surface-muted: "#A6A19B"
    primary: "#FF7830"
    on-primary: "#171615"
    brand-accent: "#FF7830"
    divider: "#393633"
    success: "#49BA83"
    error: "#F16A61"
    info: "#75A9EC"
```

- **Mode Polarity:** Dark mode is intentionally crafted with warm charcoal surfaces (`#171615`, `#232220`, `#2B2927`) rather than pure black or inverted light colors.
- **Semantic Usage:** Success, error, and info hues communicate device online/offline status, transfer states, and security alerts only—never purely decorative fills.

## Typography

**Plus Jakarta Sans** is the primary geometric typeface across all headings, section titles, body copy, and numeric readouts, with **Inter** as fallback. Numbers, timestamps, and device counts use `tabular-nums`.

Icons use crisp, uniform **Lucide-style outline SVG icons** (`1.75px` stroke, rounded caps and joins) inside soft-tinted rounded icon containers. Never use emoji as application icons.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Mobile-first single-column layout (`390px` base viewport) with `20px` horizontal page gutters and a strict `4px` / `8px` spacing rhythm. Avoid placing every element inside a separate card; group related rows inside unified white (or dark `#232220`) cards separated by `1px` dividers (`#EEEAE6` / `#393633`).

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px
```

## Elevation & Depth

Hierarchy relies on tonal surface separation (`background` → `surface` / `surface-secondary`), crisp `1px` warm-grey borders (`divider`), and very subtle ambient shadows (`0 4px 16px rgba(36, 35, 33, 0.04)` in light mode; `0 4px 16px rgba(0, 0, 0, 0.24)` in dark mode). Floating bottom navigation uses a clean elevated pill surface with subtle shadow and no heavy blur.

## Shapes

Generous, friendly Apple-inspired corner radii across containers, controls, and icon tiles.

```yaml
rounded:
  sm: 8px
  md: 12px
  lg: 16px
  xl: 22px
  2xl: 26px
  header: 32px
  full: 9999px
```

- **Cards:** `22px` (`rounded-xl`) to `26px` (`rounded-2xl`).
- **Buttons:** `16px` (`rounded-lg`).
- **Icon Containers:** `12px` (`rounded-md`) to `16px` (`rounded-lg`).
- **Header Bottom Corners:** `32px` (`rounded-b-header`).

## Motion & Micro-interaction

Motion is crisp, tactile, and understated. Interactive presses and tab switches respond in `120ms`, while list transitions settle in `220ms`.

```yaml
motion:
  tap:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Clear, calm, human, and trustworthy.
- **Capitalisation:** Sentence case for greetings, subtitles, list items, and buttons (`Connect a device`, `See all`, `Approve device`).
- **Terminology:** Always use *ecosystem*, *device*, *share*, and *transfer* consistently.
- **Formatting:** Relative times (`Just now`, `2m ago`, `Today, 9:34 AM`) and file sizes (`14.2 MB`) use `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **List** → `@components/list.html` — `list-single`, `list-two-line`, `list-leading-icon`, `list-trailing-action`, `list-interactive`, `list-interactive-2`
