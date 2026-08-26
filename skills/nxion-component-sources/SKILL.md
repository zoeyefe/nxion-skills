---
name: nxion-component-sources
description: Select and adapt frontend components from the NXION-approved ecosystem: 21st.dev, React Bits, Aceternity UI, Magic UI, and shadcn/ui. Use when a web project needs sections, interactive effects, functional UI, motion, or reusable components without creating a mismatched component showcase.
---

# NXION Component Sources

Use approved component libraries intelligently. Do not browse or import components randomly.

## Approved sources and roles

### 21st.dev
Primary source for complete marketing sections and composition ideas: heroes, navigation, CTA sections, features/services, testimonials, pricing, cards, and landing-page blocks.

### React Bits
Primary source for expressive enhancement: text animation, background effects, hover behavior, cursor interactions, reveal effects, decorative motion, and interactive details. It should enhance a composition rather than define every section.

### Aceternity UI
Use selectively for premium heroes, bento treatments, spotlight, parallax, advanced cards, 3D interactions, and high-impact effects. One memorable effect is usually stronger than five.

### Magic UI
Use for focused motion and visual storytelling such as marquee, animated beams, particles, grids, number animation, text reveal, and supporting micro-interaction.

### shadcn/ui
Preferred foundation for functional UI such as buttons, forms, inputs, select, dialog, sheet, tabs, accordion, dropdown, toast, and navigation primitives.

## Selection hierarchy

Functional controls: existing project component → shadcn/ui → custom implementation.

Full marketing sections: existing project section → 21st.dev → custom implementation → Aceternity when stronger visual impact is justified.

Animation/decorative interaction: CSS/native capability → React Bits → Magic UI → Aceternity for specialized high-impact effects.

Always prefer the simplest implementation that achieves the intended result.

## Component decision process

For each section: identify its business/user purpose; decide whether a library component is needed; reuse local components first; choose one source; inspect dependencies/framework assumptions; adapt it into the project's design system; remove demo content and unnecessary features; verify desktop/mobile; check accessibility/performance; confirm it belongs visually to the page.

## Never copy unchanged

Adapt third-party components where relevant: content, colors, typography, spacing, radius, borders, shadows, iconography, container width, motion timing, responsive behavior, accessibility, and theme handling. Never leave demo branding, placeholder copy, arbitrary gradients, or default library styling.

## Dependency discipline

Before adding a package, check whether an equivalent already exists and whether CSS can solve the problem. Avoid multiple animation libraries for trivial effects, package duplication, or rewriting package configuration merely to accommodate decoration. Preserve the project's package manager.

## Design intensity mapping

SUBTLE: prefer existing UI, shadcn, and 21st.dev; React Bits only lightly; Aceternity/Magic UI rarely.

MODERN: favor 21st.dev + React Bits + shadcn with selective Aceternity/Magic UI.

WOW: all approved sources are available, but each effect still needs a clear visual job and heavy effects should not stack in one viewport.

## Source usage principle

Search libraries because a design need exists, not because a component looks impressive. If no approved component fits cleanly, build the section custom. A simple custom solution is preferable to a mismatched imported component.
