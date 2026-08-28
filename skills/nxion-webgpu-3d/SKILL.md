---
name: nxion-webgpu-3d
description: NXION V3 WebGPU-first 3D/GPU engineering for premium websites. Use only when the Divergence Contract gives 3D a semantic role; build explanatory, product, simulation or narrative GPU experiences with WebGL/2D fallbacks and reject the repeated generic floating-3D-object hero pattern.
---

# NXION WebGPU 3D V3

3D must emerge from the concept, not from a desire to signal “premium.”

## V3 anti-pattern

Do not default to a dark hero with a shiny object floating/rotating in the center.

If the 3D can be swapped for an unrelated chrome orb without changing the meaning, it has failed.

## Rendering strategy

Progressive enhancement:
1. WebGPU when supported and technically justified
2. WebGL-compatible/simpler path
3. lightweight 2D/image/video/no-canvas fallback

Core business content and conversion must remain available without GPU support.

## Valid semantic roles

Prefer 3D for:
- product inspection
- exploded assembly/process explanation
- spatial/architectural understanding
- material/field simulation
- machinery/system relationships
- meaningful data or particle simulation
- narrative transformation rooted in the business

Atmospheric 3D is allowed only when it strongly supports the art direction and performance budget.

## Ecosystem

Consider Three.js/WebGPURenderer, R3F, Drei, TSL/node materials, GLTF/GLB, Draco, Meshopt, KTX2/Basis, instancing, GPU particles/compute, post-processing and WGSL only when justified.

Preserve the existing stack when practical.

## Scene contract

Before implementation define narrative role, camera/object states, scroll/input mapping, material/lighting language, fallback visual and performance tiers.

Synchronize DOM and scene storytelling. Map scroll to semantic states, not arbitrary rotation.

## Asset/performance discipline

Optimize geometry/textures/materials, use instancing/merging, preload only critical assets, reduce pixel ratio/particles/shadows/post on mobile, pause offscreen work and never ship source-quality assets blindly.

Use capability/performance signals for ULTRA / BALANCED / SAFE tiers.

## Reliability

Handle unsupported WebGPU, adapter/device failure, context/device loss, asset failure, reduced motion and low-power conditions without blanking the page.

## Final divergence check

Ask:
- Is this 3D uniquely connected to the client/product/process?
- Would a generic floating object accomplish the same thing?
- Does it improve understanding or emotional impact enough to justify cost?
- Is the fallback still premium and coherent?

If not, remove or simplify it.
