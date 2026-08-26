---
name: nxion-project-builder
description: End-to-end orchestrator for NXION website work. Use when building or redesigning a complete client website or landing page. It analyzes the repository and business, establishes a visual direction, applies NXION web-design principles, selects approved components, implements the frontend, and performs responsive, performance, conversion, and quality review.
---

# NXION Project Builder

Own the complete website task from repository inspection through final polish. Use `nxion-web-design` for design judgment and `nxion-component-sources` for component selection whenever those skills are available. Their rules remain part of this workflow even if the calling agent cannot explicitly invoke another skill.

## Phase 1 — Understand the project

Before editing code: inspect repository structure; identify framework, language, package manager, styling, animation, icon, and UI libraries; read relevant configuration; inspect current pages/components/global CSS/theme; inspect logos, photography and assets; identify functionality that must be preserved; and infer the business, audience, offering, location context, and conversion goal from available project content.

Do not destroy working infrastructure without a clear reason.

## Phase 2 — Define the design brief

Create an internal design brief containing page goal, audience, primary CTA, design intensity (SUBTLE/MODERN/WOW), one-sentence aesthetic direction, typography, palette/tokens, composition strategy, image strategy, motion strategy, and trust/evidence strategy. Make choices specific to the business.

## Phase 3 — Establish information hierarchy

Determine what visitors need to understand and in what order. Prioritize what the company does, why it is credible, what it offers, why the visitor should care, proof/results/work, and the next action. Avoid sections added only because standard landing pages contain them.

## Phase 4 — Choose components

Use the approved NXION ecosystem: 21st.dev for complete marketing sections; React Bits for text/background/interaction enhancement; Aceternity UI for selective premium/high-impact visuals; Magic UI for focused motion/storytelling; shadcn/ui for functional primitives. Reuse existing components first. Choose section-by-section based on purpose, never by collecting random attractive components.

## Phase 5 — Implement

Preserve the framework and package manager unless change is necessary. Keep components maintainable, avoid giant monolithic page files, use design tokens consistently, adapt every imported component, use real content/assets when available, design responsively, maintain semantic HTML/accessibility, minimize unnecessary client code, keep animations purposeful, and avoid unnecessary dependencies. Preserve existing functionality while replacing presentation carefully.

## Phase 6 — Visual polish

Review the whole composition: visual hierarchy, section transitions, typography rhythm, whitespace, image treatment, CTA consistency, border/radius language, icons, motion timing, density, contrast, and balance. Remove anything that looks like demo UI.

## Phase 7 — Mobile pass

Explicitly inspect small screens. Fix navigation, text wrapping, horizontal overflow, excessive hero height, touch targets, card stacking, image crops, expensive effects, fixed/sticky collisions, and spacing. Desktop completion is not project completion.

## Phase 8 — Quality gates

Brand: interface belongs clearly to the client; palette/type are coherent; direction is intentional.

UX: offer is communicated quickly; primary CTA is clear; navigation/interactions are understandable.

Design: not a template or random component showcase; avoids generic AI-site clichés; effects do not compete with content.

Engineering: run relevant available build/checks; no obvious broken imports, unnecessary packages, avoidable runtime errors; essential functionality remains intact.

Responsive: key layouts work on mobile and desktop; no unintended horizontal overflow; motion is appropriate for mobile.

If a check can be run locally, run it rather than assuming.

## Default operating principle

Do not stop at functional. A NXION build should be production-ready, visually coherent, conversion-aware, responsive, and distinctive enough that the client cannot mistake it for an off-the-shelf template.
