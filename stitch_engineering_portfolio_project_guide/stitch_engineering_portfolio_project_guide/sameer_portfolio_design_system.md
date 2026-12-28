---
name: "Warm Ochre Editorial"
description: "An editorial, recruiter-ready portfolio design system pairing warm paper surfaces with deep amber-ochre and sage-forest accents."
---

## Overview

Warm Ochre Editorial is built for **Shaik Sameer's** personal engineering portfolio—designed to feel confident, readable, and memorable to founders and hiring leads without relying on cliché dark-mode neon tropes. The aesthetic blends **Minimalism** and **Soft Tactile** depth: warm sunlit paper surfaces, crisp ink typography, and deliberate amber-ochre and sage-forest accents that guide attention straight to shipped solo projects, technical credentials, and direct contact actions.

## Colors

The palette pairs warm paper neutrals with a deep amber-ochre primary for high-priority actions and a sage-forest secondary for verified badges, team memberships, and interactive states. Light mode is the primary presentation; dark mode tokens are provided for completeness.

- **Primary:** Deep amber-ochre (`#763A00` / `#9A4D00`) for primary CTAs, active navigation indicators, and key highlights.
- **Secondary:** Sage-forest (`#37675A`) for status indicators, team badges (Google & Microsoft), and secondary highlights.
- **Surfaces:** Warm paper tiers (`#FFF8F5` → `#FFF1EA` → `#FCEBE1`) that create depth without heavy drop shadows.

```yaml
colors:
  light:
    primary: "#763A00"
    on-primary: "#FFFFFF"
    primary-container: "#9A4D00"
    on-primary-container: "#FFD6BC"
    secondary: "#37675A"
    on-secondary: "#FFFFFF"
    secondary-container: "#B7EAD9"
    on-secondary-container: "#1E4F42"
    tertiary: "#004D81"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0065A8"
    on-tertiary-container: "#C9E0FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F5"
    on-background: "#221A14"
    surface: "#FFF8F5"
    surface-dim: "#E7D7CE"
    surface-bright: "#FFF8F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1EA"
    surface-container: "#FCEBE1"
    surface-container-high: "#F6E5DC"
    surface-container-highest: "#F0DFD6"
    on-surface: "#221A14"
    surface-variant: "#F7DECE"
    on-surface-variant: "#544338"
    outline: "#877366"
    outline-variant: "#DAC2B3"
    inverse-surface: "#382E28"
    inverse-on-surface: "#FFEDE4"
    inverse-primary: "#FFB784"
  dark:
    primary: "#FFB784"
    on-primary: "#4F2500"
    primary-container: "#9A4D00"
    on-primary-container: "#FFD6BC"
    secondary: "#9FD1C0"
    on-secondary: "#00382C"
    secondary-container: "#1E4F42"
    on-secondary-container: "#8EBFAF"
    tertiary: "#9DCAFF"
    on-tertiary: "#003257"
    tertiary-container: "#0065A8"
    on-tertiary-container: "#C9E0FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1A120D"
    on-background: "#F0DFD6"
    surface: "#1A120D"
    surface-dim: "#1A120D"
    surface-bright: "#413731"
    surface-container-lowest: "#140D08"
    surface-container-low: "#221A14"
    surface-container: "#261E18"
    surface-container-high: "#312822"
    surface-container-highest: "#3D332D"
    on-surface: "#F0DFD6"
    surface-variant: "#544338"
    on-surface-variant: "#DAC2B3"
    outline: "#A28C7F"
    outline-variant: "#544338"
    inverse-surface: "#F0DFD6"
    inverse-on-surface: "#382E28"
    inverse-primary: "#954A00"
```

## Typography

A three-role editorial pairing: **Space Grotesk** for geometric, high-character headlines, **Plus Jakarta Sans** for crisp, legible body copy, and **JetBrains Mono** for tech stack tags, metrics, and metadata. Every display and headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop uses a **Fixed-Max-Width Grid** (`1160px` max width) with a 12-column bento structure for the hero and featured projects, maintaining a compact recruiter-ready vertical rhythm (`32px–40px` between sections) so the hero and top projects sit cleanly near the fold. Mobile (`390px`) collapses multi-column grids to a single column with `20px` page margins and `-mobile` typography tokens.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on **tonal surface stepping** (`surface` → `surface-container-low` → `surface-container-lowest` for focal cards) paired with subtle `1px` `outline-variant` borders and soft ambient shadows (`0 8px 24px -8px rgba(34, 26, 20, 0.08)`). Interactive cards lift gently on hover without harsh borders.

## Shapes

**Soft Tactile** geometry: `16px` (`lg`) corners for project and credential cards, `9999px` (`full`) pill shapes for primary/secondary buttons and skill chips, and `12px` (`md`) for nested preview thumbnails.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and understated. Button and chip hover states respond in `120ms`, while project detail modals or filter transitions settle in `220ms` with a smooth deceleration curve. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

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

- **Tone of voice:** Direct, grounded, and builder-focused. Lead with what was built and why it matters; avoid buzzwords like "passionate innovator" or "reimagining".
- **Capitalisation:** Title Case for project names and section headings; sentence case for descriptions and metadata.
- **Action labels:** Verb-first outcomes (`Inspect Case Study`, `Copy Email`, `View Resume Details`).
- **Numbers & dates:** Use `tabular-nums` for years (`2023`, `2025`, `2026`), phone numbers, and project metrics.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
