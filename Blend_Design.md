---
version: "beta"
name: "Unified Hybrid Design System"
description: "A blended design system combining warm premium tones with strong dark contrast for modern SaaS interfaces. Optimized for conversion, readability, and visual hierarchy."

colors:
  primary: "#E65C00"        # Orange (main brand / CTA)
  secondary: "#64748B"      # Calm blue (from second system tone)
  tertiary: "#F5A345"       # Warm highlight

  neutral: "#FFFFFF"
  background: "#FFFFFF"
  surface: "#FDFBF7"
  surface-dark: "#0F172A"

  text-primary: "#0F172A"
  text-secondary: "#64748B"
  text-inverse: "#FFFFFF"

  border: "#E2E8F0"
  border-soft: "#E7E5E4"

  accent: "#FD6703"
  accent-soft: "#FFB380"

typography:
  display-lg:
    fontFamily: "Gilroy"
    fontSize: "48px"
    fontWeight: 600
    lineHeight: "52px"
    letterSpacing: "-0.02em"

  display-md:
    fontFamily: "Gilroy"
    fontSize: "36px"
    fontWeight: 600
    lineHeight: "44px"
    letterSpacing: "-0.02em"

  heading-sm:
    fontFamily: "Gilroy"
    fontSize: "24px"
    fontWeight: 500
    lineHeight: "32px"

  body-md:
    fontFamily: "SF Pro Text"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "20px"

  body-sm:
    fontFamily: "SF Pro Text"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: "16px"

  label-md:
    fontFamily: "SF Pro Text"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: "16px"

rounded:
  full: "9999px"

spacing:
  base: "4px"
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "10px"

  gap: "4px"
  card-padding: "16px"
  section-padding: "24px"

components:

  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "#FFFFFF"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "6px"

  button-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text-inverse}"
    rounded: "{rounded.full}"
    padding: "6px"

  card:
    backgroundColor: "{colors.neutral}"
    rounded: "16px"
    padding: "24px"

---

## Overview

- Layout: Grid
- Content Width: Full Bleed
- Framing: Glass + Contrast Hybrid

## Color System

- Primary: #0F172A
- Secondary (CTA): #E65C00
- Accent: #FD6703
- Background: #FFFFFF
- Surface: #FDFBF7

## Usage Rules

- Use orange ONLY for actions and CTAs
- Use dark slate for structure and hierarchy
- Keep layouts clean and minimal
- Maintain 4px spacing rhythm

## Motion

- 150ms (micro interactions)
- 300ms (transitions)
- 500ms (layout shifts)

