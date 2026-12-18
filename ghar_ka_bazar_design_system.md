---
name: "Ghar Ka Bazar Design System"
description: "Crisp, trustworthy Indian multi-vendor e-commerce design system built on Royal Blue, clean white surfaces, and bilingual Mulish + Instrument Sans + Noto Sans Devanagari typography."
---

## Overview

Ghar Ka Bazar ("हर घर की पसंद, एक ही बाज़ार!") is India's next-generation multi-vendor e-commerce marketplace. The design system balances the high-efficiency shopping clarity of Flipkart and Amazon with the editorial polish of Myntra and the approachable affordability of Meesho. Built for mobile-first Indian shoppers and enterprise-grade seller/admin workflows, the aesthetic is **Corporate Modern with Warm Approachability**: clean white product canvases, Royal Blue brand anchors, subtle elevation, generous whitespace, and crisp bilingual typography.

## Colors

The palette is anchored by **Royal Blue** (`#1769FF`) for primary actions, navigation accents, and brand recognition, paired with **Deep Blue** (`#123B78`) for high-trust headers and **Secondary Blue** (`#EAF2FF`) for soft active states and category highlights. Backgrounds stay crisp (`#FFFFFF` main, `#F5F7FB` secondary) so product photography takes center stage. Semantic status colors (`success`, `warning`, `error`) and **Premium Accent** (`#FFB547`) are reserved strictly for ratings, deals, badges, and transactional feedback.

- **Primary & Deep Blue:** Drive primary CTAs, active navigation, and trust headers.
- **Surfaces & Text:** High-contrast ink (`#172033`) and slate secondary text (`#697586`) on pure white (`#FFFFFF`) and cool mist (`#F5F7FB`) surfaces.
- **Semantic & Accent:** Green (`#16A36A`) for verified savings/stock, Amber (`#F5A623`) for low-stock warnings, Red (`#E5484D`) for urgent flash deals/errors, and Warm Gold (`#FFB547`) for star ratings and loyalty rewards.

```yaml
colors:
  primary: "#1769FF"
  on-primary: "#FFFFFF"
  deep-blue: "#123B78"
  on-deep-blue: "#FFFFFF"
  secondary-blue: "#EAF2FF"
  on-secondary-blue: "#123B78"
  surface: "#FFFFFF"
  on-surface: "#172033"
  surface-secondary: "#F5F7FB"
  on-surface-secondary: "#677283"
  surface-container: "#EFF0FC"
  on-surface-container: "#172033"
  outline: "#E1E2EE"
  outline-variant: "#C5C6D2"
  success: "#16A36A"
  on-success: "#282828"
  success-container: "#E8F8F0"
  on-success-container: "#0E6240"
  warning: "#F5A623"
  on-warning: "#172033"
  error: "#E5484D"
  on-error: "#181818"
  error-container: "#FDECEC"
  on-error-container: "#93000A"
  premium-accent: "#FFB547"
  on-premium-accent: "#172033"
```

## Typography

Ghar Ka Bazar pairs **Mulish** for clean, modern geometric campaign headlines and section titles with **Instrument Sans** for ultra-crisp product cards, prices, filters, and dense marketplace tables. **Noto Sans Devanagari** is included for Hindi taglines, localized navigation, and regional promotions. All prices, discounts, and countdown timers use `tabular-nums` so numbers align cleanly across product grids.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Mulish"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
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
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.25px
  hindi-display:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
```

## Layout & Spacing

The storefront uses a **12-column responsive grid** capped at `1360px` max-width on desktop with `24px` outer page margins and `16px` gutters, collapsing to a 2-column product grid on mobile (`390px`) with `12px` gutters and `16px` page margins. A strict `4px` / `8px` base rhythm ensures product cards, category tiles, and promotional banners align cleanly without visual clutter.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section-sm: 32px
  section-lg: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies primarily on clean surface contrast (`#FFFFFF` cards on `#F5F7FB` page sections) and crisp `1px` hairline borders (`#E1E2EE`) rather than heavy drop shadows. Interactive product cards and floating popovers (search suggestions, cart drawer, PIN code modal) use a soft, diffused ambient shadow (`0 8px 24px -4px rgba(18, 59, 120, 0.08)`) on hover or open state. Glassmorphism and backdrop blurs are avoided to keep the marketplace fast and crisp.

## Shapes

Rounded corners communicate friendliness and modern Indian retail polish while keeping product thumbnails crisp. Cards and banners use `12px`–`16px` radii, buttons and inputs use `8px`–`10px`, and promotional badges, category chips, and search bars use pill (`9999px`) or `6px`–`8px` corners depending on density.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, purposeful, and restrained. Button presses, wishlist heart toggles, and card hover lifts complete within `150ms`, while drawers and modals decelerate smoothly over `220ms`. Only `transform`, `opacity`, and `color` properties are animated, respecting `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, trustworthy, and straightforward — helpful like a knowledgeable neighbourhood store owner with the precision of a national marketplace. Bilingual support pairs clear English UI labels with natural Hindi (`हर घर की पसंद, एक ही बाज़ार!`).
- **Capitalisation:** Sentence case for body copy, alerts, and product descriptions; Title Case for category names, navigation links, and primary CTAs (`Add to Cart`, `Buy Now`, `Check Delivery`).
- **Numbers & Currency:** Always format Indian Rupees with the `₹` symbol and Indian numbering system (`₹1,49,999`, `₹499`, `40% OFF`), paired with `+91` phone numbers and 6-digit Indian PIN codes (`110001`, `400001`).
- **Action Labels:** Verb-driven and specific (`Add to Cart`, `Check PIN`, `Explore Electronics`, `Become a Seller`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
