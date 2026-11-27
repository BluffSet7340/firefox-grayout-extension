---
version: alpha
name: "Grayscale Popup: Emerald Editorial"
description: >-
  A compact, calm, editorial design system for a Firefox extension popup (340px wide) with
  light and dark themes. One emerald accent; ink and white do the rest. Adapted from the
  "Sorry Bravia: Emerald Editorial" system, with the page-scale layout, display type and
  stat components removed.
colors:
  primary: "#087A58"
  primary-strong: "#066748"
  primary-ink: "#065F43"
  primary-soft: "#EEFAF5"
  primary-soft-2: "#DCF3EA"
  primary-border: "#B9E6D6"
  on-primary: "#FFFFFF"
  secondary: "#0D1117"
  on-secondary: "#FFFFFF"
  neutral: "#FFFFFF"
  surface: "#FFFFFF"
  surface-2: "#FBFCFD"
  surface-muted: "#F7F8FA"
  surface-sunken: "#F2F4F7"
  on-surface: "#363C47"
  on-surface-strong: "#0D1117"
  on-surface-variant: "#5B6472"
  on-surface-muted: "#697382"
  outline: "#E7EAEF"
  outline-strong: "#D6DBE3"
  error: "#D61F26"
  on-error: "#FFFFFF"
  dark-primary: "#34D399"
  dark-primary-strong: "#6EE7B7"
  dark-primary-ink: "#A7F3D0"
  dark-primary-soft: "#0F2A22"
  dark-primary-soft-2: "#14382D"
  dark-primary-border: "#1E5A45"
  dark-on-primary: "#04281C"
  dark-neutral: "#0D1117"
  dark-surface: "#151B23"
  dark-surface-2: "#1B222C"
  dark-surface-muted: "#10151C"
  dark-surface-sunken: "#090D12"
  dark-on-surface: "#C9D1D9"
  dark-on-surface-strong: "#F0F3F6"
  dark-on-surface-variant: "#9AA4B2"
  dark-on-surface-muted: "#8B95A5"
  dark-outline: "#232B36"
  dark-outline-strong: "#323C49"
  dark-error: "#F87171"
  dark-on-error: "#0D1117"
typography:
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: -0.03em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12.5px
    fontWeight: 500
    lineHeight: 1.5
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.16em
  hostname:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.02em
rounded:
  sm: 8px
  md: 12px
  lg: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 6px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 28px
  3xl: 40px
  section: 24px
  section-min: 16px
  gutter: 16px
  gutter-min: 12px
  popup-width: 340px
components:
  popup:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    width: 340px
    padding: 0px 16px 16px
  text-selection:
    backgroundColor: "{colors.primary-soft-2}"
    textColor: "{colors.primary-ink}"
  divider:
    backgroundColor: "{colors.outline}"
    height: 1px
  header:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.headline-md}"
    height: 48px
    padding: 0px 16px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    height: 40px
    padding: 0px 18px
  button-primary-hover:
    backgroundColor: "{colors.primary-strong}"
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    height: 40px
    padding: 0px 18px
  button-ghost-hover:
    backgroundColor: "{colors.surface-muted}"
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-strong}"
    rounded: "{rounded.full}"
    height: 40px
    width: 40px
  icon-button-hover:
    backgroundColor: "{colors.surface-muted}"
  text-link:
    textColor: "{colors.primary-ink}"
    typography: "{typography.body-sm}"
  pill-label:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.primary-ink}"
    typography: "{typography.label-mono}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  pill-label-off:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-mono}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  switch-on:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    width: 36px
    height: 20px
  switch-off:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.on-surface-variant}"
    rounded: "{rounded.full}"
    width: 36px
    height: 20px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 16px
  card-nested:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.sm}"
    padding: 12px
  card-callout:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.md}"
    padding: 16px
---

# Grayscale Popup: Emerald Editorial

## Overview

