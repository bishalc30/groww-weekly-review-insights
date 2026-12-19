---
name: "Review Pulse"
description: "Calm, minimal Indian fintech design system for internal product and support intelligence dashboards."
---

## Overview

Review Pulse is an internal product and support intelligence dashboard designed with a calm, minimal Indian fintech aesthetic. The interface prioritizes generous whitespace, crisp 1px card boundaries, and restrained color usage so product and support leads can scan weekly app store review insights, verify fee explainers, and complete human-in-the-loop approval without visual noise.

## Colors

The palette is anchored on pure white surfaces, dark slate-grey primary text (`#44475B`), and a single vibrant mint green accent (`#00D09C`) reserved for primary actions, active highlights, and positive deltas. Soft red (`#EB5B3C`) appears strictly for negative week-over-week changes and warnings.

- **Mint (`#00D09C`):** Primary action buttons, positive trend chips, approval gate border, and key observation highlights. Paired with deep forest ink (`#002116`) for accessible text contrast.
- **Soft Red (`#EB5B3C`):** Negative week-over-week deltas and warning states, paired with soft blush surfaces (`#FFEDE9`) and deep rust text (`#8C1800`) for badges.
- **Neutral Ink & Surfaces:** Pure white (`#FFFFFF`) background and card fills, `#44475B` primary text, `#7C7E8C` secondary metadata, and `#E9E9EB` 1px card borders.

```yaml
colors:
  surface: "#FFFFFF"
  on-surface: "#44475B"
  on-surface-muted: "#70717E"
  surface-subtle: "#F8F9FA"
  on-surface-subtle: "#44475B"
  border: "#E9E9EB"
  mint: "#00D09C"
  on-mint: "#002116"
  mint-soft: "#E8FBF6"
  on-mint-soft: "#00513B"
  mint-tint: "#F4FFF7"
  on-mint-tint: "#003828"
  soft-red: "#EB5B3C"
  on-soft-red: "#3D0600"
  soft-red-surface: "#FFEDE9"
  on-soft-red-surface: "#8C1800"
  chart-bugs: "#EB5B3C"
  chart-fees: "#00D09C"
  chart-kyc: "#4F46E5"
  chart-orders: "#D97706"
  chart-upi: "#7C7E8C"
```

## Typography

Clean sans-serif typography using **Inter** across all headings, body copy, and UI controls, with medium-weight (`500`–`600`) headings and generous line heights for effortless scanning. **Source Code Pro** is used for technical identifiers and passcode inputs. All numeric metrics use `tabular-nums`.

```yaml
typography:
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.5px
```

## Layout & Spacing

Desktop-first single-page layout centered at `1280px` max width with generous vertical breathing room between sections. On mobile viewports, multi-column card grids collapse cleanly to a single column and header controls expand to full width. Built on a strict `4px` / `8px` spacing scale.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  section: 40px
```

## Elevation & Depth

Flat-first elevation using crisp `1px solid #E9E9EB` borders on white cards paired with an ultra-subtle ambient shadow (`0 1px 3px rgba(68, 71, 91, 0.04)`). The Approval Gate panel uses a distinct `1.5px` mint border (`#00D09C`) to anchor the primary human sign-off step.

## Shapes

Cards and major containers use `12px` rounded corners (`rounded-md`), buttons and form inputs use `8px` (`rounded`), and status/delta chips use full pill radii (`rounded-full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated—limited to hover color shifts, subtle border highlights, and state feedback on approval actions. No decorative or looping animations.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Direct, factual, and operational. Headings use sentence case. Numbers use tabular alignment and Indian/international clarity (`18 Dec 2026`, `195`, `+9 vs last week`). Action buttons name the exact outcome (`Approve`, `Reject`, `Copy`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
