---
name: portfolio-design
description: "Use when designing, reviewing, refining, or auditing the Gibson.dev portfolio website. Covers its eight static pages, visual system, responsive layouts, typography, navigation, motion, accessibility, and design documentation."
---

# Portfolio Design Skill

Use this skill for visual and interaction work in the Gibson.dev portfolio. The site is a static HTML/CSS/JavaScript project under `portfolio/`, with eight pages sharing `assets/css/style.css`, `assets/css/responsive.css`, and shared JavaScript.

## Project context

- Surface mode: **Experience**. The work itself should lead; the interface should recede enough for visitors to inspect engineering projects and research.
- Existing direction: **The Engineering Fieldnote**, documented in `portfolio/docs/DESIGN_SYSTEM.md`.
- Read `portfolio/docs/DESIGN_CRITIQUE.md` before broad visual changes.
- The HTML pages and their factual content are authoritative. Preserve the user's copy, project descriptions, claims, and information architecture unless the user explicitly requests content work.
- This skill is project-specific guidance. Impeccable's official skill and commands are documented at https://github.com/pbakaus/impeccable.

## Required workflow

1. **Inspect before editing.** Read the relevant HTML, shared CSS, responsive CSS, and existing design documentation. Do not assume an old selector or screenshot still describes the current implementation.
2. **Classify the task.**
   - Refinement: preserve the established visual identity, content, behavior, and structure outside the requested scope.
   - Redesign: replace the visual world only when the user explicitly asks for a redesign or approves a new direction.
3. **State the design thesis.** Identify the primary reading path, the most important element, the grouping logic, spacing rhythm, and what changes at each viewport.
4. **Fix the cause at the narrowest shared level.** Prefer shared tokens and component rules. Add page-specific rules only when the page structure genuinely differs.
5. **Protect content.** Do not rewrite factual statements, add achievements, invent project metrics, replace placeholder links, or change image sources during a visual-only task.
6. **Verify honestly.** Run available syntax and structural checks. Inspect the rendered site at wide desktop, intermediate, tablet, and narrow mobile sizes when browser tooling is available. If it is not available, report source-level checks separately and leave visual QA explicitly open.

## Visual invariants

- Use the palette, type pairing, spacing, and component rules in `portfolio/docs/DESIGN_SYSTEM.md`.
- Use Space Grotesk for headings and IBM Plex Sans for body text.
- Keep the background and surfaces dark and slightly cool; blue is the primary interaction color and amber is a restrained secondary accent.
- Preserve clear hierarchy and a readable text measure. Avoid equal-weight sections and repetitive card grids.
- Cards group related content; they are not default wrappers. Never nest cards.
- Use borders and tonal surfaces for depth. Reserve shadows for floating controls.
- Do not add heading gradients, decorative glows, generic space artwork, gratuitous glass effects, or decorative icon tiles.
- Do not add hover lift, pointer sway, scaling, bounce, or image zoom. The user explicitly prefers still surfaces. Hover may communicate state through color only.\n- A deliberate homepage orbit animation is an explicit exception: it must rotate around the portrait in the plane of the screen and stop under `prefers-reduced-motion`.
- Keep motion purposeful and respect `prefers-reduced-motion`.
- Maintain visible focus, semantic headings, labelled controls, keyboard operation, and usable touch targets.

## Responsive requirements

Check at 1440px, 1024px, 768px, and 390px when rendered-browser tooling is available. Also check zoom and long text where practical.

- Navigation must remain usable and consistent across all eight pages.
- No heading or control may be hidden under the fixed navigation.
- Split layouts must reflow without changing the intended reading order.
- Grids must collapse according to content priority, not merely to avoid overflow.
- No horizontal page overflow, clipped text, or overlapping controls.
- Mobile menu state must remain accessible and operable by keyboard.

## Accessibility and quality floor

- Normal text contrast target: at least 4.5:1; large text: at least 3:1.
- Focus indicators must be clearly visible against every surface.
- Controls need accessible names and associated labels.
- Buttons and links should have comfortable touch areas (aim for 44px or larger).
- Avoid communicating status through color alone.
- Reduced-motion preferences must be honored.
- Check loading, empty, error, and success states where the component has them.

## Impeccable workflow

Use the official Impeccable skill when installed. Relevant commands include:

- `/impeccable context` to load project context.
- `/impeccable critique <target>` for a design review.
- `/impeccable layout <target>` for hierarchy, spacing, and responsive structure.
- `/impeccable typeset <target>` for typography.
- `/impeccable audit <target>` for accessibility, performance, and responsive checks.
- `/impeccable polish <target>` for a final refinement pass.

Read the command's reference before using it. Follow the official skill's rules about rendered evidence, detector output, and review provenance. Do not pretend to have run an unavailable command. Do not copy the entire upstream skill into this project: keep this file focused on the portfolio's constraints and use the upstream skill for its general method.

## Completion report

Report:
- files and shared components changed;
- design decisions made and why;
- checks actually run and their results;
- browser sizes actually inspected;
- remaining issues and unverified items.

A source-level pass is not rendered visual QA. Never call the design finished until the rendered layouts have been inspected.
