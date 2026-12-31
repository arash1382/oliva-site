---
name: "OLIVA — Contemporary Luxury Editorial Commerce"
description: "Editorial-led Persian RTL luxury e-commerce design system for OLIVA (اُلیوا), blending Flamingo Estate's photographic storytelling with Petrossian's commercial clarity and Maison Gabrielle's specialty spice architecture."
---

## Overview

OLIVA (اُلیوا) is a **Contemporary Curated Commerce** brand offering distinctive, carefully selected spices, teas, herbal infusions, pickles, and fine pantry goods («سفرهٔ رنگین»). The design language combines warm **Terracotta (`#A33F29`)** as the primary commercial action color, **Forest (`#35534A`)** for editorial storytelling and secondary brand expression, **Saffron (`#DFAD59`)** as a controlled accent, and **Cream (`#FCFAF5`)** / **Paper (`#F3ECDF`)** surfaces with **Ink (`#29251F`)** Persian typography.

**Directionality & Negative Constraints:**
- All interfaces are strictly **RTL (`dir="rtl"`, `lang="fa"`)** using the supplied **IRANSansX** font family exclusively.
- **Never** apply negative `letter-spacing` to connected Persian characters.
- **Never** use charcoal (`#29251F`), olive, or saffron as the primary commercial purchase button color; **Terracotta (`#A33F29`)** is the single primary commercial action color.
- **Never** use `backdrop-blur` glassmorphism across unrelated cards, modals, or sections; `backdrop-blur` is permitted **exclusively** on **State B — Scrolled Sticky Glass Header**.
- **Never** use generic black-and-gold templates, heavy drop shadows, pill-shaped primary buttons, or thick card borders.

## Colors

Authoritative semantic color architecture from OLIVA Prototype V3.2, verified for WCAG AA contrast:

- **Primary / Commercial Action (`#A33F29` Terracotta):** Primary purchase buttons (`افزودن به سبد خرید`, `خرید آنی`, `تسویه‌حساب`, `تایید سفارش`), active commercial controls, and primary conversion CTAs. Hover / Dark: `#722B20`; Pressed: `#5A2017`; Disabled: `#B8ADA0`.
- **Secondary / Editorial Brand (`#35534A` Forest):** Editorial feature bands, footer ground, story panels, and supporting actions (`#243A33` hover).
- **Controlled Accent (`#DFAD59` Saffron):** Packaging highlights, active navigation underlines, and restrained editorial marks (never primary purchase buttons).
- **Surfaces (`#FCFAF5` Cream / `#F3ECDF` Paper / `#FFFFFF` Pure White):** Warm cream main canvas, paper secondary panels, and pure white product/card surfaces.
- **Typography & Borders (`#29251F` Ink / `#675F54` Muted / `#D7CCBD` Line):** Warm ink text, muted supporting copy, and crisp hairline dividers.
- **Focus Indicator (`#116C79` Focus Teal):** High-visibility keyboard focus ring (`outline-focus`).

```yaml
colors:
  primary: "#A33F29"
  on-primary: "#FFFFFF"
  primary-dark: "#722B20"
  action-hover: "#722B20"
  action-pressed: "#5A2017"
  action-disabled: "#B8ADA0"
  secondary: "#35534A"
  on-secondary: "#FFFFFF"
  forest-dark: "#243A33"
  accent: "#DFAD59"
  on-accent: "#29251F"
  saffron: "#DFAD59"
  terracotta: "#A33F29"
  terracotta-dark: "#722B20"
  forest: "#35534A"
  cream: "#FCFAF5"
  paper: "#F3ECDF"
  ink: "#29251F"
  muted-text: "#675F54"
  line: "#D7CCBD"
  focus: "#116C79"
  surface: "#FCFAF5"
  surface-pure: "#FFFFFF"
  surface-stone: "#F3ECDF"
  surface-paper: "#F3ECDF"
  on-surface: "#29251F"
  on-surface-muted: "#675F54"
  outline: "#8C8275"
  outline-variant: "#D7CCBD"
  subtle-divider: "#D7CCBD"
  error: "#B3261E"
  on-error: "#FFFFFF"
  success: "#35534A"
  on-success: "#FFFFFF"
  warning: "#925E12"
  info: "#116C79"
```

## Typography

OLIVA uses the supplied **IRANSansX** variable/multi-weight Persian typeface exclusively, with generous Persian line heights (`1.45`–`1.75` for body, `1.25`–`1.35` for display/headlines), zero negative letter spacing, and `tabular-nums` for all prices, weights, and quantities. Avoid excessive bold weights; rely on scale, weight contrast (`300`/`400`/`500`/`600`), and color hierarchy.

```yaml
typography:
  display-lg:
    fontFamily: "IRANSansX"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "IRANSansX"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "IRANSansX"
    fontSize: 34px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "IRANSansX"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "IRANSansX"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: 0px
  title-lg:
    fontFamily: "IRANSansX"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 30px
    letterSpacing: 0px
  title-md:
    fontFamily: "IRANSansX"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IRANSansX"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  body-md:
    fontFamily: "IRANSansX"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "IRANSansX"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IRANSansX"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "IRANSansX"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "IRANSansX"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

A **12-column editorial grid** inside a `1440px` maximum container width with generous outer margins (`16px`–`24px` mobile, `48px`–`64px` desktop) and an `8px` base spacing rhythm.

- **Responsive Product Grid:** Product listings use `grid-cols-2` on mobile (`320px`–`430px` with `12px`–`16px` gap and Wishlist heart overlaid on the image so the purchase button/stepper spans the full card width), `sm:grid-cols-2 md:grid-cols-3` on tablet, and `lg:grid-cols-3 xl:grid-cols-4` on desktop alongside the `250px` right-hand filter sidebar (or `lg:grid-cols-4` on full-width recommendation bands). Low-inventory categories preserve the same column track sizing so cards never stretch across the full row.
- **Viewport-Aware Heights:** Avoid rigid page-level `min-h-[884px]` or `min-h-[1024px]` wrappers that create excessive empty space; use `min-h-[100dvh] flex flex-col` with `flex-1` main content.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Flat editorial layering with alternating **Cream (`#FCFAF5`)**, **Paper (`#F3ECDF`)**, and **Pure White (`#FFFFFF`)** section surfaces (`surface` ↔ `surface-paper` ↔ `surface-pure`) to create depth without heavy drop shadows. Crisp `1px` hairline dividers (`line` `#D7CCBD`) separate structural bands. The scrolled sticky header uses a restrained frosted-glass surface (`bg-surface/85 backdrop-blur-md`).

