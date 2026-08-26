---
name: nxion-webgpu-3d
description: WebGPU-first 3D and GPU visual engineering for premium websites. Use when a project needs Three.js WebGPURenderer, React Three Fiber, TSL/WGSL, GPU particles, compute shaders, GLTF scenes, procedural visuals, post-processing, Gaussian splats, or scroll-linked 3D with graceful WebGL/2D fallbacks.
---

# NXION WebGPU 3D

Build 3D only when it strengthens the concept, product understanding, or emotional impact.

## Rendering strategy

Use progressive enhancement:

1. WebGPU path when supported and justified
2. WebGL-compatible path or simpler renderer
3. lightweight 2D, image, or video fallback

Never make core business content depend on advanced GPU support.

## Preferred ecosystem

Consider:
- Three.js
- Three.js WebGPURenderer
- TSL / node materials
- React Three Fiber
- Drei
- GLTF / GLB
- Draco compression
- Meshopt
- KTX2/Basis texture compression
- instancing
- GPU particles
- compute shaders
- post-processing
- custom WGSL only when TSL/node systems are insufficient

Preserve the existing stack when possible.

## WebGPU philosophy

WebGPU is not a badge.

Use it when it provides a meaningful advantage:
- high particle counts
- compute-driven simulation
- procedural fields
- advanced material systems
- large instanced scenes
- GPU-based transformations
- richer post effects with acceptable cost

For a simple rotating product model, a simpler path may be better.

## Scene design

Before implementation define:
- narrative role of the scene
- camera states
- object states
- scroll/input mapping
- lighting approach
- material language
- fallback visual
- performance tiers

Avoid free-floating 3D objects with no relationship to the layout.

## Scroll-linked 3D

Map scroll progress to semantic scene states, not arbitrary rotation.

Example:
- establish object
- reveal structure
- isolate a feature
- transform/deconstruct
- resolve/reassemble
- transition into CTA

Keep camera and DOM storytelling synchronized.

## Asset discipline

Optimize 3D assets:
- remove hidden geometry
- reduce polygon count where invisible
- compress geometry
- compress textures
- avoid oversized maps
- use correct texture color spaces
- reuse materials
- merge or instance repeated meshes
- preload only critical assets

Avoid shipping source-quality Blender assets directly to the browser.

## Performance tiers

Design at least these tiers for ambitious scenes:

### ULTRA
WebGPU, full scene, richer compute/post effects.

### BALANCED
WebGPU or WebGL, lower particle density, reduced post-processing, lower-resolution assets where needed.

### SAFE
Static imagery, lightweight video, simplified canvas, or no 3D.

Select a tier using capability and performance signals rather than user-agent guessing alone.

## Mobile strategy

Do not assume desktop scene settings work on phones.

On mobile:
- simplify geometry
- reduce pixel ratio
- reduce particles
- simplify shadows
- reduce post-processing
- pause when offscreen
- consider replacing the full scene with a prerendered fallback

## Loading

Do not block the whole page on a heavy 3D scene.

Provide:
- immediate HTML content
- graceful scene loading
- visually stable placeholder
- progressive asset loading where appropriate

## Accessibility

3D is supplemental unless the product itself requires it.

Ensure:
- content exists in accessible DOM form
- reduced-motion path is usable
- keyboard users are not trapped
- contrast/readability is not dependent on the canvas

## Reliability

Handle:
- WebGPU unavailable
- adapter/device creation failure
- context/device loss
- asset load failure
- reduced-motion preference
- low-memory/low-power conditions

A GPU failure must not produce a blank page.

## Final 3D review

Ask:
- Would the concept lose meaning if the 3D were removed?
- Is that loss worth the implementation cost?
- Does the 3D help the visitor understand or feel something?
- Is the fallback still premium?
- Does the scene meet the performance budget?
- Is WebGPU being used for a real technical reason?

If not, simplify.