A compact, calm, editorial look for a small browser-extension popup. It should feel trustworthy
and quiet, like a well-made instrument panel: a few clear controls, no decoration, and nothing
the user has to think about twice.

White (or ink, in dark mode) surfaces, near-black headlines in a heavy geometric sans, one
emerald accent, small uppercase monospace labels, soft rounded cards, and generous but scaled-down
air. The popup is a single vertical stack: a header, then cards. It supports **both a light and a
dark theme**, and the user switches between them from inside the popup.

This system was adapted from a page-scale editorial system. Hero layouts, display headlines, big
stat numbers, tickers, dark full-width sections, timelines and document cards were removed because
they do not belong in a 340px popup.

## Colors

One accent; ink and white do the rest. Every token has a light value and a `dark-` counterpart.
**Dark theme rule: each component uses the `dark-` version of every color token it references**
(for example `surface` becomes `dark-surface`, `primary` becomes `dark-primary`).

### Light theme

- **Emerald (#087A58), `primary`:** the only brand color. Primary buttons, the "on" state of the
  switch, links and the focus ring. Clears 4.5:1 on white. Hover darkens to `primary-strong`.
- **Mint wash (#EEFAF5) with Deep Emerald text (#065F43):** pill labels in the "on" state and
  callout cards. `primary-border` outlines them; `primary-soft-2` is the text selection color.
- **Ink (#0D1117), `secondary`:** headlines and strong text.
- **Body text (#363C47), captions (#5B6472), meta (#697382):** a three-step grey ramp.
- **White (#FFFFFF), Mist (#F7F8FA), Sunken (#F2F4F7):** page and card, hover fill, and the
  "off" state of pills and switches.
- **Hairlines (#E7EAEF), stronger borders (#D6DBE3).**
- **Signal Red (#D61F26), `error`:** reserved for real warnings; not used in the main flow.

### Dark theme

- **Page:** `dark-neutral` #0D1117 (the system's ink). **Cards:** `dark-surface` #151B23.
  **Nested cards:** `dark-surface-2` #1B222C. **Off-state fills and inputs:** `dark-surface-sunken`
  #090D12. **Hover fill:** `dark-surface-muted` #10151C.
- **Accent:** `dark-primary` #34D399 (bright emerald). The light-theme emerald is too dark on ink
  and must never be used there. Hover lightens to `dark-primary-strong` #6EE7B7.
- **Text on the accent:** `dark-on-primary` #04281C (deep green-black), not white. White on bright
  emerald fails contrast.
- **Mint wash becomes a deep green tint:** `dark-primary-soft` #0F2A22 with `dark-primary-ink`
  #A7F3D0 text and `dark-primary-border` #1E5A45.
- **Text:** body #C9D1D9, strong #F0F3F6, captions #9AA4B2, meta #8B95A5. All pass 4.5:1 on every
  dark surface they sit on.
- **Hairlines:** #232B36; stronger borders #323C49.

Both themes meet WCAG AA 4.5:1 for all text. State must never be communicated by color alone:
always pair color with a text label ("On" / "Off").

## Typography

**Plus Jakarta Sans** carries everything a person reads; **JetBrains Mono** carries labels and
the website hostname, so facts look like data.

- **Headline (`headline-md`):** ExtraBold (800), 18px, tight tracking, leading 1.1. Used once, in the header.
- **Body (`body-md`):** 14px, leading 1.6.
- **Caption (`body-sm`):** 12.5px, medium weight, for helper text and status sources.
- **Button and control labels (`label-lg`):** 14px semibold.
- **Mono labels (`label-mono`):** 10px, uppercase, 0.16em tracking. 10px is the floor; never smaller.
- **Hostname (`hostname`):** 12px mono, normal case, shown exactly as the site's hostname.

Never synthesise bold, and never use more than two weights in one block.

## Layout

A single fixed-width column, **340px wide**, with 16px side padding. Height follows content.

- **Vertical rhythm:** 12px between cards, 16 to 24px between groups.
- **Spacing scale:** 4, 6, 12, 16, 20, 28, 40px.
- **Card internals:** a mono pill label on top, then content 8 to 12px below, then the action.
- **Controls** span the full card width where they are the main action; a switch sits at the end
  of a row with its label at the start.
- Every interactive element is at least 40px tall.

## Elevation & Depth

Depth comes from soft shadows on cards in light mode and from **surface lightness** in dark mode.
Shadows are kept tight because the popup window clips anything that spreads far. Never colored.

- **Light, card resting:** 0 1px 2px rgba(13,17,23,.06) and 0 4px 10px -6px rgba(13,17,23,.14).
- **Light, raised (button hover):** 0 2px 4px rgba(13,17,23,.06) and 0 8px 18px -10px rgba(13,17,23,.22).
- **Dark, card resting:** 0 1px 2px rgba(0,0,0,.4). **Dark, raised:** 0 6px 14px -8px rgba(0,0,0,.6).
  In dark mode, cards separate from the page by being lighter, plus a 1px hairline.

Interactive cards and buttons lift 1px on hover and step up one shadow level.

## Shapes

**Soft and friendly, never sharp.** Nested cards and small elements use 8px, cards 12px, large
panels 16px. Buttons, pill labels, switches and icon buttons are full pills or circles. Do not mix
sharp corners into this system.

## Iconography

**Phosphor Icons**, Regular weight, bundled locally. 20px in the header and buttons, 16px inline.
Icons inherit `currentColor` so they follow the theme. Icons used: `circle-half` (brand mark),
`sun` and `moon` (theme control), `globe-simple` (site), `prohibit` (restricted page).

## Components

- **Header:** 48px tall, `surface`, 1px bottom hairline. Brand mark (`circle-half`) and name at the
  start in `headline-md`; the theme icon button at the end.
- **Primary button:** emerald pill, 40px tall, 14px semibold text (white in light, `dark-on-primary`
  in dark), full width inside a card. Hover: deeper (light) or lighter (dark) emerald and a 1px lift.
- **Ghost button:** surface fill with a 1px hairline and ink text. Hover: mist fill.
- **Icon button:** 40px circle, surface fill, ink icon, hairline border. Hover: mist fill. Used for the theme control.
- **Text link:** 12.5px, deep emerald (`primary-ink`), underlined on hover. Used for "Use all-sites setting".
- **Pill label:** mint pill with an emerald border and 10px mono uppercase text. Used as the
  card eyebrow ("This site", "All sites") and as the status badge ("On"). The "off" variant uses the
  sunken fill, caption-grey text and a hairline border.
- **Switch:** 36 by 20px pill track inside a 40px-tall row. On: emerald track with a white thumb
  (dark theme: bright emerald track with a `dark-on-primary` thumb). Off: sunken track with a
  stronger hairline border and a grey thumb. Always has a visible text label beside it.
- **Card:** surface, 1px hairline, 12px radius, 16px padding, resting shadow.
- **Callout card:** mint fill with emerald border, for the one message that needs attention (the
  "cannot filter this page" state). Contains an icon, a short headline, and one sentence.
- **Divider:** 1px hairline.

**Motion:** one easing curve, cubic-bezier(0.22, 1, 0.36, 1). Hover and switch changes take 0.18s.
No scroll reveals; popup content is visible immediately. Respect reduced-motion by removing
transitions.

## Do's and Don'ts

- Do keep emerald as the only accent; let ink and white do the rest.
- Do design every screen in both light and dark.
- Do put a mono pill label above every card.
- Do pair every color state with a text label.
- Do keep text at WCAG AA 4.5:1 or better and show a visible focus ring (2px emerald, 3px offset) on every control.
- Do keep touch targets at least 40px tall.
- Don't use bright emerald on light surfaces, or deep emerald on dark ones.
- Don't add gradients, glows, or colored shadows.
- Don't center long text; the popup is left-aligned.
- Don't add decoration, illustrations, or extra sections. If an element does not help the user apply or remove the filter, remove it.
