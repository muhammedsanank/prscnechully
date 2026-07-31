---
name: Heritage Athletics
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#43474d'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#74777e'
  outline-variant: '#c4c6ce'
  surface-tint: '#49607e'
  primary: '#000f22'
  on-primary: '#ffffff'
  primary-container: '#0a2540'
  on-primary-container: '#768dad'
  inverse-primary: '#b0c8eb'
  secondary: '#bb001d'
  on-secondary: '#ffffff'
  secondary-container: '#e2232f'
  on-secondary-container: '#fffbff'
  tertiary: '#0c0f10'
  on-tertiary: '#ffffff'
  tertiary-container: '#212425'
  on-tertiary-container: '#898b8c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#b0c8eb'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#314865'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3ae'
  on-secondary-fixed: '#410004'
  on-secondary-fixed-variant: '#930014'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Archivo Narrow
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Archivo Narrow
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.1'
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Archivo Narrow
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.08em
  malayalam-body:
    fontFamily: Noto Sans Malayalam
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.8'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is built for a sports and cultural institution that balances a legacy of excellence with the vitality of "Big Dreams." The brand personality is authoritative yet inclusive, evoking the disciplined energy of a professional sports club and the warmth of a community hub. 

The aesthetic follows a **Corporate / Modern** approach with a high-performance edge. It utilizes structured layouts, bold color blocks, and crisp precision to signal reliability, while dynamic photography and vibrant accents inject energy. The visual language emphasizes "Strength through Unity," combining a sophisticated professional veneer with grassroots approachability.

## Colors
The palette is rooted in tradition and high-intensity performance. 

*   **Primary (Deep Navy Blue):** Used for core branding, headers, and primary surfaces to convey stability, heritage, and professionalism.
*   **Secondary (Vibrant Accent Red):** Reserved for action-oriented elements, alerts, and highlighting "Big Dreams" content. It provides the energetic pulse of the design.
*   **Tertiary (Off-White/Cool Gray):** A foundation for content areas to ensure the navy and red remain impactful without overwhelming the user.
*   **Neutral:** A range of deep grays and blacks for high-contrast typography and functional interface borders.

## Typography
The typography strategy prioritizes legibility and a "sporting press" aesthetic. 

**Archivo Narrow** is used for headlines to provide a condensed, impactful look reminiscent of vintage sports posters and modern news outlets. **Inter** serves as the primary body face for its exceptional clarity in functional contexts. For technical data—such as scores, dates, and statistics—**JetBrains Mono** adds a precise, modern touch.

For **Malayalam text support**, the system utilizes Noto Sans Malayalam, matched in optical weight to Inter, ensuring a seamless bilingual experience that respects the cultural heritage of the club.

## Layout & Spacing
This design system employs a **Fluid Grid** model based on an 8px square rhythm. 

*   **Desktop:** A 12-column grid with 24px gutters and 48px side margins. Large-scale imagery and "Hero" sections should bleed to the edge or follow the 80px vertical rhythm.
*   **Tablet:** An 8-column grid with 16px gutters and 24px margins.
*   **Mobile:** A 4-column grid with 16px gutters and 16px margins. 

Layouts should favor verticality and "stacks" of information, mimicking the structured flow of a leaderboard or match schedule. Use wide gutters to maintain the "Modern" feel and prevent the UI from feeling cramped.

## Elevation & Depth
Depth is created through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. This maintains the clean, "professional" look.

- **Level 0 (Base):** Off-white or Navy background.
- **Level 1 (Cards):** White surfaces with a subtle 1px border (#E5E7EB).
- **Level 2 (Interactive):** Elements that require focus use a slight "Lift" effect—a soft, 8% opacity navy shadow with a 4px blur, signaling interactivity without breaking the flat aesthetic.
- **Level 3 (Modals):** High-contrast overlays with a 20% backdrop dimming to focus attention on critical community alerts or membership forms.

## Shapes
The shape language is **Soft (0.25rem)**. This subtle rounding takes the aggressive edge off the professional aesthetic, making the UI feel modern and approachable rather than cold or institutional. 

- Match cards and news tiles use `rounded-lg` (0.5rem) to feel like contained, tactile units.
- Action buttons and input fields use the base `rounded` (0.25rem).
- Decorative elements, such as score badges or player avatars, may use circular clips to contrast against the structured grid.

## Components

### Buttons
Primary buttons are solid Navy (#0A2540) with White text, using `headline-sm` typography for high visibility. Secondary "Action" buttons use the Accent Red (#D91A2A) to draw attention to "Join" or "Donate" prompts.

### Cards
Cards for news or events feature a top-aligned image, a 1px border, and `label-caps` for categories (e.g., "FOOTBALL," "CULTURAL"). They should use white backgrounds to pop against the off-white base layer.

### Lists & Data Tables
Given the sports focus, lists for "Recent Scores" or "Upcoming Events" should use a zebra-stripe pattern with alternating Off-White and White rows. Use `jetbrainsMono` for all numeric data.

### Input Fields
Inputs are clean with a 1px neutral border. Upon focus, the border transitions to a 2px Primary Navy stroke. Labels always remain visible, using `label-caps` positioned above the field.

### Chips & Badges
Small, high-contrast badges indicate status (e.g., "LIVE," "CLOSED," "WIN"). "LIVE" status always uses the Accent Red with a pulsing animation to evoke urgency and excitement.