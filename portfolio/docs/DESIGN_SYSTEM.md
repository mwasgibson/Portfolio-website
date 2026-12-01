---
name: Gibson.dev Portfolio
description: A restrained, dark engineering portfolio with clear editorial hierarchy and blue-led interaction.
colors:
  primary: "#3b82f6"
  primary-strong: "#2563eb"
  primary-soft: "rgba(59,130,246,.14)"
  accent: "#d97706"
  background: "#09090b"
  surface: "#111318"
  surface-raised: "#171a21"
  card: "#14171e"
  border: "rgba(255,255,255,.09)"
  border-strong: "rgba(255,255,255,.15)"
  text: "#f4f6fb"
  muted: "#a1a8b5"
  muted-strong: "#c4cad4"
typography:
  display:
    fontFamily: "Space Grotesk, IBM Plex Sans, sans-serif"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.04em"
  body:
    fontFamily: "IBM Plex Sans, system-ui, sans-serif"
    fontWeight: 400
    lineHeight: 1.7
rounded:
  control: "12px"
  card: "16px"
  feature: "24px"
spacing:
  base: "4px"
  section: "104px"
  container: "1680px"
---

# Design System: Gibson.dev Portfolio

## Overview

**Creative North Star: The Engineering Fieldnote.**

The portfolio should feel like a carefully composed record of real engineering work: confident, technical, legible, and personal without looking like a generic SaaS landing page. The work itself leads. The interface gives projects, research, and writing room to breathe, then uses a consistent navigation and typographic system to connect the eight pages.

**Visitor mode:** Experience. Visitors are exploring the engineer's work and deciding whether the projects, thinking, and approach are relevant to them. The first viewport should establish identity and direction; the rest of the page should make the work easy to inspect.

**Key characteristics**
- Dark, slightly blue-tinted surfaces with one clear blue action color and a restrained amber accent.
- Expressive display typography paired with readable body text.
- Clear hierarchy and deliberate changes in section density.
- Quiet components: borders and tonal surfaces do the structural work; motion does not.
- The existing page copy and project facts remain authoritative.

## Colors

The palette is dark and cool, with blue reserved for primary actions, active navigation, links, and focused emphasis. Amber is a small secondary signal, not a competing accent.

### Primary
- **Signal Blue** (`#3b82f6`): primary accent for links, active states, and supporting emphasis.
- **Action Blue** (`#2563eb`): primary button surface and high-priority actions.
- **Soft Blue** (`rgba(59,130,246,.14)`): subtle tag and selected-state backgrounds.

### Secondary
- **Workbench Amber** (`#d97706`): restrained labels and small status accents.

### Neutral
- **Night Canvas** (`#09090b`): main page background.
- **Graphite Surface** (`#111318`): navigation and secondary regions.
- **Raised Graphite** (`#171a21`): controls and raised panels.
- **Carbon Card** (`#14171e`): content surfaces.
- **Quiet Border** (`rgba(255,255,255,.09)`): standard component boundary.
- **Strong Border** (`rgba(255,255,255,.15)`): visible control and focus-adjacent boundary.
- **Primary Ink** (`#f4f6fb`): headings and primary text.
- **Secondary Ink** (`#a1a8b5`): body and supporting text.
- **Emphasised Secondary Ink** (`#c4cad4`): labels and secondary emphasis.

**The One Accent Rule.** Blue carries interaction and hierarchy. Amber is never used for a second primary action on the same view.

## Typography

**Display Font:** Space Grotesk (sans-serif fallback)
**Body Font:** IBM Plex Sans (system sans-serif fallback)

**Character:** Space Grotesk gives headings a more distinctive geometric voice; IBM Plex Sans keeps longer descriptions and technical detail calm and readable.

### Hierarchy
- **Display** (700, clamp 2.7rem–5.35rem, line-height 1.08): page and homepage lead headings.
- **Headline** (700, clamp 1.65rem–2.55rem, line-height 1.15): section headings.
- **Title** (600, 1.2rem, line-height 1.2): cards and subsections.
- **Body** (400, 1rem, line-height 1.7): paragraphs; keep long-form measures near 65–75 characters per line.
- **Label** (700, .76rem, letter-spacing .16em): compact section labels and metadata only.

**The Two Voice Rule.** Space Grotesk is for headings; IBM Plex Sans is for everything designed to be read continuously. Do not add a third font without a specific content role.

## Layout

