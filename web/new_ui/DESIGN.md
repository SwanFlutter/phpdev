---
name: PHP Package Ecosystem
colors:
  surface: '#fbf8fe'
  surface-dim: '#dbd9de'
  surface-bright: '#fbf8fe'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f8'
  surface-container: '#efedf2'
  surface-container-high: '#e9e7ed'
  surface-container-highest: '#e4e1e7'
  on-surface: '#1b1b1f'
  on-surface-variant: '#45464f'
  inverse-surface: '#303034'
  inverse-on-surface: '#f2f0f5'
  outline: '#767680'
  outline-variant: '#c6c5d1'
  surface-tint: '#4d5b93'
  primary: '#37457b'
  on-primary: '#ffffff'
  primary-container: '#4f5d95'
  on-primary-container: '#d3d9ff'
  inverse-primary: '#b7c4ff'
  secondary: '#8e4e00'
  on-secondary: '#ffffff'
  secondary-container: '#ff9727'
  on-secondary-container: '#673700'
  tertiary: '#725c09'
  on-tertiary: '#ffffff'
  tertiary-container: '#c4a953'
  on-tertiary-container: '#4e3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b7c4ff'
  on-primary-fixed: '#04164c'
  on-primary-fixed-variant: '#35437a'
  secondary-fixed: '#ffdcc1'
  secondary-fixed-dim: '#ffb778'
  on-secondary-fixed: '#2e1500'
  on-secondary-fixed-variant: '#6c3a00'
  tertiary-fixed: '#ffe084'
  tertiary-fixed-dim: '#e1c46b'
  on-tertiary-fixed: '#231b00'
  on-tertiary-fixed-variant: '#564500'
  background: '#fbf8fe'
  on-background: '#1b1b1f'
  surface-variant: '#e4e1e7'
  surface-background: '#F9FAFB'
  surface-card: '#FFFFFF'
  text-main: '#1F2937'
  text-muted: '#6B7280'
  php-blue-dark: '#3B4673'
  composer-orange-soft: '#FFF7ED'
  syntax-background: '#111827'
  error-red: '#B94629'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  code-inline:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max-width: 1280px
  gutter: 1.5rem
  section-padding: 4rem
  card-padding: 1.5rem
  hero-gap: 2rem
---

## Brand & Style

The design system is engineered for the PHP developer community, emphasizing technical reliability, clarity, and the heritage of the Composer ecosystem. It transitions from a utility-first aesthetic to a **Corporate / Modern** style that prioritizes information density and readability without the clutter of legacy web layouts.

The visual direction is grounded in "Systemic Professionalism." It uses expansive whitespace to separate package metadata from documentation, ensuring that developers can find specific versioning and installation strings instantly. The mood is focused and industrial, yet welcoming through the use of soft-shadowed surfaces and a refined color interplay between established PHP and Composer brand marks.

## Colors

The palette leverages the authoritative **PHP Blue** (#4F5D95) as the primary brand anchor for navigation and structural elements. **Composer Orange** (#F28D1A) is used strategically as a secondary accent for high-importance actions, search focus states, and key notifications, maintaining the visual link to the CLI tool.

Neutral scales are biased toward a cool-gray spectrum to maintain a modern, "SaaS-like" feel. Backgrounds use an off-white tint to reduce eye strain, while code blocks utilize a deep midnight-blue background to provide high contrast for syntax highlighting.

## Typography

This design system employs a tiered typography strategy. **Hanken Grotesk** is used for headlines to provide a sharp, contemporary geometric feel that suggests precision. **Inter** serves as the workhorse for body copy and metadata, chosen for its exceptional legibility at small sizes—critical for package descriptions and version lists.

**JetBrains Mono** is the dedicated typeface for technical strings, command-line snippets, and version numbers. It ensures that characters like `0` and `O` or `1` and `l` are easily distinguishable, reducing errors during copy-paste operations.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centered to create a focused reading experience. It uses a 12-column grid system that allows for a standard 2/3 and 1/3 split for package details and sidebar metadata.

- **Desktop:** 1280px max-width, 24px gutters, 64px vertical section spacing.
- **Tablet:** 100% width, 32px side margins, cards stack vertically.
- **Mobile:** 16px side margins, tight vertical spacing (32px), with navigation condensed into a search-first interface.

A strict 8px-based spacing scale is used for all internal component relationships to ensure visual rhythm and predictable alignment.

## Elevation & Depth

The design system utilizes **Tonal Layers** combined with **Ambient Shadows** to define hierarchy. 

The primary canvas is flat, using `surface-background`. Cards and input containers are elevated using a single-pixel low-contrast stroke (#E5E7EB) and a soft, diffused shadow (0 4px 6px -1px rgba(0, 0, 0, 0.05)). This approach avoids the heavy, dated gradients of the original site while clearly separating "content containers" from the "page base." High-priority elements, such as the hero search bar, receive a slightly deeper shadow on focus to draw the user’s attention.

## Shapes

The shape language is consistently **Rounded**, using an 8px (0.5rem) base radius for standard cards and input fields. This provides a approachable, modern feel that softens the "data-heavy" nature of a repository.

Large interactive elements like buttons and the hero search bar may use up to 12px (0.75rem) to signify their importance. Code blocks should maintain the same 8px radius to ensure they feel like integrated parts of the layout rather than harsh, jagged inserts.

## Components

### Hero Search Bar
The central feature of the home and browse pages. It should be oversized (height: 64px), featuring a `body-lg` font size. On focus, the border shifts to `secondary_color_hex` (Composer Orange) with a subtle outer glow.

### Package Cards
Used in search results. Features a high-contrast title in `primary_color_hex`. Metadata (downloads, stars, last update) should be styled in `body-sm` using `text-muted`, often accompanied by monochromatic icons.

### Buttons
- **Primary:** Solid `primary_color_hex` with white text. 
- **Secondary/Action:** Solid `secondary_color_hex` for "Submit" or "Install" actions.
- **Ghost:** Border-only or text-only for secondary navigation like "Browse" or "About."

### Code Blocks
Syntactically highlighted blocks using the `syntax-background`. They should include a "Copy" button in the top-right corner that appears on hover, utilizing a small pill-shaped design.

### Tags & Chips
Used for package keywords. These should be low-contrast (light gray background with `text-main`) with a `label-caps` typography style and 4px border radius.