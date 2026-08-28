---
name: nxion-motion-director
description: NXION V3 motion design and scroll choreography for premium web experiences. Use after the Divergence Contract when motion is justified; create a project-specific motion grammar rather than reusing the same reveal, parallax, pinning and kinetic-type recipes across client sites.
---

# NXION Motion Director V3

Motion is a design language, not a quality badge.

Read the Divergence Contract first. The motion grammar must support the selected spatial/interaction concept and should differ when the underlying concept differs.

## Choose a motion grammar

Define one dominant character such as:
- near-static/direct
- mechanical/precise
- editorial wipe/reveal
- elastic/tactile
- cinematic/spatial
- data/trace based
- object/state transformation

Do not automatically combine fade-up + stagger + parallax + smooth scroll on every site.

## Preferred toolkit

Use the smallest appropriate stack:
- CSS transitions/animations for simple UI motion
- GSAP for complex timelines
- ScrollTrigger for justified scroll-linked choreography
- Lenis only when it materially improves the experience
- View Transitions / FLIP where appropriate

Avoid overlapping libraries.

## Purpose test

Every animation should communicate hierarchy, causality, state, spatial relationship, feedback or narrative progression.

Remove ornamental motion that exists only to make the site feel “premium.”

## Scroll

Map immersive pages into meaningful states before coding. Pin only when temporal sequencing helps comprehension. Never create hostile scroll hijacking.

## Text

Text remains readable/selectable content. Avoid making every heading character-split or continuously distorted.

## Reduced motion

Honor `prefers-reduced-motion`; preserve all information/functionality while removing large camera moves, aggressive parallax and scrubbed reading dependencies.

## Mobile

Simplify intentionally: less pinning, lower particle/parallax intensity, stable viewport behavior, responsive touch feedback and no delayed CTA access.

## Performance

Prefer transforms/opacity, avoid layout thrashing, clean observers/timelines/listeners, pause offscreen work and use `will-change` sparingly.

## Divergence check

Before finishing ask: if the same motion recipe could be pasted unchanged onto the last five client sites, redesign the motion language or simplify it.
