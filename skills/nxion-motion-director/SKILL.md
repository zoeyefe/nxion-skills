---
name: nxion-motion-director
description: Motion design and scroll choreography for premium web experiences. Use when a project needs GSAP, ScrollTrigger, smooth scrolling, pinned storytelling, kinetic typography, section transitions, parallax, timeline choreography, or motion-system review.
---

# NXION Motion Director

Design motion as a system. Animation must explain hierarchy, causality, state, or spatial relationships.

## Preferred toolkit

Use the smallest appropriate stack:
- CSS transitions/animations for simple UI motion
- GSAP for complex timelines
- ScrollTrigger for scroll-linked choreography
- Lenis only when smooth scrolling materially improves the experience
- native View Transitions where appropriate
- FLIP techniques for spatial continuity

Do not add multiple animation libraries for overlapping responsibilities.

## Motion language

Define:
- entrance behavior
- exit behavior
- duration scale
- easing family
- stagger rhythm
- scroll relationship
- hover/tap feedback
- section transition language

Keep repeated motion behavior consistent across the site.

## Scroll choreography

For immersive pages, map the experience into scroll chapters before coding.

Possible techniques:
- scrubbed timelines
- pinned sections
- camera/object synchronization
- masked reveals
- kinetic typography
- horizontal narrative tracks
- parallax depth
- velocity-responsive motion
- progress-based transforms

Do not use pinning simply because it looks premium. Pin only when the content benefits from temporal sequencing.

## Timing

Favor crisp, intentional movement.
- micro feedback: fast
- content transitions: moderate
- cinematic transitions: slower only when justified

Avoid long animations that delay access to content.

## Text motion

Text is content first.

Good:
- line/word reveal supporting hierarchy
- controlled type transitions
- emphasis tied to narrative state

Bad:
- every heading splitting into characters
- continuous distortion
- unreadable kinetic type
- animation that prevents selection or accessibility

## Smooth scrolling

If Lenis or similar is used:
- preserve expected navigation behavior
- ensure anchor links work
- synchronize with ScrollTrigger correctly
- avoid breaking keyboard input, forms, dialogs, and accessibility
- disable or simplify when reduced motion is requested

Never create hostile scroll hijacking.

## Reduced motion

Respect `prefers-reduced-motion`.

Reduced mode should:
- remove large camera moves
- remove aggressive parallax
- avoid scrubbed text that impairs reading
- replace cinematic transitions with direct state changes
- preserve all content and functionality

## Mobile

Mobile motion should be intentionally simplified.
- reduce particle counts
- reduce parallax amplitude
- avoid long pinned sequences when viewport height is unstable
- account for browser chrome changes
- prioritize touch responsiveness and readability

## Performance

Prefer transforms and opacity.
Avoid frequent layout reads/writes.
Batch DOM work.
Do not animate expensive properties when avoidable.
Use will-change sparingly.
Clean up observers, timelines, and listeners.

## Final motion review

Check:
- Does motion communicate something?
- Does the page remain understandable with animation disabled?
- Are there competing animations in the same viewport?
- Is scroll input still responsive?
- Does mobile remain stable?
- Is the CTA ever delayed or obscured by choreography?

If motion is merely ornamental noise, remove it.
