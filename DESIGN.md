---
name: Cinematic Arena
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
  on-surface-variant: '#b9cbbc'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#849587'
  outline-variant: '#3b4b3f'
  surface-tint: '#00e38a'
  primary: '#f3fff3'
  on-primary: '#00391f'
  primary-container: '#00ff9c'
  on-primary-container: '#007142'
  inverse-primary: '#006d40'
  secondary: '#8fd8ff'
  on-secondary: '#003548'
  secondary-container: '#00c1fd'
  on-secondary-container: '#004b65'
  tertiary: '#fffaff'
  on-tertiary: '#3c0090'
  tertiary-container: '#e7d9ff'
  on-tertiary-container: '#7623ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#56ffa7'
  primary-fixed-dim: '#00e38a'
  on-primary-fixed: '#002110'
  on-primary-fixed-variant: '#00522f'
  secondary-fixed: '#c2e8ff'
  secondary-fixed-dim: '#75d1ff'
  on-secondary-fixed: '#001e2b'
  on-secondary-fixed-variant: '#004d67'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d1bcff'
  on-tertiary-fixed: '#23005b'
  on-tertiary-fixed-variant: '#5700c9'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-hero:
    fontFamily: Space Grotesk
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  h1:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  button:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2.5rem
  xl: 4rem
  gutter: 24px
  margin: auto
  max_width: 1280px
---

## Brand & Style

This design system is built to evoke the high-octane atmosphere of a stadium under floodlights. The brand personality is aggressive yet premium, targeting athletes and enthusiasts who view sport as a peak performance activity. 

The aesthetic is rooted in **Glassmorphism** and **High-Contrast Boldness**. It utilizes deep obsidian surfaces layered with frosted translucency to create a sense of infinite depth. High-end startup influences are visible through precision linework and subtle glow effects that simulate neon stadium lighting. The emotional response should be one of anticipation—the "calm before the whistle"—combining the grit of the turf with the sophistication of a luxury booking platform.

## Colors

The palette is anchored by a true black (#0A0A0A) to maximize the contrast of the accent colors. 

- **Neon Green (#00FF9C):** Used for primary actions, success states, and "Active" booking indicators. It represents the vibrant turf.
- **Electric Blue (#00C2FF):** Used for secondary information, interactive highlights, and navigation elements. It represents the stadium floodlights.
- **Gradients:** Use linear gradients (45 degrees) blending Electric Blue into Neon Green for high-priority calls to action.
- **Glass Surfaces:** Containers use a low-opacity white fill with a high background blur (20px+) to maintain legibility against complex backgrounds or imagery.

## Typography

This design system employs a dual-font strategy to balance athletic aggression with readability.

- **Space Grotesk** is used for all headings and labels. Its geometric, slightly technical character feels futuristic and high-performance. Headings should utilize tight letter-spacing to feel impactful.
- **Lexend** is used for all body copy and descriptions. Its design was specifically engineered for readability and has an inherent "athletic" feel that complements the sports context.
- **Stylistic Note:** Headlines should occasionally use a "stroke-only" variant (transparent fill, 1px border) to create visual rhythm in editorial sections.

## Layout & Spacing

The layout follows a **Fixed 12-column Grid** for desktop and a **Fluid 4-column Grid** for mobile. 

- **Generous White Space:** To convey a "Premium" feel, the design system mandates significant vertical padding between sections (xl/4rem). Elements should not feel crowded; the "breathability" of the layout is what creates the high-end aesthetic.
- **Rhythm:** Use a 4px baseline grid to ensure all components and text blocks align.
- **Alignment:** Content is centered in a max-width container of 1280px, with edge-to-edge gradients or image backgrounds to maintain the cinematic feel.

## Elevation & Depth

Hierarchy is established through **Backdrop Blurs** and **Glows** rather than traditional shadows.

1.  **Level 0 (Base):** Solid #0A0A0A background.
2.  **Level 1 (Cards):** 3% white fill, 20px Backdrop Blur, 1px semi-transparent border (white at 10% opacity).
3.  **Level 2 (Modals/Popovers):** 6% white fill, 40px Backdrop Blur, 1px border at 20% opacity.
4.  **Interactive Glows:** Active elements (like the selected date in a calendar) should project a soft, diffused glow of their accent color (Neon Green or Electric Blue) onto the surface behind them. This mimics light reflecting off a dark stadium floor.

## Shapes

The design system uses a **Rounded (Level 2)** shape language. This provides a modern, friendly touch that balances the aggressive typography and dark theme.

- **Standard Radius:** 0.5rem (8px) for small buttons and inputs.
- **Large Radius:** 1rem (16px) for cards and container sections.
- **Extra Large Radius:** 1.5rem (24px) for hero elements and feature blocks.
- **Borders:** All glass containers must have a subtle 1px border. Use a "top-down" gradient on the border (top-left being brighter than bottom-right) to simulate a light source from the stadium "roof."

## Components

- **Buttons:** Primary buttons use a solid Neon Green fill with black text. Secondary buttons use a transparent background with an Electric Blue border and text. All buttons have a high-hover state where the accent glow intensifies.
- **Input Fields:** Dark, 5% white fills with a 1px border. On focus, the border transitions to Electric Blue with a subtle outer glow.
- **Turf Cards:** Feature a high-quality stadium image with a glassmorphic overlay at the bottom containing the turf name and price. 
- **Booking Chips:** Pill-shaped elements used for time slots. Available slots have a thin Electric Blue border; selected slots have a solid Neon Green fill.
- **Glow Divider:** Use a horizontal line with a radial gradient that fades to transparent on the edges, with a 2px Neon Green "hotspot" in the center to divide major sections.
- **Live Status Indicator:** A small, pulsing Neon Green dot to show real-time turf availability.