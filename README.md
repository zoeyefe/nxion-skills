# NXION Skills V3 — Divergence First

A reusable creative-development system for Codex, Claude Code, Cursor, and other Agent Skills-compatible coding agents.

V3 changes the operating model: **do not start from a preferred NXION look. Start by proving how this project will differ from generic AI sites, component-library demos, and previous NXION builds.**

## Core rule

Every project must establish a **Divergence Contract** before implementation.

The contract defines a client-specific design DNA across independent axes such as:
- hero topology
- information architecture
- spatial grammar
- typography regime
- color/surface physics
- image/media treatment
- navigation model
- section rhythm
- interaction grammar
- motion behavior
- 3D/GPU role
- conversion pattern

A project is not considered designed merely because its colors, copy, or hero image changed.

## Skills

### `nxion-project-builder`
Main V3 orchestrator. Runs discovery → divergence → concept → design → components → motion/3D → review.

### `nxion-divergence-engine`
New mandatory anti-repetition gate. Creates the Divergence Contract, detects template fingerprints, bans default patterns, and forces material structural difference.

### `nxion-creative-director`
Builds brand-rooted creative concepts inside the selected divergence space.

### `nxion-web-design`
Translates the design DNA into typography, layout, surfaces, responsive composition, conversion hierarchy, and anti-template rules.

### `nxion-component-sources`
Selects components only after composition is defined. Libraries are implementation material, never the source of the page structure.

### `nxion-motion-director`
Defines project-specific motion grammar, scroll choreography, and reduced-motion behavior.

### `nxion-webgpu-3d`
WebGPU-first 3D/GPU engineering with WebGL/2D fallbacks when 3D materially strengthens the concept.

### `nxion-awwwards-reviewer`
Final quality gate with a V3 divergence score and template-fingerprint rejection.

## V3 pipeline

```text
nxion-project-builder
        |
        +-- nxion-divergence-engine   <-- mandatory first creative gate
        +-- nxion-creative-director
        +-- nxion-web-design
        +-- nxion-component-sources
        +-- nxion-motion-director
        +-- nxion-webgpu-3d
        +-- nxion-awwwards-reviewer
```

## Divergence-first operating principles

- Never pick a component before defining the section's purpose and composition.
- Never reuse the same hero topology by habit.
- Never force the standard hero → logos → cards → testimonials → FAQ sequence.
- Do not solve originality with gradients, glow, glass, bento, blobs, or 3D alone.
- Distinctiveness must exist in structure even with animations disabled.
- At least five design-DNA axes must be intentionally decided for the client.
- At least three structural decisions must differ from the obvious/default landing-page solution.
- One signature motif or interaction may repeat as a language; unrelated effects may not.
- Mobile is recomposed, not shrunk.
- Advanced motion and WebGPU are optional, not prestige badges.
- Real business content must remain legible and conversion-focused.

## Copy rule — no AI voice

NXION sites must not ship generic AI-written marketing language.

Avoid phrases such as:
- “Transform your business”
- “Elevate your experience”
- “Innovative solutions tailored to you”
- “Where quality meets innovation”
- “Unlock the power of…”
- empty superlatives with no evidence

Prefer concrete, company-specific language: what they do, where they do it, what equipment/process they use, what problems they solve, proof, response time, service area, warranty/certification, or measurable capability.

## Approved component ecosystem

- 21st.dev
- React Bits
- Aceternity UI
- Magic UI
- shadcn/ui

The library source must not be recognizable in the final composition.

## Install globally

```bash
npx skills add zoeyefe/nxion-skills --all -g -y
```

## Codex + Claude Code only

```bash
npx skills add zoeyefe/nxion-skills -g -a codex -a claude-code -s '*' -y
```

## Project-local install

```bash
npx skills add zoeyefe/nxion-skills -a codex -a claude-code -s '*' -y
```

## Update

```bash
npx skills update
```

## Recommended V3 prompt

```text
Use nxion-project-builder with the NXION V3 divergence-first workflow. Do not reuse your default landing-page composition. First build a Divergence Contract for this exact business, explicitly ban the obvious/template solution, then implement a production-ready site whose structure, typography, media treatment, interaction language, and section rhythm are client-specific. Do not use generic AI marketing copy. Run nxion-awwwards-reviewer before finishing.
```

## Version

Current major version: **3.0.0**
