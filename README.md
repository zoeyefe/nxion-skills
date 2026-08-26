# NXION Skills

Reusable Agent Skills for NXION website design and frontend implementation.

## Included skills

### `nxion-web-design`
Design direction, brand fit, typography, spacing, responsive behavior, motion, conversion hierarchy, and anti-template quality.

### `nxion-component-sources`
Component selection rules for 21st.dev, React Bits, Aceternity UI, Magic UI, and shadcn/ui.

### `nxion-project-builder`
End-to-end website orchestrator. Use this for full client projects. It applies the design and component rules while inspecting, implementing, and reviewing the project.

## Install

Install globally to all detected/supported agents:

```bash
npx skills add zoeyefe/nxion-skills --all -g -y
```

Codex + Claude Code only:

```bash
npx skills add zoeyefe/nxion-skills -g -a codex -a claude-code -s '*' -y
```

Project-local installation (run inside a project and omit `-g`):

```bash
npx skills add zoeyefe/nxion-skills -a codex -a claude-code -s '*' -y
```

See available skills before installing:

```bash
npx skills add zoeyefe/nxion-skills --list
```

Update installed skills:

```bash
npx skills update
```

## Recommended usage

For a complete website:

```text
Use nxion-project-builder. Redesign this project into a premium, production-ready website. Preserve working functionality and existing brand assets.
```

For a design-only task:

```text
Use nxion-web-design to define and implement the visual direction for this page.
```

For component selection:

```text
Use nxion-component-sources and choose the most appropriate component approach for this section.
```

## Repository structure

```text
nxion-skills/
└── skills/
    ├── nxion-web-design/
    │   └── SKILL.md
    ├── nxion-component-sources/
    │   └── SKILL.md
    └── nxion-project-builder/
        └── SKILL.md
```

## Notes

- Keep `skills/` as the single source of truth.
- Do not maintain separate Claude/Codex copies manually.
- Re-run the install/update command when this repository changes.
- Review third-party component licenses and source code before using them in commercial client work.