## Shapes

Restrained architectural geometry: crisp `4px`–`8px` corners on buttons, inputs, variant selectors, and cards, with `9999px` reserved strictly for circular badges or pill filter chips.

```yaml
rounded:
  none: 0px
  xs: 2px
  DEFAULT: 4px
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Unobtrusive, tactile transitions for hover image zooms (`transform`), drawer slides, and button state shifts. Respect `prefers-reduced-motion` and never animate layout properties.

```yaml
motion:
  fast:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  panel:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  carousel:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Cultured, calm, sensory, and authoritative—never pushy, promotional, or cliché.
- **Language:** Natural, refined Persian (`فارسی معیار و ادبیِ معاصر`).
- **Action labels:** Clear verb-led Persian retail copy (`افزودن به سبد خرید`, `مشاهده مجموعه`, `انتخاب وزن`).
- **Numbers & Currency:** Persian numerals or clean tabular figures with `تومان` and clear gram/kilogram weight labels (`۵۰ گرم`, `۱۰۰ گرم`).

## Buttons & Touch Targets

OLIVA's button system enforces strict optical proportions between container width, height, horizontal padding, icon sizing, and **IRANSansX** typography (`tabular-nums` for counters, zero negative letter-spacing):

- **Small / Compact (`btn-sm`):** `44px` height (`h-11`), `12px–16px` horizontal padding (`px-3`–`px-4`), `12px` Medium (`text-label-sm font-medium`, line-height `18px`), `18px` icon, `6px` icon-label gap (`gap-1.5`), `4px` radius (`rounded-xs`). Compact product cards (mobile 2-column and desktop multi-column grids) use `افزودن به سبد` with `whitespace-nowrap` so the label never wraps onto two lines. On 2-column mobile product cards (`320px`–`430px`), the Wishlist button sits over the top-left corner of the product image (`w-10 h-10` with `44px` touch hit area) so the primary purchase button and Quantity Stepper (`+ | qty | −`) span the full card width without compressing Persian text.
- **Medium / Standard (`btn-md`):** `44px` height (`h-11`), `20px` horizontal padding (`px-5`), `13px` Medium (`text-label-md font-medium`, line-height `20px`), `18px` icon, `8px` icon-label gap (`gap-2`), `4px` radius. Used on standard actions and forms.
- **Large / Primary (`btn-lg`):** `48px` height (`h-12`), `24px–28px` horizontal padding (`px-6`–`px-7`), `14px` Semibold (`text-label-lg font-semibold`, line-height `20px`), `20px` icon, `10px` icon-label gap (`gap-2.5`), `4px` radius. Used on Product Detail pages (`افزودن به سبد خرید`), hero/primary CTAs, and Checkout.
- **Icon Only (`btn-icon`):** `44 × 44px` (`w-11 h-11`) for mobile and card Wishlist controls with `20px–22px` icons (`8px` / `gap-2` separation from the purchase button), and `40 × 40px` (`w-10 h-10`) for compact desktop icon controls.
- **Quantity Stepper Consistency:** Switching between `افزودن به سبد` / `افزودن به سبد خرید` and `[ + | qty | −/delete ]` preserves the exact width and height (`44px` on cards, `48px` on PDP) with zero layout shift and a `10`-unit demo inventory cap.

## Shared Data, State & Product Education

- **Unified Catalog & Editorial Model:** All desktop and mobile screens share the exact same 10-item product catalog and 6-article OLIVA Magazine model. All 6 spice items use a single standard `80g` (`۸۰ گرم`) weight without a weight selector; tea items support `100g` (`۱۰۰ گرم`) and `200g` (`۲۰۰ گرم`, with demo 200g pricing explicitly noted); pickles & condiments use `300g` (`۳۰۰ گرم`). Origin filters and standalone origin attributes are omitted.
- **Empty Initial Session State:** A new customer session starts with an empty cart (`[]`) and empty wishlist (`[]`). Populated cart, wishlist, empty, loading, error, and success states are documented on dedicated state/QA artboards (`html/InteractionStates.html`) rather than via prototype toggle buttons on customer-facing screens.
- **Simplified Editorial PDP Hierarchy:** Product Detail pages follow a concise 5-part editorial commerce layout: (A) Primary Purchase Area, (B) «درباره این محصول» single concise paragraph, (C) Ingredients & Product Information with discreet pending-info note when commercial label details are unverified, (D) Practical Usage / Brewing / Serving guide with direct contextual deep links to OLIVA Magazine articles, and (E) Compact Relevant Product Recommendations («طعم‌هایی که کنار هم بهترند»).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Brand Logo** → `@components/logo.html` — `logo-primary`, `logo-dark`, `logo-reverse`, `logo-secondary` (`images/oliva-logo.svg`, `viewBox="0 0 75.03 87.25"`, min height `24px`)
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`, `quantity-stepper`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
