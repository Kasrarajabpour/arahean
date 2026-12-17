---
name: "Rahean Technical Institute"
description: "Institutional, modern RTL design system for Rahean Technical & Vocational Training Institute (rahean.com), inspired by Iran TVTO."
---

## Overview

Rahean Technical Institute (**مجتمع فنی راهیان**) is an accredited technical and vocational training center operating under the supervision of the Iran Technical & Vocational Training Organization (TVTO). The design system conveys institutional trust, clarity, and modern educational authority—combining structured portal navigation, clear service entry points (official diploma, courses, online exam, web design portfolio), and crisp Persian RTL typography.

The visual language is **Corporate / Modern** in **light mode** with **RTL (`dir="rtl"`)** layout throughout. Generous whitespace, structured tonal surfaces, and high-contrast navy-blue anchors give students, parents, and career-seekers immediate confidence.

## Colors

The palette is anchored in an authoritative **Institutional Navy** (`#002452` / `#1B3A6B`) inspired by TVTO and Rahean's brand identity, paired with a crisp **Sky Cyan** secondary highlight (`#0284C7`) and **Warm Amber** accent (`#D97706`) for key calls to action, official diploma badges, and active indicators.

- **Primary:** Institutional navy for primary actions, hero banners, and navigation anchors.
- **Secondary & Sky Accent:** Cool slate-blue and sky-cyan for service cards, quick-access portals, and interactive chips.
- **Tertiary & Accent:** Warm amber/gold for official diploma highlights, important notices, and key CTAs.

```yaml
colors:
  accent: "#D97706"
  on-accent: "#2A2A2A"
  sky-accent: "#0284C7"
  on-sky-accent: "#131313"
  success: "#15803D"
  on-success: "#FFFFFF"
  light:
    primary: "#002452"
    on-primary: "#FFFFFF"
    primary-container: "#1B3A6B"
    on-primary-container: "#D7E2FF"
    secondary: "#555E74"
    on-secondary: "#FFFFFF"
    secondary-container: "#D6E0FA"
    on-secondary-container: "#111B2E"
    tertiary: "#3C1E00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#5B3000"
    on-tertiary-container: "#FFDCC1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF9FE"
    on-background: "#1A1B1F"
    surface: "#FAF9FE"
    surface-dim: "#DAD9DE"
    surface-bright: "#FAF9FE"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3F8"
    surface-container: "#EEEDF2"
    surface-container-high: "#E9E7EC"
    surface-container-highest: "#E3E2E7"
    on-surface: "#1A1B1F"
    surface-variant: "#E0E2ED"
    on-surface-variant: "#44474F"
    outline: "#747780"
    outline-variant: "#C4C6D0"
    inverse-surface: "#2F3034"
    inverse-on-surface: "#F1F0F5"
    inverse-primary: "#ACC7FF"
  dark:
    primary: "#ACC7FF"
    on-primary: "#0D2F60"
    primary-container: "#1B3A6B"
    on-primary-container: "#D7E2FF"
    secondary: "#BCC6E0"
    on-secondary: "#273044"
    secondary-container: "#3D475C"
    on-secondary-container: "#D8E2FC"
    tertiary: "#FCB87D"
    on-tertiary: "#4C2700"
    tertiary-container: "#5B3000"
    on-tertiary-container: "#FFDCC1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121317"
    on-background: "#E3E2E7"
    surface: "#121317"
    surface-dim: "#121317"
    surface-bright: "#38393D"
    surface-container-lowest: "#0D0E11"
    surface-container-low: "#1A1B1F"
    surface-container: "#1E1F23"
    surface-container-high: "#292A2E"
    surface-container-highest: "#343538"
    on-surface: "#E3E2E7"
    surface-variant: "#44474F"
    on-surface-variant: "#C4C6D0"
    outline: "#8E909A"
    outline-variant: "#44474F"
    inverse-surface: "#E3E2E7"
    inverse-on-surface: "#2F3034"
    inverse-primary: "#425E91"
```

## Typography

**Vazirmatn** is used across both headline and body roles for crisp, balanced Persian/Arabic legibility and clean tabular numerals, paired with **Spline Sans Mono** for registration codes, phone numbers, and exam identifiers. All screens and components must set `dir="rtl"` and `lang="fa"` on `<html>`.

```yaml
typography:
  display-lg:
    fontFamily: "Vazirmatn"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 52px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Vazirmatn"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Vazirmatn"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Vazirmatn"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Vazirmatn"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Vazirmatn"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Vazirmatn"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Vazirmatn"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Vazirmatn"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Vazirmatn"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a **Fixed-Max-Width 12-Column Grid** (`max-w-7xl`, 1280px) with `24px` page margins and `24px` gutters. Mobile uses a **Fluid Single-Column Grid** (`390px`) with `16px` page margins and `16px` gutters. Spacing follows a strict `4px` / `8px` rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` → `surface-container-lowest` `#FFFFFF` cards with crisp `1px` `outline-variant` borders) and subtle **ambient shadows** on interactive cards and sticky headers. Avoid heavy drop shadows or glassmorphic blurs.

## Shapes

Clean, structured corners balance institutional formality with modern approachability: `8px` default for buttons and inputs, `12px`–`16px` for service and course cards, `9999px` for status pills and category chips.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated—`120ms` for hover/focus state changes on buttons and portal cards, `220ms` decelerating for drawers and tabs. Only `transform`, `opacity`, and color properties animate.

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

- **Tone:** Clear, trustworthy, welcoming, and formal-yet-accessible Persian (معیار و محترمانه).
- **Terminology:** Use «مجتمع فنی راهیان», «دیپلم رسمی», «کلاس‌ها و دوره‌ها», «آزمون آنلاین», «نمونه کار طراحی سایت», «سازمان آموزش فنی و حرفه‌ای کشور».
- **Actions:** Verb-driven Persian CTAs such as «مشاهده دوره‌ها», «ثبت‌نام و مشاوره», «ورود به آزمون آنلاین», «دریافت اطلاعات دیپلم رسمی».
- **Numbers:** Use Persian or clean tabular numerals consistently for phone numbers (`۰۲۱-۵۵۵۴۱۶۰۶`, `۰۲۱-۵۵۰۱۰۷۸۸`, `۰۹۱۲۶۹۵۶۵۱۱`), stats, and schedules.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
