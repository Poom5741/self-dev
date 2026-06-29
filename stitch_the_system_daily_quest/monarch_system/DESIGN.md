---
name: Monarch System
colors:
  surface: '#121222'
  surface-dim: '#121222'
  surface-bright: '#38374a'
  surface-container-lowest: '#0c0c1d'
  surface-container-low: '#1a1a2b'
  surface-container: '#1e1e2f'
  surface-container-high: '#29283a'
  surface-container-highest: '#333345'
  on-surface: '#e3e0f8'
  on-surface-variant: '#bdc8d0'
  inverse-surface: '#e3e0f8'
  inverse-on-surface: '#2f2f40'
  outline: '#889299'
  outline-variant: '#3e484f'
  surface-tint: '#75d1ff'
  primary: '#9adbff'
  on-primary: '#003548'
  primary-container: '#4fc3f7'
  on-primary-container: '#004e69'
  inverse-primary: '#006688'
  secondary: '#ffb3b0'
  on-secondary: '#68000f'
  secondary-container: '#901822'
  on-secondary-container: '#ff9e9b'
  tertiary: '#00eec3'
  on-tertiary: '#00382c'
  tertiary-container: '#00cfa9'
  on-tertiary-container: '#005242'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c2e8ff'
  primary-fixed-dim: '#75d1ff'
  on-primary-fixed: '#001e2b'
  on-primary-fixed-variant: '#004d67'
  secondary-fixed: '#ffdad8'
  secondary-fixed-dim: '#ffb3b0'
  on-secondary-fixed: '#410006'
  on-secondary-fixed-variant: '#8c1520'
  tertiary-fixed: '#15ffd1'
  tertiary-fixed-dim: '#00e0b7'
  on-tertiary-fixed: '#002019'
  on-tertiary-fixed-variant: '#005141'
  background: '#121222'
  on-background: '#e3e0f8'
  surface-variant: '#333345'
typography:
  system-header-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  system-header-sm:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: 0.05em
  stat-value:
    fontFamily: JetBrains Mono
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
  system-header-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-margin: 20px
  stack-gap: 16px
  inner-padding: 12px
  gutter: 12px
---

## Brand & Style

The design system is an immersive, high-stakes interface modeled after "The System" from dark fantasy RPG narratives. It positions the user as the protagonist of an unfolding quest, utilizing an authoritative and cold tone that commands attention. 

The visual style is a fusion of **Glassmorphism** and **Corporate/Modern** precision, filtered through a dark sci-fi lens. It utilizes deep-space backgrounds, semi-transparent overlays, and high-frequency neon accents to simulate a floating HUD (Heads-Up Display). Every interaction should feel like a "System Message" appearing in the user's field of vision—sleek, calculated, and serious. There is no room for soft or playful elements; the aesthetic remains sharp, technical, and urgent.

## Colors

The palette is anchored in a state of permanent "Dark Mode" to maintain the RPG dungeon aesthetic.

- **Deep Space (Background):** A rich #0a0a1a that transitions into a subtle #0d1117 gradient. This provides the canvas for floating elements.
- **Mana Blue (Primary):** #4fc3f7 serves as the primary "System" color. It is used for active states, successful prompts, and critical data points. It should always be accompanied by a 5-10px outer glow (bloom).
- **Penalty Red (Secondary):** #ff6b6b is reserved for failures, missed quests, and low-health warnings. It represents the "Penalty Zone."
- **Level-Up Cyan (Tertiary):** #00ffd1 is used sparingly for progression and milestone achievements to create visual hierarchy within blue-dominant screens.
- **Surface:** Panels utilize a 60-80% opaque dark fill to allow background gradients to bleed through, creating a sense of depth and layering.

## Typography

This design system uses a tripartite typographic strategy to balance narrative flair with technical readability.

- **Headlines:** Space Grotesk provides a geometric, futuristic feel for major system announcements and section headers. Use uppercase for a more commanding presence.
- **Stats & Data:** JetBrains Mono is used for all numerical values, stats, and metadata. Its monospaced nature reinforces the feeling of a computed, logical interface.
- **Body & Information:** Geist provides a neutral, high-legibility sans-serif for long-form quest descriptions and dialogue, ensuring the user can digest information quickly without fatigue.

All typography should be rendered in high-contrast white (#ffffff) or Mana Blue (#4fc3f7) to ensure readability against the dark surfaces.

## Layout & Spacing

The layout follows a **Fluid Grid** model optimized for mobile-first engagement (375px). 

Elements are organized in a vertical stack with a primary rhythm of 16px. This "breathable" gap prevents the dark interface from feeling claustrophobic. 
- **The HUD Margin:** A consistent 20px margin on the left and right sides of the viewport creates a "screen-within-a-screen" effect.
- **Information Density:** Use tight 4-8px spacing for related data points (e.g., a stat label and its value) and 16px gaps between distinct cards or quest modules.
- **Floating HUD:** Elements should never feel "anchored" to the bottom of the screen; they should appear to float with consistent padding from the device edges.

## Elevation & Depth

Depth in this design system is achieved through **Glassmorphism** and **Tonal Layering** rather than traditional drop shadows.

1.  **Backdrop Blur:** All interactive panels and stat windows must use a `backdrop-filter: blur(12px)`.
2.  **Luminous Outlines:** Instead of shadows, elevation is indicated by a 1px solid border. The higher the "z-index" or importance, the brighter the border. 
    *   *Base Surface:* 1px border at 10% white opacity.
    *   *Active/System Message:* 1px border in Mana Blue (#4fc3f7) with a subtle outer glow.
3.  **Vignetting:** Use a radial gradient overlay on the main background to darken the corners, drawing the user's eye to the central "System" content.

## Shapes

The shape language is "Soft-Tech." While the brand is serious, ultra-sharp corners feel dated. 

- **Primary Containers:** Use 8px to 12px corner radii. This provides a modern, sleek appearance that feels premium rather than aggressive.
- **Interactive Elements:** Buttons and input fields should follow the same 8px radius to maintain consistency.
- **Progress Bars:** Use fully rounded (pill-shaped) end caps for the container, but the progress fill itself should have a sharp vertical leading edge to imply precision.

## Components

### Buttons
Buttons are high-frequency triggers. The primary button is a solid Mana Blue fill with black text, featuring a light outer glow. Secondary buttons use a "Ghost" style: a 1px blue border with semi-transparent blue tint on hover.

### Quest Cards
Cards are the primary vessel for content. They feature a semi-transparent dark background, a 1px Mana Blue top border, and 12px rounded corners. Successive cards in a list should have a 16px vertical gap.

### Progress Bars (Mana/XP)
Thin (4px to 6px height) bars. The background is a 20% opacity white. The fill is a linear gradient from #4fc3f7 to #00ffd1. Upon reaching 100%, the bar should trigger a "bloom" effect (increased glow).

### Stat Windows
Small, modular tiles displaying specific data (e.g., "STR: 12"). These use a JetBrains Mono font and a subtle 1px border. They should be arranged in a 2-column grid within larger containers.

### System Modals
When "The System" speaks, the modal should take over the screen with a heavy backdrop blur. The header should always be in "system-header-lg" typography, centered, with a 2px Mana Blue divider beneath it.

### Icons
Use thin line-art icons with a consistent 1.5px stroke. Icons are always monochrome Mana Blue or Penalty Red, never multi-colored.