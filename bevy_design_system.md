---
name: "Bevy Design System"
description: "A refined forest-green and warm-cream editorial design system for Bevy premium firm tofu by U K Food Industries."
---

## Overview

Bevy is a premium firm tofu brand by U K Food Industries, rooted in Hattargi, Belagavi, Karnataka, India. The brand personality embodies simplicity, goodness, quality, versatility, and the joy of everyday cooking. 

The visual identity is defined by a refined forest-green and warm-cream editorial aesthetic, blending classical sophistication with clean modern culinary warmth. Deep earthy greens anchor the natural plant-powered origin of soybeans, while warm ivory and soft cream surfaces create an inviting kitchen atmosphere. Headings feature the expressive serif Playfair Display, paired with clean and legible Raleway sans-serif for body and navigation.

## Colors

The color system uses deep forest green as the primary anchor, supported by warm ivory surfaces and muted sage accents. It avoids synthetic, overly saturated tones in favor of grounded, natural organic hues.

- **Primary:** Deep forest green (#244B35), embodying natural plant power and thoughtful craftsmanship.
- **Secondary:** Muted sage (#A6B39A), providing soft natural contrast for secondary badges and subtle borders.
- **Accent:** Warm charcoal (#292A26) and warm ivory accents for refined contrast.
- **Surfaces:** Warm ivory (#F8F4E9) and soft cream (#EFE8D8) for an inviting culinary feel.

```yaml
colors:
  forest-deep: "#183A2A"
  forest-primary: "#244B35"
  sage-muted: "#A6B39A"
  charcoal-warm: "#292A26"
  cream-soft: "#EFE8D8"
  ivory-warm: "#F8F4E9"
  light:
    primary: "#244B35"
    on-primary: "#FFFFFF"
    primary-container: "#E5ECE7"
    on-primary-container: "#183A2A"
    secondary: "#436551"
    on-secondary: "#FFFFFF"
    secondary-container: "#EFE8D8"
    on-secondary-container: "#292A26"
    surface: "#F8F4E9"
    on-surface: "#292A26"
    surface-variant: "#EFE8D8"
    on-surface-variant: "#3A3C36"
    outline: "#828F77"
    outline-variant: "#D2CABA"
  dark:
    primary: "#8DB49B"
    on-primary: "#0A2416"
    primary-container: "#183A2A"
    on-primary-container: "#C8DECF"
    secondary: "#B8C9BD"
    on-secondary: "#1E3426"
    secondary-container: "#2B3C30"
    on-secondary-container: "#DDE8DF"
    surface: "#18201B"
    on-surface: "#EFE8D8"
    surface-variant: "#253028"
    on-surface-variant: "#C2CBC3"
    outline: "#7A8A7C"
    outline-variant: "#3E4C41"
```

## Typography

The typography leverages an editorial pairing: **Playfair Display** for expressive, warm, and sophisticated headings, paired with **Raleway** for clean, readable sans-serif navigation, body copy, and UI controls.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 64px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Playfair Display"
    fontSize: 42px
    fontWeight: 600
    lineHeight: 48px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Playfair Display"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Playfair Display"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: 0px
  headline-md-mobile:
    fontFamily: "Playfair Display"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0.15px
  title-md:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.15px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0.25px
  body-md:
    fontFamily: "Raleway"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.25px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.5px
  label-md:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Raleway"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.5px
```

## Layout & Spacing

The layout is built on an 8px modular grid scale. Desktop experiences use a max-width container of 1280px with generous margins (32px to 64px) for an airy editorial feel. Mobile layouts adapt down to fluid columns with 16px to 20px gutters.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  gutter-2xl: 48px
  section-sm: 48px
  section-md: 72px
  section-lg: 96px
  page-margin: 24px
```

## Elevation & Depth

Bevy adopts a flat, tactile editorial aesthetic. Hierarchy is established through generous whitespace, high color contrast, tonal background layers (cream on ivory, forest green on cream), and delicate low-contrast outlines. Hard drop shadows and glossy glassmorphism are avoided. Soft ambient shadows (4px to 12px blur, 6% opacity) are used only on interactive cards during hover.

## Shapes

Shapes reflect natural organic geometry: soft rounded corners that convey warmth and gentleness without appearing childish or overly bubbly.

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

Motion is subtle, dignified, and responsive. Recipe carousels glide with soft easing, while cards and buttons feature calm 200ms opacity and translateY transitions. Reduced motion settings are strictly respected.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

The voice of Bevy is warm, honest, thoughtful, and unhurried. 
- **Tone:** A promise of goodness. Natural, approachable, reliable.
- **Copy rules:** Strict adherence to verified product facts. Firm tofu only. Never claim unverified certifications, organic claims, or speculative nutrition claims.
- **Brand hierarchy:** Bevy is the consumer brand; U K Food Industries is the respected manufacturer based in Hattargi, Belagavi, Karnataka, India.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html`: `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html`: `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html`: `input-field-text`, `input-field-icon`
