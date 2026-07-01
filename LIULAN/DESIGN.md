---
name: Livre et Feu Design System
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#c6c6c6'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b5b5b5'
  tertiary: '#ffffff'
  on-tertiary: '#2a313d'
  tertiary-container: '#dce2f3'
  on-tertiary-container: '#5e6572'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c6'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#dce2f3'
  tertiary-fixed-dim: '#c0c7d6'
  on-tertiary-fixed: '#151c27'
  on-tertiary-fixed-variant: '#404754'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-xl-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '500'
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
    lineHeight: '1.6'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  bilingual-subtext:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is a high-end editorial framework designed for "Livre et Feu," balancing intellectual depth with pioneering digital precision. It adopts a **Neo-Minimalist / Editorial** style, utilizing a "Deep Space" aesthetic characterized by high-contrast typography against a pure black void.

The brand personality is visionary and professional. It rejects unnecessary decoration in favor of structural integrity, clear component boundaries, and rhythmic density. The emotional response is one of authority and calm, providing a sophisticated environment for bilingual intellectual discourse.

## Colors

The palette is strictly monochromatic to emphasize content and form. 
- **Pure Black (#000000)**: Used for the primary background to create an infinite "Deep Space" feel.
- **White (#ffffff)**: Reserved for primary headings and high-priority actions.
- **Light Grey (#e2e2e2)**: The standard color for body copy to reduce eye strain against the black background.
- **Soft Grey (#e5e7eb) & Muted Grey (#6b7280)**: Used for secondary metadata, captions, and decorative grid lines.
- **Surface (#e6e8ec)**: Used sparingly for high-contrast "paper" moments or inverted components.

Maintain a "True Dark" aesthetic—avoid lifting the background color to dark grey; depth should be created through borders and transparency rather than lightening the base.

## Typography

This design system employs **Inter** for all Latin characters. For Chinese characters (SC/TC), utilize **Source Han Sans** or the highest-quality system sans-serif (PingFang SC) to maintain a matched weight and optical density.

### Bilingual Handling
- **Vertical Rhythm:** When mixing Latin and Chinese, increase line-height by 10% to accommodate the larger visual footprint of Hanzi.
- **Hierarchy:** Use bold weights for Latin headings and medium weights for Chinese headings to ensure equal perceived "blackness" on the page.
- **Labels:** Small labels and UI micro-copy should use a tracked-out uppercase style for Latin, while Chinese equivalents should remain at a standard weight without letter spacing.

## Layout & Spacing

The design system is built on a **4px baseline grid**, ensuring editorial precision. 

### Grid Model
- **Desktop:** 12-column fluid grid with 24px gutters and 64px outer margins.
- **Mobile:** 4-column fluid grid with 16px gutters and 16px outer margins.
- **Editorial Density:** Use "compact" spacing for metadata blocks (4px–8px) and "expansive" spacing for section breaks (48px+) to create a rhythmic, magazine-like feel.

### Component Boundaries
Use 1px solid borders (#1a1a1a) to define content zones rather than shadows. Elements should feel "locked" into the grid.

## Elevation & Depth

This design system avoids traditional elevation shadows. Depth is communicated through:
- **Tonal Layering:** The primary layer is #000000. Overlays and cards utilize a semi-transparent dark tint (rgba(255,255,255, 0.05)) over the black to create a "glass" effect.
- **Low-Contrast Outlines:** 1px borders in Muted Grey (#6b7280) or darker define interactive areas.
- **Scrims:** For text overlays on imagery, use a subtle 40% opacity black grid pattern instead of a standard gradient fade to maintain the technical, pioneering aesthetic.
- **Shadows:** Only used for floating modals—very large, 0-opacity-to-20%, 64px blur, pure black shadows.

## Shapes

The shape language is strictly **Sharp (0px)**. 

To maintain the professional and architectural tone, all containers, buttons, and input fields must feature 90-degree corners. This creates a structural, rigid framework that mimics premium printed journals. Softness is introduced only through typography and photography, never through geometry.

## Components

### Buttons
- **Primary:** Solid White background, Pure Black text, All-caps, Sharp corners.
- **Secondary:** Transparent background, 1px White border, White text.
- **Hover States:** Secondary buttons fill with White on hover; Primary buttons shift to Light Grey (#e2e2e2).

### Inputs & Form Fields
- 1px border (#6b7280) on bottom only for a minimal editorial look, or full box for high-density data.
- Placeholder text in Muted Grey.
- Focus state: Border changes to White.

### Cards
- No fill, 1px border (#1a1a1a). 
- Use the 4px grid to align internal padding (typically 24px).
- Bilingual titles: Latin primary, Chinese secondary (smaller, Muted Grey) directly underneath or adjacent.

### Grid Overlays
- A decorative/functional 10% opacity white line grid can be toggled or used as a background element in headers to emphasize the "visionary" and "structured" nature of the brand.