- Main content container is fluid on desktop, capped at 1680px, with side gutters that scale with the viewport. This lets section grids and project layouts use the available canvas instead of sitting in a narrow central column.
- The homepage uses a centred portrait composition with a rotating elliptical identity ring, a short typing line beneath the portrait, and a continuous right-to-left focus ticker. Project and featured-research cards are full-card links when a verified destination exists. Inner pages use context-specific grids for Projects, About, Journey, and Contact.
- Inner pages begin with a clear title or hero, followed by grouped content sections.
- Use a 4px base spacing scale. Tight spacing belongs inside a group; larger intervals separate sections and distinct ideas.
- Let section layouts and grids use the available canvas, while keeping paragraph measures controlled for comfortable reading.
- Responsive layout uses 1100px, 900px, 700px, and 480px thresholds.
- At 900px and below, desktop navigation gives way to the mobile menu. At narrow widths, split layouts stack and content grids collapse.
- The About page's first section receives additional top padding on mobile so its title clears the fixed navigation.

**The Reading Order Rule.** Preserve the DOM reading order when columns stack or images move. The visual hierarchy must not create a different keyboard or screen-reader sequence.

## Elevation & Depth

Depth is primarily tonal: background, surface, and card colors establish layers. Borders separate components. Shadows are reserved for floating navigation or controls that genuinely sit above page content. Cards do not need both a strong border and a large shadow.

## Shapes

- Cards use a restrained 16px radius.
- Controls use a 12px radius.
- Larger image frames may use 24px corners.
- Tags use a pill shape because they represent compact metadata, not large content containers.
- Borders are subtle but visible against the dark canvas.

## Components

### Navigation
- Fixed translucent dark bar with a consistent eight-page destination set.
- Active route is identified by text color and a simple underline.
- Mobile navigation is controlled by a labelled button with an expanded state.
- The menu closes on outside click, Escape, and link activation.

### Buttons
- Primary actions use Action Blue with white text and a minimum 48px height.
- Secondary actions use a quiet surface and visible border.
- Hover feedback may adjust color, but must not move, scale, or bounce the control.
- Keyboard focus remains obvious with a high-contrast outline.

### Cards
- Use cards when they group a genuinely related set of information, not as the default wrapper for every section.
- Cards use a flat tonal surface, subtle border, and consistent internal padding.
- Do not nest cards or add decorative icon tiles by default.

### Forms
- Labels remain visible and associated with their controls.
- Inputs use a darker inset surface, clear border, and visible focus treatment.
- Error and success states must be distinguishable without relying on color alone.

### Images
- Use verified local assets with explicit aspect ratios and useful alt text.
- Do not invent or substitute profile imagery. Confirm an asset path before changing it.

## Motion

Motion is restrained and functional. The desktop content canvas expands to 1680px with fluid gutters; wide timeline and research layouts use more of that space, while paragraphs retain readable line lengths. The portfolio uses loader/progress/reveal behavior and one intentionally prominent homepage orbit animation requested as part of the hero concept. Keep ordinary cards, buttons, and images still. The orbit and ticker stop when `prefers-reduced-motion` is enabled.

**The Still Surface Rule.** No hover lift, card sway, scale-on-hover, or bounce. Feedback should communicate state without shifting layout.

## Do's and Don'ts

- Do preserve the existing portfolio copy, project descriptions, and page information architecture unless content changes are explicitly requested.
- Do use shared styles and current HTML classes before introducing one-off page overrides.
- Do check wide, intermediate, tablet, and narrow layouts.
- Do verify text contrast, keyboard focus, touch target size, and reduced-motion behavior.
- Do keep the visual system specific to engineering work and the actual projects.
- Don't add gradients to heading text, decorative glows, gratuitous glass blur, or motion for its own sake.
- Don't use Inter or Playfair Display as defaults; use the approved Space Grotesk and IBM Plex Sans pairing.
- Don't make every content group a card.
- Don't change factual copy, project claims, placeholder destinations, or image sources as part of a visual-only pass.

## Design workflow

The project-specific design skill lives at `.agents/skills/portfolio-design/SKILL.md`. It adapts the workflow from [Impeccable](https://github.com/pbakaus/impeccable): inspect the incumbent system, decide whether the task is refinement or redesign, state the hierarchy and layout thesis, make the smallest shared-system change that solves the issue, and verify the rendered experience at its supported sizes.

Use the Impeccable CLI and browser capture tools when they are installed and available. Never claim a detector scan, screenshot review, or browser QA was completed unless it actually ran. The project skill is the operational checklist; this document remains the source of truth for the portfolio's actual visual tokens and components.

## Maintenance

1. Treat the eight HTML pages as the source of truth for content and structure.
2. Treat `style.css` and `responsive.css` as the source of truth for shared visual implementation.
3. Update this document when active tokens, typography, layout, or components change.
4. Keep changes shared and deliberate; avoid page-specific overrides unless the page genuinely has a unique structure.
5. Verify desktop, intermediate, tablet, and mobile rendering before merging design work.
