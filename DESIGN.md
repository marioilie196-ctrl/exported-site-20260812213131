---
name: Cidalux S.L. Identity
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
  on-surface-variant: '#424752'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#727784'
  outline-variant: '#c2c6d4'
  surface-tint: '#115cb9'
  primary: '#003f87'
  on-primary: '#ffffff'
  primary-container: '#0056b3'
  on-primary-container: '#bbd0ff'
  inverse-primary: '#acc7ff'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e1'
  on-secondary-container: '#656464'
  tertiary: '#583d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#755300'
  on-tertiary-container: '#ffc75e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#004491'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#ffba20'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '800'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Inter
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
  label-caps:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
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
  section-gap-lg: 120px
  section-gap-md: 80px
---

## Brand & Style

The design system is engineered to project extreme reliability, technical precision, and modern professionalism for a premier electrical services firm. The aesthetic sits at the intersection of **Corporate Modern** and **Precision Engineering**, utilizing a high-performance visual language that reassures both commercial and residential clients. 

The personality is authoritative yet accessible, characterized by structured layouts, intentional whitespace, and a focus on clarity. This system avoids decorative flourishes in favor of functional elegance, ensuring that the user's primary emotional response is one of safety and competence.

## Colors

The palette is anchored by **Electric Blue**, a high-energy yet stable hue that signifies technical mastery. 

- **Primary (Electric Blue):** Used for primary actions, branding, and active states. It provides a sense of energy and established corporate identity.
- **Secondary (Dark Grey):** Utilized for deep contrast, headers, and professional grounding.
- **Tertiary (Amber Warning):** A high-visibility yellow/orange used sparingly for critical call-to-actions, highlight icons, or status indicators related to safety and alerts.
- **Surface & Backgrounds:** The system uses a clean white base with a very light neutral grey for section alternates to maintain a sense of surgical cleanliness.

## Typography

The typography system utilizes **Inter**, a typeface designed for maximum legibility and systematic precision. 

- **Hierarchy:** We use aggressive weight contrast (ExtraBold for displays vs. Regular for body) to guide the eye through technical information quickly.
- **Rhythm:** Generous line-heights are maintained to ensure readability for service descriptions and safety guidelines.
- **Utility:** Small-caps labels are used for category tags (e.g., "COMMERCIAL," "EMERGENCY") to provide a structured, organized feel.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to maintain a contained, professional appearance, transitioning to a fluid model for mobile devices.

- **Grid:** A 12-column grid with a 24px gutter provides the framework for all page layouts. 
- **Sectioning:** Vertical rhythm is defined by large gaps (80px–120px) between major service sections to prevent visual clutter and emphasize the "clean" nature of the service.
- **Component Alignment:** Components should follow an 8px base unit for internal padding and margins to ensure mathematical consistency throughout the UI.

## Elevation & Depth

To maintain a "trustworthy and corporate" feel, elevation is used sparingly. 

- **Tonal Layers:** Depth is primarily communicated through subtle background shifts (e.g., moving from a white section to a light grey `#F8F9FA` section).
- **Shadows:** Use only one level of elevation for interactive cards—a very soft, large-radius ambient shadow (0px 4px 20px rgba(0, 0, 0, 0.05)) that suggests the element is hovering slightly above the surface.
- **Borders:** Use 1px solid borders in a light neutral grey (`#E9ECEF`) for form fields and list items to emphasize structure without adding visual weight.

## Shapes

The shape language is **Soft (0.25rem)**. 

- **Corner Radius:** While sharp corners feel too industrial, high roundedness feels too playful. This system uses a 4px (Soft) radius to maintain a professional "edge" while appearing modern and refined.
- **Buttons:** Buttons should maintain this 4px radius; do not use pill-shaped buttons as they detract from the corporate authority of the brand.
- **Icons:** Use geometric, stroke-based icons with consistent 2px line weights to match the typographic precision.

## Components

### Buttons
- **Primary:** Solid Electric Blue background with White text. No gradients.
- **Secondary:** Solid Dark Grey or Transparent with a 2px Electric Blue border.
- **CTA:** Use the Tertiary Amber color for "Emergency Call" buttons to ensure immediate visibility.

### Cards
- Service cards should feature a 1px border and a subtle hover state that slightly deepens the ambient shadow. Use top-aligned icons in Electric Blue.

### Input Fields
- Structured with a 4px radius and a 1px light grey border. On focus, the border transitions to Electric Blue with a subtle 2px outer glow.

### Additional Elements
- **Service Tags:** Small, low-contrast grey backgrounds with dark text to categorize types of work (e.g., "Industrial," "Certification").
- **Trust Bar:** A dedicated component for certification logos (ISO, local Madrid safety boards) presented in grayscale to maintain visual harmony.