---
name: shamah.dev
description: Personal portfolio for Shaddam Amru Hasibuan — Frontend Product Engineer
colors:
  paper: "#FFFFFF"
  surface: "#F7F7F6"
  surface-subtle: "#F2F2F0"
  surface-elevated: "#FCFCFC"
  ink: "#121212"
  body: "#525250"
  muted: "#737370"
  border: "rgba(23, 23, 21, 0.08)"
  accent-red: "#FF3B30"
  accent-green: "#16A34A"
  duck-yellow: "#FFCE00"
  duck-beak: "#FF6A00"
typography:
  sans: "Geist Variable, Geist, ui-sans-serif, system-ui, sans-serif"
  mono: "Geist Mono Variable, Geist Mono, ui-monospace, monospace"
rounded:
  inner: 12px
  card: 20px
  full: 9999px
---

# Design System: shamah.dev

## 1. Overview

**Creative Direction: Crisp Light Studio + Bento Index**

Inspired by the tactile clarity of `adiarya.com`, the site pairs a pure white studio canvas (`#FFFFFF`) with soft stone bento cards (`#F7F7F6`), hairline inset borders, Geist typography, and restrained micro-interactions — anchored by a live cursor-tracking duck mascot display picture.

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
