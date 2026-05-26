# AI Agent Documentation Structure — Practical-Starlight

## Primary Use Case
**This is the user's main long-term note workflow.** Most sessions will be "write a new note" or "promote an existing note", not "ship a new feature". When in doubt about which modules to load, load the writing-focused ones:

- `coding/Note_templates.md` — copy-paste templates for every page type
- `coding/Writing_style.md` — tone, structure, formatting rules
- `logic-flow/Note_lifecycle.md` — draft → review → stable promotion mechanics
- `product-business/Knowledge_model.md` — the 5-layer model that drives placement

## Purpose
Hierarchical context system. Load only modules relevant to the current task to avoid context pollution. This project is an **Astro + Starlight** documentation site deployed to GitHub Pages.

## Project At-a-Glance
- **Stack**: Astro 6.3.7 + `@astrojs/starlight` 0.39.2
- **Package manager**: pnpm 11.0.8 (Node ≥22 required)
- **Hosting**: GitHub Pages via Actions, base path `/Practical-Starlight/`
- **Repo**: `git@github.com:Beny942k6xu4/Practical-Starlight.git` (⚠️ may still need `git init` + remote setup if not pushed yet)
- **Role**: **Source of truth / canonical docs**. The sibling `Practical-Collections` project is a study mirror.

## How to Use

### For New Development Tasks
1. Read this `AI_READ.md` first.
2. Decide which contexts to load:
   - **coding/** — almost always; at minimum read `Base.md`
   - **logic-flow/** — when touching build, deploy, sidebar config, or content authoring
   - **product-business/** — when changing the knowledge model or content scope
3. Open the relevant `AI_context.md` for module-level navigation.
4. Load only the modules you need.

### Context Loading Strategy
- **Do NOT load everything.**
- **Missing context is acceptable** — code patterns in `src/` are often enough.

## Special Syntax Triggers
- **%PLAN%** → `docs/plans/`
- **%TECH%** → `docs/tech/`
- **%ISSUE%** → `notes/issues/`
- **%LEARN%** → `notes/learns/`

## Documentation Map

### Core Context (load on-demand)
- `coding/AI_context.md`
- `logic-flow/AI_context.md`
- `product-business/AI_context.md`

### Generated Docs (user-triggered)
- `docs/plans/`, `docs/tech/`, `notes/issues/`, `notes/learns/`, `other/`

## Module Expansion Rule
When a file exceeds **45 kB**, split into a folder with same stem + `AI_context.md` index, update parent index, delete original.

## Naming Conventions
- Folders: kebab-case
- Files: PascalCase or Snake_case (`Base.md`, `Sidebar_config.md`)
- `AI_context.md`, `AI_READ.md` are fixed names
