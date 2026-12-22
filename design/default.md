---
name: Sprout
colors:
  # Base Palette (neutral grey, no brand direction)
  surface: "#ffffff"
  surface-dim: "#f6f1e7"
  surface-bright: "#ffffff"
  surface-container-lowest: "#ffffff"
  surface-container-low: "#f3ede1"
  surface-container: "#ebe3d3"
  surface-container-high: "#d9cdb8"
  surface-container-highest: "#a3967f"
  on-surface: "#2a2622"
  on-surface-variant: "#5f574d"
  outline: "#a3967f"
  outline-variant: "#e6dccb"
  surface-tint: "#3d7a2e"

  # Semantic Tokens (graphite + light grey accent, replace per template)
  primary: "#3d7a2e"
  accent: "#bfddf0"
  on-primary: "#ffffff"
  primary-container: "#e4f0dc"
  on-primary-container: "#1f3d15"
  secondary: "#2a2622"
  on-secondary: "#ffffff"
  secondary-container: "#f3ede1"
  on-secondary-container: "#2a2622"
  tertiary: "#bfddf0"
  on-tertiary: "#1d3a4d"
  tertiary-container: "#e3f0f8"
  on-tertiary-container: "#1d3a4d"
  error: "#ef4444"
  on-error: "#ffffff"
  error-container: "#fee2e2"
  on-error-container: "#7f1d1d"
  success: "#15803d"
  on-success: "#ffffff"
  success-container: "#dcfce7"
  on-success-container: "#14532d"
  warning: "#b45309"
  on-warning: "#ffffff"
  warning-container: "#fef3c7"
  on-warning-container: "#78350f"
  info: "#2563eb"
  on-info: "#ffffff"
  info-container: "#dbeafe"
  on-info-container: "#1e3a8a"
  background: "#fbf8f2"
  on-background: "#2a2622"
  
  # Brand Compatibility Tokens (neutral placeholders, replace per template)
  brand-primary: "#3d7a2e"
  brand-accent: "#bfddf0"
  brand-dark: "#24331f"
  brand-light: "#fbf8f2"
  brand-cream: "#fbf8f2"

typography:
  display:
    fontFamily: 'Unbounded Variable, sans-serif'
    fontSize: 48px
    fontWeight: "400"
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline:
    fontFamily: 'Unbounded Variable, sans-serif'
    fontSize: 32px
    fontWeight: "400"
    lineHeight: 1.2
  title:
    fontFamily: 'Unbounded Variable, sans-serif'
    fontSize: 20px
    fontWeight: "600"
    lineHeight: 1.4
  body:
    fontFamily: 'Figtree Variable, sans-serif'
    fontSize: 16px
    fontWeight: "400"
    lineHeight: 1.5
  label:
    fontFamily: 'Figtree Variable, sans-serif'
    fontSize: 14px
    fontWeight: "600"
    lineHeight: 1

rounded:
  sm: 0.375rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1.25rem
  xl: 2rem
  full: 9999px

spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  container-px: "clamp(1.25rem, 0.5rem + 4.5vw, 6rem)"
  frame-px: "clamp(0.5rem, 0.25rem + 0.8vw, 1rem)"
  container-max: "110rem"
  frame-max: "90rem"
  section-py: "5rem"

elevation:
  soft: "0 1px 2px rgb(42 38 34 / 0.05), 0 8px 24px -14px rgb(42 38 34 / 0.22)"
  strong: "0 2px 4px rgb(42 38 34 / 0.06), 0 24px 48px -20px rgb(42 38 34 / 0.3)"

ui:
  text-on-light: "#2a2622"
  text-on-light-subtle: "rgba(42, 38, 34, 0.72)"
  type-lead-tracking: "normal"
  type-lead-leading: "1.6"
  type-body-leading: "1.6"
  type-heading-tracking: "-0.02em"
  button-radius: "9999px"
  button-hover-effect: "lift"
  bg-base: "var(--color-surface-container-low)"
  bg-page: "var(--color-brand-light)"
  bg-surface: "var(--color-surface)"
  bg-accent: "var(--color-brand-primary)"

fonts:
  sans: 'Figtree Variable, sans-serif'
  heading: 'Unbounded Variable, sans-serif'

animations:
  scroll: "scroll 30s linear infinite"
---

# Sprout Design System

Modern, clean, and professional design system.

## 🚫 Banned UI Patterns
- **Pulsing Accent Dots**: Never use `animate-pulse` on small decorative dots or notification markers. They are considered distracting and unprofessional ("nei nawidze czegos takiego").
