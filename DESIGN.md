---
name: shamah.dev
description: Personal portfolio for Shaddam Amru Hasibuan — Frontend Product Engineer
colors:
  paper: "#FFFBF4"
  surface: "#F5F0E8"
  ink: "#2B2B2B"
  body: "rgba(43, 43, 43, 0.88)"
  muted: "#746960"
  subtle: "#9A8F85"
  border: "rgba(43, 43, 43, 0.11)"
  selection-ink: "#A87B4F"
  dark-paper: "#16140F"
  dark-surface: "#211E18"
  dark-ink: "#F5F0E8"
typography:
  serif: "Newsreader Variable, Iowan Old Style, Palatino, Georgia, serif"
  sans: "Inter Variable, system-ui, -apple-system, sans-serif"
  mono: "Departure Mono, ui-monospace, SFMono-Regular, Menlo, monospace"
rounded:
  inner: 12px
  card: 16px
  full: 9999px
---

# Design System: shamah.dev

## 1. Overview

**Creative Direction: Warm Archival Editorial + Bento Index**

Pairs a warm cream paper canvas (`#FFFBF4`) and parchment surfaces (`#F5F0E8`) with warm charcoal ink (`#2B2B2B`), taupe metadata (`#746960`), and sepia text selection (`#A87B4F`), alongside a warm espresso dark mode (`#16140F`). Typography combines **Newsreader** editorial serif headings, **Inter** neo-grotesque body copy, and uppercase **Departure Mono** technical labels — anchored by the live cursor-tracking duck mascot display picture.

## 2. Layout Architecture

- **Floating Pill Navigation (`TopNav.astro`)**: Centered translucent pill bar (`#FCFCFC/88`, `1px` border `#EEEEED`, active pill `#F0F0EE`) paired with a live Jakarta (`WIB`) monospace clock on desktop.
- **Asymmetric 12-Column Shell**:
  - **Left Sticky Sidebar (4 cols)**: Live `<DuckMascot />` display picture (eyes and beak follow the cursor), signature red pen-strike name swap (`Shaddam` → `shamah`), editorial soft-vs-ink bio, tactile pill CTAs, and social links.
  - **Right Bento Canvas (8 cols)**: Modular 2-column bento sections for Featured Builds (`Kappa`, `Primordium`, `Finn` + archive), Craft & Disciplines, Work & Community, and Contact Signoff.

## 3. Interaction & Motion

- **Live Duck Mascot**: Smooth `requestAnimationFrame` lerp parallax on the SVG eyes and beak following pointer coordinates, plus subtle periodic blinking.
- **Name-Swap Strike**: Hand-drawn red SVG strike-through + handwritten `shamah` annotation on hover/focus.
- **Scroll Reveals**: GPU-composited `transform` and `opacity` reveals on work screenshots via `motion`.
- **Accessibility**: Full `prefers-reduced-motion` compliance, visible `:focus-visible` outlines, WCAG AA contrast on all light surfaces, and semantic landmarks.
