---
name: Organic Industrialist
colors:
  surface: '#faf9f6'
  surface-dim: '#dadad7'
  surface-bright: '#faf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f0'
  surface-container: '#eeeeea'
  surface-container-high: '#e8e8e5'
  surface-container-highest: '#e3e3df'
  on-surface: '#1a1c1a'
  on-surface-variant: '#424843'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f1f1ed'
  outline: '#727972'
  outline-variant: '#c2c8c0'
  surface-tint: '#466550'
  primary: '#163422'
  on-primary: '#ffffff'
  primary-container: '#2d4b37'
  on-primary-container: '#99baa1'
  inverse-primary: '#adcfb4'
  secondary: '#52634a'
  on-secondary: '#ffffff'
  secondary-container: '#d2e6c5'
  on-secondary-container: '#56674e'
  tertiary: '#283129'
  on-tertiary: '#ffffff'
  tertiary-container: '#3e473f'
  on-tertiary-container: '#abb5ab'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c8ebd0'
  primary-fixed-dim: '#adcfb4'
  on-primary-fixed: '#022110'
  on-primary-fixed-variant: '#2f4d39'
  secondary-fixed: '#d5e8c8'
  secondary-fixed-dim: '#b9ccad'
  on-secondary-fixed: '#101f0b'
  on-secondary-fixed-variant: '#3b4b33'
  tertiary-fixed: '#dbe5da'
  tertiary-fixed-dim: '#bfc9bf'
  on-tertiary-fixed: '#151e17'
  on-tertiary-fixed-variant: '#404941'
  background: '#faf9f6'
  on-background: '#1a1c1a'
  surface-variant: '#e3e3df'
typography:
  headline-xl:
    fontFamily: IBM Plex Sans
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: IBM Plex Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: IBM Plex Sans
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: IBM Plex Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: IBM Plex Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.08em
  status-label:
    fontFamily: IBM Plex Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: IBM Plex Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  row-height-dense: 40px
  row-height-standard: 56px
---

## Brand & Style

This design system bridges the gap between high-utility industrial efficiency and organic environmentalism. It is designed for administrative and logistics professionals who require high-density data visualization but value a human-centric, calming aesthetic. 

The visual direction is **Modern Corporate** with a **Tactile** twist. We use a structured, grid-heavy layout to imply reliability and precision (industrial), softened by organic color palettes, generous radius values, and subtle tonal layering (earthy). The goal is to make complex approval workflows feel less like a "chore" and more like a curated, professional workspace.

## Colors

The palette is rooted in deep botanical greens and desaturated earth tones. 

- **Primary:** A deep Forest Green used for primary actions, headers, and navigation to establish authority.
- **Secondary:** A Sage Green for supportive elements, iconography, and secondary buttons.
- **Status Tones:** We avoid high-vibrancy "neon" signals. Instead, we use a muted **Gold Ochre** for Pending, a **Deep Moss** for Approved, and a **Dusty Terracotta** for Rejected. These maintain the earthy narrative while providing clear semantic differentiation.
- **Neutral:** A "Warm Paper" off-white is used for backgrounds to reduce eye strain during long administrative sessions compared to pure white.

## Typography

We employ **IBM Plex Sans** for its unique technical-yet-humanist construction, perfect for an "industrial organic" theme. It provides exceptional legibility in dense tables.

For specialized administrative data—such as Email IDs, Department codes, or IDs—we use **JetBrains Mono**. This monospaced font introduces a "tool-like" feel that helps users scan character-heavy strings without error. 

Status indicators and table headers should use the `label-caps` or `status-label` styles to clearly distinguish metadata from primary content.

## Layout & Spacing

The system uses a **Fixed Grid** on desktop (12 columns, 1200px max-width) and a fluid layout for mobile devices. 

Administrative workflows require two density modes:
1. **Standard:** Used for general navigation and simple forms (8px/16px padding).
2. **Dense:** Used for large data tables (like the provided approver list). This reduces vertical padding to 4px–8px to allow more information to be visible above the fold.

Gutters are fixed at 16px to maintain a tight, organized structure, mirroring the efficiency of an industrial ledger.

## Elevation & Depth

We avoid heavy drop shadows to keep the interface feeling light and modern. Instead, we use **Tonal Layers** and **Low-Contrast Outlines**.

- **Level 0 (Surface):** Warm paper neutral background.
- **Level 1 (Cards/Containers):** Pure white background with a 1px border in `tertiary_color_hex`.
- **Level 2 (Modals/Popovers):** Pure white with a soft, diffused 12% opacity shadow tinted with the primary forest green.

This approach creates depth through color theory rather than artificial lighting, maintaining the organic feel.

## Shapes

We use **Soft** roundedness (0.25rem). This subtle rounding takes the edge off the industrial grid without making the interface feel "bubbly" or consumer-grade. 

- **Input Fields/Buttons:** 4px radius.
- **Status Chips:** 12px radius (pill-style) to distinguish them as interactive or status-bearing elements against the rectangular structure of the grid.
- **Cards:** 8px radius for a distinct container feel.

## Components

### Status Chips
Approval states are represented by filled chips with high-contrast text:
- **Pending:** Ochre background, dark brown text. Includes a "clock" icon.
- **Approved:** Moss background, white text. Includes a "check" icon.
- **Rejected:** Terracotta background, white text. Includes an "X" icon.

### Tables
Tables should use alternating row stripes in a very faint `tertiary_color_hex` (3% opacity) to aid horizontal scanning. Headers must be "sticky" and use `label-caps` typography with a solid 2px bottom border in the primary green.

### Buttons
- **Primary:** Solid `primary_color_hex` with white text.
- **Secondary:** Ghost style with `primary_color_hex` border and text.
- **Approve/Reject Actions:** When placed inside a row, these should be icon-only or small-text buttons using the specific status colors to provide immediate visual feedback of the action's intent.

### Inputs
Search bars and filter inputs use a "Search" icon prefix and a subtle inner shadow to imply a "sunken" field, making the paper-like surface feel tactile.