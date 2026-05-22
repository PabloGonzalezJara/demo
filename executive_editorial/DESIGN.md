---
name: Executive Editorial
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#414750'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#717782'
  outline-variant: '#c1c7d2'
  surface-tint: '#0261a4'
  primary: '#005490'
  on-primary: '#ffffff'
  primary-container: '#1f6db1'
  on-primary-container: '#e1ecff'
  inverse-primary: '#9fcaff'
  secondary: '#506074'
  on-secondary: '#ffffff'
  secondary-container: '#d3e4fd'
  on-secondary-container: '#56667b'
  tertiary: '#704b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#8f6100'
  on-tertiary-container: '#ffe8cb'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#9fcaff'
  on-primary-fixed: '#001d36'
  on-primary-fixed-variant: '#00497e'
  secondary-fixed: '#d3e4fd'
  secondary-fixed-dim: '#b7c8e0'
  on-secondary-fixed: '#0b1c2e'
  on-secondary-fixed-variant: '#38485c'
  tertiary-fixed: '#ffddaf'
  tertiary-fixed-dim: '#ffba44'
  on-tertiary-fixed: '#281800'
  on-tertiary-fixed-variant: '#614000'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  editorial-ink: '#0D1E30'
  executive-blue: '#1F6DB1'
  accent-amber: '#F0A500'
  surface-border: '#E2E8F0'
  surface-bg-dark: '#0D1E30'
  surface-card-dark: '#162B40'
typography:
  display-lg:
    fontFamily: Source Serif 4
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Source Serif 4
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Source Serif 4
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Source Serif 4
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  nav-link:
    fontFamily: Hanken Grotesk
    fontSize: 15px
    fontWeight: '500'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 80px
  component-gap: 16px
---

## Brand & Style

The design system is engineered for "la Organización," a high-level community of Latin American executives. The visual direction balances the **editorial authority** of legacy financial institutions with the **functional precision** of modern community platforms.

The aesthetic follows a **Corporate / Modern** style with **Minimalist** sensibilities. It prioritizes clarity, austerity, and intellectual rigor. The interface acts as a "VIP Lounge"—subdued, premium, and focused on high-value content. Visual noise is eliminated to ensure that decision-makers can consume information with maximum efficiency and minimum distraction. 

Key principles:
- **Sobriety:** No unnecessary decorations or trendy gradients.
- **Authority:** High-contrast typography and a rigid grid structure.
- **Intelligence:** A layout that respects white space as a tool for focus.

## Colors

The palette is restricted to a "Strict Corporate" set. 

- **Primary (Executive Blue):** Used for primary actions, active navigation states, and brand-related UI accents.
- **Secondary (Editorial Ink):** The anchor of the system. In light mode, it serves as the primary text color and dark background element. In dark mode, it becomes the primary surface color.
- **Tertiary (Accent Amber):** Reserved exclusively for high-priority Call-to-Actions (CTAs), membership status indicators, and "limited capacity" badges for events.
- **Neutrals:** A range of cool grays used for borders and secondary surfaces to maintain a clean, high-contrast environment.

**Color Mode Implementation:**
- **Light Mode:** White background (`#FFFFFF`), Ink text, Blue accents.
- **Dark Mode:** Editorial Ink background (`#0D1E30`), White text, Blue accents, and Amber highlights. Surfaces use a slightly lighter tint (`#162B40`) to create depth.

## Typography

This design system uses a dual-font strategy to distinguish between **Reading Mode** and **Utility Mode**.

- **Source Serif 4:** Used for headlines and long-form article content. It evokes the prestige of a traditional financial newspaper (Financial Times/Forbes).
- **Inter:** The workhorse for the functional interface. It provides maximum legibility for dashboard data, directory listings, and input fields.
- **Hanken Grotesk:** Used for labels, badges, and navigation items. Its sharp, contemporary geometry adds a "modern tech" touch to the administrative parts of the platform.

**Hierarchy Rules:**
- Titles must never exceed two lines in article previews.
- Editorial content uses `body-lg` to ensure comfortable reading on all devices.
- Labels use uppercase with slight tracking (letter-spacing) to signify non-prose elements.

## Layout & Spacing

The layout uses a **Fixed Grid** approach for desktop to preserve editorial integrity and a **Fluid Grid** for mobile.

- **Desktop (1440px+):** 12-column grid, 1280px max-width container, centered. Large margins (64px) to create breathing room.
- **Tablet (768px - 1024px):** 8-column grid with 32px margins.
- **Mobile (<767px):** 4-column grid with 20px margins. 

**Sidebar Navigation:**
A fixed 280px sidebar on the left handles navigation. On mobile, this collapses into a bottom navigation bar or a clean full-screen overlay to maximize content area.

**Rhythm:**
Vertical rhythm is strictly 8px-based. Article content uses wider "section-gaps" (80px) to signify thematic shifts, while UI components use tighter "component-gaps" (16px) for functional grouping.

## Elevation & Depth

To maintain a sense of "Austerity," depth is communicated through **Tonal Layers** rather than heavy shadows.

- **Level 0 (Background):** Primary surface color (`#FFFFFF` in light, `#0D1E30` in dark).
- **Level 1 (Cards/Containers):** Subtle low-contrast outlines (`1px solid #E2E8F0`). No shadow is used for static elements.
- **Level 2 (Hover/Active States):** An ambient, extra-diffused shadow (0px 4px 20px rgba(0,0,0,0.05)) is applied only when an element is interactive or hovered.
- **Overlays:** Used for "Soft Paywalls" and Modals. These utilize a backdrop blur (10px) with a 60% opacity tint of the secondary color (`#0D1E30`) to maintain focus on the modal content.

This "Flat-Plus" approach ensures the UI feels like high-quality stationery: physical and premium, but never "gamified."

## Shapes

The shape language is **Soft but Structured**. 

- **Standard Elements:** Buttons, input fields, and small cards use a `0.25rem` (4px) radius. This provides a professional "rounded-square" look that is softer than a sharp edge but more serious than a pill shape.
- **Executive Profile Images:** Use a circle (pill-shaped) to distinguish human elements from content elements.
- **Badges/Status Tags:** Fully rounded (pill) to stand out as distinct UI markers.
- **Article Thumbnails:** Maintain a sharp 4px radius to align with the grid's architectural feel.

## Components

### Buttons & CTAs
- **Primary:** Solid `executive-blue` with white text. 4px radius. No gradients.
- **Secondary:** Outline `executive-blue` with `0.25rem` radius.
- **CTA (Accent):** Solid `accent-amber` with `editorial-ink` text. Reserved for "Join Now" or "Book Event."

### Cards
- **Article Cards:** High-quality imagery with a 16:9 aspect ratio. Headlines in `headline-md` (Serif). Metadata (date/read time) in `label-md`.
- **Executive Profile Cards:** Minimalist. Circular headshot on the left, name in `body-md` (bold), and company/role in `label-md` (muted).

### Lists & Tables
- **Event Lists:** Clean horizontal rows separated by 1px dividers. Badges for "Confirmed," "Waitlist," or "Limited Spots" (using the Amber accent).
- **Executive Directory:** A dense grid of 12-16 profiles per screen, emphasizing efficiency over decoration.

### Inputs & Fields
- Focused on accessibility. 1px borders in `surface-border`. On focus, the border shifts to `executive-blue` with a subtle 2px outer glow of the same color.

### Sidebar
- Fixed on the left. Icons are 20px Lucide-style (thin stroke). Active states use a subtle left-aligned vertical bar in `executive-blue` and a background tint.