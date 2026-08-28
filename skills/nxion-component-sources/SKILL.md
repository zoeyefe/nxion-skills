---
name: nxion-component-sources
description: NXION V3 component-selection discipline for 21st.dev, React Bits, Aceternity UI, Magic UI and shadcn/ui. Use only after the Divergence Contract and section compositions exist. Components are implementation raw material and must never determine the site's information architecture, visual identity, or repeated template fingerprint.
---

# NXION Component Sources V3

**Composition before component.**

Do not browse libraries to discover what the page should look like. First decide the business/user job, information form and desired composition.

## Approved sources

### 21st.dev
Use as implementation/reference material for marketing sections after the section composition is already defined.

### React Bits
Use for targeted expressive enhancement: text, background, hover, cursor or reveal behavior. Do not let its demos define the whole page language.

### Aceternity UI
Use selectively for high-impact interactions or surfaces. Avoid recognizable copy-paste spotlight/bento/card aesthetics.

### Magic UI
Use for focused motion/visual storytelling when it fits the motion grammar.

### shadcn/ui
Preferred functional primitive base for forms, inputs, dialogs, sheets, tabs, menus, accordions and similar controls.

## Mandatory pre-import questions

For every candidate component answer:
1. What visitor/business job does this section perform?
2. What is the composition without any library component?
3. Why is importing better than building the required composition directly?
4. What library fingerprint must be removed?
5. How will it behave on mobile and reduced motion?

If question 2 has no answer, stop: the component is designing the site for you.

## Adaptation requirement

Change relevant typography, spacing, radius, border, shadow, colors, content, iconography, media ratio, motion timing, responsive behavior and internal layout.

You may deconstruct a component and keep only a primitive/effect.

Never leave demo copy, placeholder data, default gradients or recognizable demo styling.

## Repetition control

Do not use the same source/component family for every section.
Do not repeat the same card shell merely because implementation is easy.
Do not convert every piece of information into a bento tile.
Do not stack multiple “wow” components in one viewport.

## Dependency discipline

Reuse local components first. Prefer CSS/native APIs for simple behavior. Preserve the project's package manager. Avoid duplicate animation/UI libraries.

## Decision hierarchy

Functional control: existing → shadcn → custom.

Marketing composition: custom/local composition first → search 21st.dev for implementation material → selectively borrow/deconstruct from other sources.

Decorative/motion behavior: CSS/native → React Bits/Magic UI → Aceternity only when justified.

## Final test

If a knowledgeable developer can immediately name the source demo from the final section, adaptation is incomplete.
