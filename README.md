# NXION Skills

A reusable creative-development skill system for Codex, Claude Code, Cursor, and other Agent Skills-compatible coding agents.

## Skills

### `nxion-project-builder`
Main orchestrator for complete client websites and redesigns.

### `nxion-creative-director`
Generates client-specific concepts, visual metaphors, narratives, hero ideas, and experience directions before implementation.

### `nxion-web-design`
Art direction, typography, layout, color, responsive design, conversion hierarchy, and anti-template rules.

### `nxion-component-sources`
Intelligent component selection from 21st.dev, React Bits, Aceternity UI, Magic UI, and shadcn/ui.

### `nxion-motion-director`
GSAP/ScrollTrigger, smooth scrolling, kinetic typography, pinned storytelling, timeline choreography, and reduced-motion strategy.

### `nxion-webgpu-3d`
WebGPU-first 3D using Three.js/R3F/TSL with WebGL and lightweight fallbacks, GPU compute/particles, optimized GLTF assets, and device-aware performance tiers.

### `nxion-awwwards-reviewer`
Strict final quality gate for originality, art direction, motion, 3D, UX, accessibility, performance, mobile, and conversion clarity.

## Pipeline

```text
nxion-project-builder
        |
        +-- nxion-creative-director
        +-- nxion-web-design
        +-- nxion-component-sources
        +-- nxion-motion-director
        +-- nxion-webgpu-3d
        +-- nxion-awwwards-reviewer
```

The system is concept-driven, not component-driven. Motion and 3D are optional tools, not mandatory decoration.

## Install globally

```bash
npx skills add zoeyefe/nxion-skills --all -g -y
```

## Codex + Claude Code only

```bash
npx skills add zoeyefe/nxion-skills -g -a codex -a claude-code -s '*' -y
```

## Project-local install

Run inside the project and omit `-g`:

```bash
npx skills add zoeyefe/nxion-skills -a codex -a claude-code -s '*' -y
```

## Update

```bash
npx skills update
```

## Recommended prompts

Complete premium redesign:

```text
Use nxion-project-builder. Redesign this project into a distinctive, production-ready premium website. Start from a client-specific creative concept, preserve working functionality, and use motion/3D only where they strengthen the concept.
```

Experimental / showcase build:

```text
Use nxion-project-builder and aim for showcase-ready creative quality. Develop a strong concept first, create intentional scroll choreography, use WebGPU-first 3D only when meaningful, provide graceful fallbacks, and run nxion-awwwards-reviewer before finishing.
```

Concept exploration only:

```text
Use nxion-creative-director. Give me three materially different web experience concepts for this brand before any coding.
```

## Approved component ecosystem

- 21st.dev
- React Bits
- Aceternity UI
- Magic UI
- shadcn/ui

## 3D / motion ecosystem

Typical tools include:
- Three.js / WebGPURenderer
- React Three Fiber
- Drei
- TSL / WGSL where justified
- GLTF / GLB
- Draco / Meshopt / KTX2
- GSAP
- ScrollTrigger
- Lenis when useful

Exact dependencies should be chosen per project rather than installed blindly.

## Principles

- Brand-specific concept before effects
- WebGPU as progressive enhancement
- WebGL / 2D / video fallback where needed
- Mobile treated as a separate composition
- `prefers-reduced-motion` respected
- Real business content remains accessible outside canvas
- No component-library showcase aesthetic
- No generic AI landing-page clichés
- Performance and accessibility are quality gates, not afterthoughts

## Version

Current major version: **2.0.0**
