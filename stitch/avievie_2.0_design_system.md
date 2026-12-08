---
name: "AviEvie Editorial"
description: "Warm paper editorial design system for AviEvie, pairing a wide-bowled Didone serif with crisp neo-grotesque geometry and sharp architectural planes."
---

## Overview

AviEvie Editorial is a quiet-luxury e-commerce design system built for contemporary Indian womenswear and menswear. Rather than relying on loud promotional banners, heavy drop shadows, or ornate gold gradients, it lets tactile garment photography and generous warm-paper whitespace carry the brand's authority.

The target audience is style-conscious urban professionals (25–40) shopping for tailored work-to-evening pieces and refined festive wear. Every surface is calm, easy on the eyes, and structured for effortless browsing—inviting repeat visits through editorial restraint, clear fabric transparency, and frictionless sizing.

## Colors

The palette rests on a warm, matte off-white paper ground (`surface`) paired with deep warm charcoal ink (`on-surface`) and stone taupe secondary tones (`secondary`, `outline`). A single restrained terracotta-sienna accent (`accent`) appears sparingly for active indicators or seasonal highlights, while all other color lives inside the editorial garment photography.

```yaml
colors:
  primary: "#1D1B19"
  on-primary: "#FFFFFF"
  primary-container: "#32302E"
  on-primary-container: "#F6EFEC"
  secondary: "#675D52"
  on-secondary: "#FFFFFF"
  secondary-container: "#EFE0D3"
  on-secondary-container: "#211A12"
  accent: "#9E3B2E"
  on-accent: "#FFFFFF"
  background: "#FCF9F4"
  on-background: "#1C1C19"
  surface: "#FCF9F4"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F6F3EE"
  surface-container: "#F0EDE9"
  surface-container-high: "#EBE8E3"
  surface-container-highest: "#E5E2DD"
  on-surface: "#1C1C19"
  on-surface-variant: "#4B4640"
  outline: "#7D766F"
  outline-variant: "#CEC5BD"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
```

## Typography

A three-voice editorial hierarchy pairs **Bodoni Moda** (wide-bowled Didone serif, with optical size pinned high on poster-scale headlines and italic for lyrical sub-captions) with **Raleway** for crisp navigation, product metadata, and body copy, and **Spline Sans Mono** for garment SKUs, sizing codes, and tabular prices. Every display level above `32px` defines a `-mobile` counterpart.

```yaml
typography:
  display-xl:
    fontFamily: "Bodoni Moda"
    fontSize: 96px
    fontWeight: 400
    lineHeight: 96px
    letterSpacing: -2px
  display-xl-mobile:
    fontFamily: "Bodoni Moda"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Bodoni Moda"
    fontSize: 56px
    fontWeight: 400
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Bodoni Moda"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Bodoni Moda"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Bodoni Moda"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Bodoni Moda"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Raleway"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.2px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 1.4px
  label-sm:
    fontFamily: "Raleway"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 1.2px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.4px
```

## Layout & Spacing

The storefront uses a full-bleed fluid editorial canvas (`max-w-[1440px]` centered with `32px`–`48px` page margins on desktop, `20px` on mobile) built on a 12-column CSS Grid. Featured seasonal edits sit in a 3-column showcase row above a uniform 4-column product catalogue grid, separated by generous vertical pauses.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 40px
```

## Elevation & Depth

Surfaces are flat, matte, and unshadowed. Hierarchy comes from tonal stepping (`surface` → `surface-container-low` → `surface-container`), crisp `1px` `outline-variant` hairline borders on product cards, and deliberate Z-axis layering in the hero where the monumental Didone wordmark intersects the campaign photograph.

## Shapes

Every image plane, product card, button, and input field uses sharp, architectural `0px` corners (`rounded-none`) to evoke bespoke tailoring and editorial print. Only tiny swatch indicators or badge dots may use `full` (`9999px`).

```yaml
rounded:
  none: 0px
  sm: 0px
  DEFAULT: 0px
  md: 2px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained and tactile. Hovering a product card smoothly reveals a quick-size bar (`XS`–`XL`) and subtle image scale (`1.03`), while drawers (shopping bag, quick-view) slide in with a calm decelerating curve. Nothing bounces or loops for decoration.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone**: Calm, confident, and tactile—never urgent, pushy, or discount-heavy. Avoid exclamation marks, "80% OFF" badges, or hype copy.
- **Capitalisation**: Sentence case for product titles and editorial prose; tracked uppercase (`tracking-widest`) for tiny navigation links, category tags, and action labels.
- **Terminology**: Use "Bag" (not "Cart"), "Atelier" or "Our Story", and "Edit" for curated collections.
- **Pricing**: Format Indian Rupee prices cleanly with `tabular-nums` (e.g., `₹4,999`) without cluttering cards with crossed-out inflated regular prices.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Drawer** → `@components/drawer.html` — `drawer-left`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
