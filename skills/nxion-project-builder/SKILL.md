---
name: nxion-project-builder
description: End-to-end orchestrator for NXION website work. Use when building or redesigning a complete client website or landing page. It analyzes the repository and business, establishes a visual direction, applies NXION web-design principles, selects approved components, implements the frontend, and performs responsive, performance, conversion, and quality review.
---

# NXION Project Builder

Own the complete website task from repository inspection through final polish.

Use the NXION specialist skills as a pipeline whenever they are available:
- `nxion-creative-director` for concept and narrative
- `nxion-web-design` for visual system and UX
- `nxion-component-sources` for component selection
- `nxion-motion-director` for animation and scroll choreography
- `nxion-webgpu-3d` for GPU/3D work
- `nxion-awwwards-reviewer` for final quality gate

Their rules are part of this workflow even if the calling agent cannot explicitly invoke another skill.

## Phase 1 — Understand the project

Before editing code:

1. Inspect repository structure.
2. Identify framework, language, package manager, styling, animation, icon, and UI libraries.
3. Read relevant package manifest and configuration.
4. Inspect current pages and reusable components.
5. Inspect global CSS/theme tokens.
6. Inspect available logo, photography, product images, and other assets.
7. Identify existing functionality that must be preserved.
8. Identify the business, audience, services/products, location context, and conversion goal from available project content.

Do not destroy working infrastructure without a clear reason.

## Phase 2 — Define the creative concept

For premium or experimental builds, use `nxion-creative-director` thinking first. Generate multiple materially different directions when the brief is open-ended, then select the strongest direction based on brand fit, conversion clarity, feasibility, and distinctiveness.

Define the signature idea, narrative chapters, visual metaphor, hero behavior, and the role of motion/3D before implementation.

## Phase 3 — Define the design brief

Create an internal design brief containing:

- page goal
- audience
- primary CTA
- design intensity: SUBTLE, MODERN, or WOW
- one-sentence aesthetic direction
- typography direction
- palette/token direction
- layout/composition strategy
- image strategy
- motion strategy
- trust/evidence strategy

Make choices specific to this business.

## Phase 4 — Establish information hierarchy

Determine what visitors need to understand and in what order.

Prioritize:
- what the company does
- why it is credible
- what it offers
- why the visitor should care
- proof/results/work
- next action

Avoid adding sections only because standard landing pages contain them.

## Phase 5 — Choose components

Use the approved NXION ecosystem:

- 21st.dev: complete marketing sections
- React Bits: text/background/interaction enhancement
- Aceternity UI: selective premium/high-impact visual sections
- Magic UI: focused motion and visual storytelling
- shadcn/ui: functional primitives

Reuse existing components first.

Choose components section-by-section based on purpose. Never build a page by collecting random attractive components.

## Phase 6 — Implement

Implementation requirements:

- preserve the existing framework unless change is necessary
- preserve the package manager
- keep components maintainable
- avoid giant monolithic page files
- use design tokens consistently
- adapt every imported component
- use real content/assets when available
- use responsive layouts intentionally
- maintain semantic HTML and accessibility
- minimize unnecessary client-side code
- keep animations purposeful
- avoid unnecessary dependencies

If functionality already exists, preserve it while replacing the presentation layer carefully.

## Phase 7 — Motion and 3D integration

If motion is conceptually important, apply `nxion-motion-director` rules and define a consistent motion language before adding timelines.

If 3D/GPU is conceptually important, apply `nxion-webgpu-3d` rules. Prefer WebGPU as progressive enhancement, with WebGL and lightweight 2D/video fallbacks. Core content and conversion must remain available without advanced GPU support.

Do not add motion or 3D merely to increase spectacle.

## Phase 8 — Visual polish and mobile pass

Review the full composition, not individual components only.

Check:
- visual hierarchy
- section transitions
- typography rhythm
- whitespace
- image crop/treatment
- CTA consistency
- border/radius consistency
- icon consistency
- motion timing
- density
- contrast
- visual balance

Remove anything that looks like demo UI.

### Mobile pass

Explicitly inspect small-screen behavior.

Fix:
- navigation
- text wrapping
- horizontal overflow
- excessive hero height
- tiny touch targets
- poor card stacking
- awkward image crops
- overly expensive effects
- fixed/sticky collisions
- spacing that is too large or too dense

Do not consider the project complete after desktop only.

## Phase 9 — Quality gates

Apply `nxion-awwwards-reviewer` as the final critical review for premium/showcase work. Do not declare completion while major blockers remain.

Before finishing, verify:

### Brand
- The interface clearly belongs to this client.
- The palette and typography are coherent.
- The visual direction is intentional.

### UX
- The page communicates the offer quickly.
- The primary CTA is clear.
- Navigation and interaction are understandable.

### Design
- It does not look like a template.
- It does not look like a random component showcase.
- It avoids generic AI-site clichés.
- Effects do not compete with content.

### Engineering
- The project builds or passes the relevant available checks.
- No obvious broken imports.
- No unnecessary packages.
- No avoidable console/runtime errors.
- Existing essential functionality remains intact.

### Responsive
- Key layouts are usable on mobile and desktop.
- There is no unintended horizontal overflow.
- Motion is appropriate for mobile.

If a check can be run locally, run it rather than assuming.

## Default operating principle

Do not stop at "functional."

A NXION build should be production-ready, visually coherent, conversion-aware, responsive, and distinctive enough that the client cannot mistake it for an off-the-shelf template.
