---
name: VoltPrecision
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d1c5ac'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#9a9078'
  outline-variant: '#4e4633'
  surface-tint: '#f0c110'
  primary: '#ffe5a0'
  on-primary: '#3d2f00'
  primary-container: '#f5c518'
  on-primary-container: '#695200'
  inverse-primary: '#745b00'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#bdefff'
  on-tertiary: '#003641'
  tertiary-container: '#49dbff'
  on-tertiary-container: '#005e70'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe08b'
  primary-fixed-dim: '#f0c110'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#584400'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#b0ecff'
  tertiary-fixed-dim: '#42d7fb'
  on-tertiary-fixed: '#001f27'
  on-tertiary-fixed-variant: '#004e5e'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
  button-text:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.02em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The brand personality is rooted in technical authority, uncompromising safety, and rapid response. This design system adopts an **Industrial Modernism** style—a fusion of corporate reliability and high-performance engineering aesthetics.

The UI must evoke a sense of "24/7 Readiness." It achieves this through high-contrast interfaces, precision-aligned elements, and a utilitarian layout that prioritizes information density and clarity. The visual language draws inspiration from modern architectural blueprints and high-end industrial equipment interfaces: clean, structured, and intentional.

## Colors
This design system utilizes a high-contrast, dark-centric palette to emphasize the "Electric Yellow" action color.

- **Primary (Electric Yellow):** Reserved for critical actions, status indicators, and branding accents. It signifies energy and attention.
- **Neutral (Dark Black):** The foundation of the interface. Use pure #0D0D0D for main backgrounds to create a deep, "obsidian" canvas that allows yellow and white elements to pop.
- **Secondary (White/Silver):** Used for primary text and high-priority content blocks. On dark backgrounds, use pure white (#FFFFFF) for maximum legibility; for secondary information, use a 70% opacity white.
- **Functional Colors:** Red and Green are used sparingly for safety alerts and "System Active" statuses, always maintaining the high-saturation industrial feel.

## Typography
The typography is designed for technical precision. **Hanken Grotesk** provides a sharp, contemporary edge for headlines, suggesting modern engineering. **Inter** is used for body text and functional UI elements due to its exceptional legibility and neutral, systematic character.

**Key Rules:**
- **Headlines:** Always bold or extra-bold. Large headlines should use tighter letter spacing for a "massive" industrial feel.
- **Micro-copy:** Use `label-caps` for section headers and technical specs to mimic industrial labeling and nameplates.
- **Contrast:** Ensure a clear hierarchy between the "Electric Yellow" accents and the white primary text.

## Layout & Spacing
This design system employs a **Fixed Grid** model for desktop to maintain structural integrity, transitioning to a fluid layout for mobile devices.

- **The 8px Grid:** All components, padding, and margins must be increments of 8px. This ensures a mathematical "lock-up" that reflects technical precision.
- **Grid System:** A 12-column grid with 24px gutters. Content should generally span 4, 6, or 12 columns.
- **Negative Space:** Use generous vertical padding between sections (80px–120px) to allow the high-contrast elements to "breathe" and prevent visual fatigue in dark mode.
- **Alignment:** Strictly left-aligned text for all technical data and service descriptions to reinforce the professional, no-nonsense tone.

## Elevation & Depth
In this dark-mode-first system, depth is communicated through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surface Tiers:** Background is #0D0D0D. Cards and containers use a slightly lighter "Off-Black" (#1A1A1A) to sit above the base layer.
- **Outlines:** Use subtle 1px borders (#262626) to define element boundaries. This creates a "blueprint" feel.
- **Glow Effects:** Critical elements (like active status indicators or primary buttons) may use a very soft, low-opacity yellow outer glow (10-15% opacity) to simulate a powered-on electrical state.
- **Glassmorphism:** Navigation bars use a high-density backdrop blur (20px) with a semi-transparent black fill (80% opacity) to maintain legibility over scrolling content.

## Shapes
The shape language is "Soft-Industrial." While sharp corners communicate precision, a minimal 4px radius (`roundedness: 1`) is applied to buttons, input fields, and cards to prevent the UI from feeling dated or overly aggressive.

- **Buttons:** 4px radius. Large "Urgent" buttons may use a 2px radius for a sharper, more immediate look.
- **Cards:** 8px radius (`rounded-lg`) for secondary content modules.
- **Icons:** Use geometric, stroke-based icons with consistent 2px line weights. Avoid filled icons unless indicating an "Active" or "On" state.

## Components

### Buttons
- **Primary:** Electric Yellow background, Black text. High-contrast, no shadow, 4px radius.
- **Secondary:** Transparent background, 1px White border, White text.
- **Urgent (24/7):** Electric Yellow background with a subtle "Pulse" animation icon to indicate immediate availability.

### Cards
Cards are the primary container for service offerings. Use #1A1A1A background with a 1px #262626 border. On hover, the border color should transition to Electric Yellow to indicate interactivity.

### Sticky Header
A persistent top bar featuring a "24/7 Emergency" contact button in Electric Yellow. The main navigation uses a transparent background that blurs content as it scrolls beneath, maintaining a "technical overlay" aesthetic.

### Input Fields & Forms
Fields use a dark fill (#080808) with a 1px border. Focus state is indicated by an Electric Yellow border. Labels should be positioned above the field using the `label-caps` typography style.

### Progress Indicators / Technical Specs
Use thin horizontal bars or "LCD-style" segmented displays for any data visualization or technical ratings (e.g., "Safety Rating: 100%"). This reinforces the electrical/technical nature of the service.