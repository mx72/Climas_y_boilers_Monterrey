---
name: Regio-Reliability System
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
  secondary: '#a93800'
  on-secondary: '#ffffff'
  secondary-container: '#ff5e13'
  on-secondary-container: '#541800'
  tertiary: '#004c1f'
  on-tertiary: '#ffffff'
  tertiary-container: '#00672c'
  on-tertiary-container: '#49ec7b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#004491'
  secondary-fixed: '#ffdbcf'
  secondary-fixed-dim: '#ffb59b'
  on-secondary-fixed: '#380d00'
  on-secondary-fixed-variant: '#812900'
  tertiary-fixed: '#66ff8e'
  tertiary-fixed-dim: '#3de273'
  on-tertiary-fixed: '#002109'
  on-tertiary-fixed-variant: '#005322'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Montserrat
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
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-gap-desktop: 80px
  section-gap-mobile: 48px
  container-max-width: 1200px
  gutter: 24px
  margin-mobile: 16px
---

## Brand & Style

The brand personality is rooted in local reliability, technical expertise, and immediate response. Designed for the specific climate demands of Monterrey—transitioning from extreme summer heat to sudden winter fronts—the UI must communicate both "Cooling Relief" and "Heating Comfort" with equal authority. 

The design style follows a **Corporate / Modern** aesthetic with a focus on conversion. It utilizes clean lines, generous white space, and high-contrast call-to-action (CTA) elements to guide users quickly toward booking a service or initiating a WhatsApp consultation. The emotional response should be one of "Expertise and Urgency," ensuring the user feels their home comfort is in professional hands.

## Colors

The palette is strategically split between functional and emotional signals:
- **Primary Blue (#0056B3):** Represents the HVAC/Cooling side of the business. It is used for primary navigation, headers, and professional verification markers to instill trust.
- **Secondary Orange (#FF5E13):** Represents Boilers/Heating. It is used for "Emergency Service" highlights and secondary CTAs to create energy and warmth.
- **WhatsApp Green (#25D366):** Reserved exclusively for the primary conversion channel—direct messaging.
- **Neutrals:** The background uses White (#FFFFFF) for primary surfaces and Light Gray (#F8F9FA) to define sections and card groupings.
- **Rating Gold (#FFC107):** Used strictly for review stars and customer testimonials to validate quality.

## Typography

This design system uses a dual-font strategy:
- **Montserrat** for headlines: Its geometric strength provides the "authority" required for a service brand. Heavy weights (600-700) are used for value propositions.
- **Inter** for body and labels: Its high legibility at small sizes is critical for service descriptions, pricing tables, and form labels.

All headlines should use tight letter-spacing to appear more impactful and professional. Body text should maintain generous line heights to ensure readability for users who may be in a stressful "emergency repair" situation.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a 12-column structure for desktop and a 4-column structure for mobile. 

- **Desktop:** 1200px max-width container to prevent line-lengths from becoming unreadable on ultra-wide monitors.
- **Mobile:** Elements are primarily stacked. Cards and service items should use full-bleed or 16px margins to maximize touch targets.
- **Rhythm:** An 8px linear scale is used for all internal padding and margins (8, 16, 24, 32, 48, 64). Large gaps between sections (80px) are utilized to distinguish between different service types (HVAC vs. Boilers).

## Elevation & Depth

To maintain a "modern professional" feel, the system uses **Ambient Shadows** rather than flat borders. 

- **Surface 0 (Background):** White or Light Gray.
- **Surface 1 (Cards/Modals):** Pure White with a subtle, diffused shadow (0px 4px 20px rgba(0, 0, 0, 0.05)). This creates a "lifted" effect that makes service options feel interactive.
- **Interactive States:** On hover, cards should increase their elevation (0px 8px 30px rgba(0, 0, 0, 0.08)) to provide visual feedback.
- **Overlay/Emergency:** Sticky headers or urgent "Call Now" banners use a higher elevation to stay atop the content flow during scrolling.

## Shapes

The design system utilizes **Soft** roundedness (4px - 8px). This strikes a balance between the precision of engineering (sharp corners) and the friendliness of a residential service provider (rounded corners).

- **Buttons:** 4px radius for a firm, professional appearance.
- **Service Cards:** 8px radius for a modern, approachable container style.
- **Inputs:** 4px radius to match buttons, creating a cohesive form-filling experience.

## Components

### Buttons
- **Primary CTA:** Montserrat Bold, Primary Blue background, White text. High contrast for "Schedule Appointment."
- **Secondary CTA:** Montserrat Bold, White background, Primary Blue border. Used for "View Gallery."
- **WhatsApp Button:** Green background, White text, includes the WhatsApp icon. Often floating on mobile.
- **Urgent CTA:** Secondary Orange background, White text. Used for "Emergency Repair 24/7."

### Cards
- **Service Cards:** White background, subtle shadow, 8px roundedness. Features a prominent icon (Blue for AC, Orange for Boilers) and a "Starting at $X" price label.
- **Review Cards:** Small profile photo, 5 Gold Stars, and italicized body text for the testimonial.

### Input Fields
- Understated light gray borders that turn Primary Blue on focus. Labels are in Inter 14px Bold for clarity.

### Chips/Badges
- Small, high-contrast badges for "Certified Technician," "24/7 Service," or "Local Monterrey Expert" to build immediate trust.

### Lists
- Service lists use custom checkmark icons (Primary Blue) instead of standard bullets to reinforce the "problem solved" narrative.