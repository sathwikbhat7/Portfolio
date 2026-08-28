---
name: Obsidian Data Labs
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
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8c909f'
  outline-variant: '#424754'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e6a'
  primary-container: '#4d8eff'
  on-primary-container: '#00285d'
  inverse-primary: '#005ac2'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#bec6e0'
  on-tertiary: '#283044'
  tertiary-container: '#8990a8'
  on-tertiary-container: '#22293d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-base:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  code-snippet:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
    letterSpacing: 0em
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is engineered for the elite Data Scientist and Software Engineer, blending the precision of technical architecture with a premium, high-end editorial aesthetic. The brand personality is **Authoritative, Analytical, and Sophisticated**. It avoids the clutter of traditional dashboards, opting instead for a "Low-Light / High-Performance" ethos that mirrors the environment of a modern developer or quantitative researcher.

The visual style is a fusion of **Corporate Modern** and **Glassmorphism**. It utilizes obsidian-toned surfaces to minimize eye strain while highlighting technical expertise through "data-glow" accents. The emotional response should be one of quiet confidence—the feeling of interacting with a high-bandwidth, stable, and meticulously organized intelligence.

## Colors

The color palette is rooted in a "Deep Space" hierarchy to ensure maximum contrast for data visualization and code syntax highlighting. 

- **Primary (#3b82f6):** An Electric Blue used for primary actions, active states, and critical data points.
- **Secondary (#06b6d4):** A Cyan accent used for secondary metrics, hover transitions, and subtle gradients.
- **Backgrounds:** The foundation is `#0a0a0a` (Obsidian) for the base layer and `#121212` (Charcoal) for elevated surfaces and containers.
- **Accents:** Use low-opacity glow effects (15% opacity) of the primary blue to create "aura" backgrounds behind key components, simulating a backlight effect.

## Typography

This design system utilizes **Inter** exclusively to lean into its utilitarian, systematic versatility. The distinction between roles is achieved through aggressive weight variance and tight letter-spacing for headlines.

- **Headlines:** Set in Bold or Extra Bold with negative letter-spacing to create a "locked-in" professional look.
- **Body:** Standardized at 16px for readability, using a generous line height (1.6) to provide breathing room against the dark background.
- **Labels:** Small, uppercase, and tracked out (0.1em) to serve as metadata markers or category tags, mimicking technical documentation styles.

## Layout & Spacing

The layout is governed by a **12-column fixed grid** on desktop, centered within the viewport. The rhythm is strictly based on an 8px square grid, ensuring mathematical alignment across all components.

- **Desktop:** 12 columns with 24px gutters. Content is restricted to a 1200px container to prevent line-length issues on ultra-wide monitors.
- **Mobile:** Single column with 16px side margins.
- **Patterning:** Subtle 32px grid-dot patterns should be used in the background of hero sections and large containers to evoke a "canvas" or "workbench" feel.

## Elevation & Depth

Hierarchy is established through **Glassmorphism** and **Tonal Layering** rather than traditional drop shadows.

- **Level 0 (Base):** `#0a0a0a` - The background canvas.
- **Level 1 (Surfaces):** `#121212` with a 1px border of `rgba(255, 255, 255, 0.05)`.
- **Level 2 (Interactive/Overlays):** Semi-transparent surfaces using `backdrop-filter: blur(12px)` and a slightly brighter border (`rgba(255, 255, 255, 0.1)`).
- **Glows:** Use `box-shadow: 0 0 20px rgba(59, 130, 246, 0.1)` for active states or highlighted project cards to simulate an emissive screen light.

## Shapes

The design system uses **Soft (Level 1)** roundedness. This provides a subtle nod to modern hardware (like high-end laptops or mobile devices) while maintaining the structural rigidity of a professional engineering tool.

- **Standard Elements:** 0.25rem (4px) radius (Buttons, Input fields).
- **Large Containers:** 0.75rem (12px) radius (Project cards, Modal windows).
- **Data Points:** Strictly square or circular depending on the chart type.

## Components

### Interactive Project Cards
Cards should feature a dark charcoal background (`#121212`) with a subtle 1px border. On hover, the border transitions to the primary Blue (`#3b82f6`) and a soft cyan glow radiates from behind the card.

### Buttons
- **Primary:** Solid Blue (`#3b82f6`) with white text. No gradient. High-contrast.
- **Ghost:** Transparent background with a 1px white border at 10% opacity. On hover, the background becomes `rgba(255, 255, 255, 0.05)`.

### Inputs & Fields
Inputs are obsidian-dark with a bottom-only border or a very subtle all-around border. The cursor and focus state must use the Cyan (`#06b6d4`) accent for a "terminal-active" feel.

### Navigation
The navigation bar should be a "Floating Glass" element at the top of the screen. Use a heavy backdrop blur (20px) and a semi-transparent background to allow content to scroll underneath while maintaining legibility.

### Data-Viz Icons
Use thin-stroke (1.5px) icons. Incorporate "data-points" (small 2px circles) at the ends of icon lines or intersections to reinforce the analytical theme.