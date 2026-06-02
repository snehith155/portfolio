---
name: Lumina Developer System
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#ffafd3'
  on-tertiary: '#620040'
  tertiary-container: '#e364a7'
  on-tertiary-container: '#560038'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#ffd8e7'
  tertiary-fixed-dim: '#ffafd3'
  on-tertiary-fixed: '#3d0026'
  on-tertiary-fixed-variant: '#85145a'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-xl-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base-unit: 8px
  container-max: 1200px
  gutter: 24px
  section-gap: 120px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system is engineered for a high-end, developer-centric portfolio that balances technical precision with high-production aesthetic value. The target audience includes technical recruiters, engineering managers, and potential collaborators who value clean code and sophisticated problem-solving.

The style is **Cyber-Minimalism with Glassmorphism**. It utilizes a deep, multi-layered dark mode to create a sense of infinite depth, punctuated by vibrant, "glowing" interactive elements. The emotional response should be one of professional trust, cutting-edge expertise, and meticulous attention to detail. Key visual drivers include:
- **Depth through Transparency:** Using frosted glass effects to layer information without losing the sense of space.
- **Luminous Accents:** Utilizing electric indigo and cyan as "light sources" within the UI to guide the eye toward calls to action.
- **Structural Rigor:** High-contrast typography and a strict grid system to reflect the organized nature of Python development.

## Colors

The palette is rooted in a "Void" aesthetic, where the background isn't just black, but a deeply desaturated navy to allow for rich shadow work and blue-toned transparency.

- **Primary (Electric Indigo):** Used for primary actions, active states, and brand-defining accents. It represents the "logic" and "core" of the development work.
- **Secondary (Cyan):** Used for technical highlights, AI-related tags, and status indicators.
- **Neutral Hierarchy:** 
    - **Base:** Deep charcoal/navy for the primary canvas.
    - **Surface:** Semi-transparent layers for cards and containers to create the glass effect.
    - **Text:** High-contrast Zinc-100 for readability, Zinc-400 for secondary metadata.

## Typography

The typography system relies on **Inter** for its modern, neutral, and highly legible characteristics across all UI elements. To emphasize the developer nature of the portfolio, **JetBrains Mono** is introduced for technical labels, code snippets, and metadata.

Headlines should utilize "tight" letter spacing and heavy weights to create a commanding presence. Body text maintains generous line-height to ensure the portfolio remains "recruiter-friendly" and easy to scan. Use `display-xl` exclusively for hero sections and impact statements.

## Layout & Spacing

The layout follows a **Fixed Grid** approach for desktop to maintain a premium, editorial feel, while transitioning to a fluid layout for mobile.

- **Desktop:** 12-column grid with a 1200px max-width. Use large vertical section gaps (120px+) to allow the glassmorphic elements "room to breathe."
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 16px margins. 

Spacing follows a strict 8px linear scale. Alignment should be primarily left-heavy to reflect a structured, logical hierarchy. Use "Stack" units for vertical rhythm between components.

## Elevation & Depth

Depth is not achieved through traditional black shadows, but through **Tonal Layering** and **Luminous Blurs**.

- **Level 1 (Base):** The main background (`#020617`).
- **Level 2 (Glass Layer):** `rgba(30, 41, 59, 0.5)` with a `backdrop-filter: blur(12px)`. This is used for cards and navigation bars.
- **Level 3 (Interactive):** When hovered, glass cards should gain a subtle "inner glow" using a 1px border with 20% opacity of the primary color.
- **Glow Effects:** Use absolute-positioned, high-blur (100px-200px) circles of Electric Indigo and Cyan in the background to create a "nebula" effect that sits behind the glass layers.

## Shapes

The design system uses a **Rounded (0.5rem)** base for a modern, friendly but professional feel. 

- **Cards:** Use `rounded-lg` (1rem) to soften the large glass containers.
- **Buttons & Inputs:** Use the base `rounded` (0.5rem) to maintain a crisp, functional look.
- **Status Pills:** Use `rounded-full` (pill-shaped) for technical tags and skill categories to differentiate them from functional UI buttons.

## Components

### Buttons
- **Primary:** Solid Electric Indigo background with white text. High-contrast, no shadow.
- **Ghost:** 1px border of `rgba(255, 255, 255, 0.1)` with a hover state that fills with the glass surface color.

### Glass Cards
- Used for project showcases and experience blocks.
- **Style:** 1px border of `rgba(255, 255, 255, 0.05)`, backdrop blur of 12px, and a subtle gradient fill from top-left to bottom-right.

### Experience Timeline
- A vertical 2px dashed line in Cyan.
- Milestone nodes are 12px circles with a "pulse" glow effect (secondary color at 30% opacity).

### Skill Progress Indicators
- Linear bars using a Cyan-to-Indigo gradient.
- Background of the bar should be a very dark, desaturated version of the primary color to maintain the dark theme.

### Code Snippet Block
- Use a deeper black background (`#000000`) to contrast against the glass cards.
- Syntax highlighting should follow a "Night Owl" or "One Dark" inspired palette to match the system's indigo/cyan theme.

### Inputs
- Background: `rgba(0, 0, 0, 0.2)`.
- Border: 1px Zinc-800.
- Focus: Border shifts to Primary Indigo with a 4px soft outer glow.