# Knowledge Model — 5 Layers

## Hierarchy
```
Domain  →  Subdomain  →  Topic  →  Skill  →  Concept
```
This is a **logical** hierarchy. Each page sits at one position. In Starlight, this hierarchy is expressed through the **sidebar nesting** and the **URL path**.

## Layer Definitions

| Layer | Definition | Example |
|---|---|---|
| **Domain** | A broad area of practice | `Server` |
| **Subdomain** | A major specialisation inside the domain | `PowerShell` |
| **Topic** | A coherent learning unit inside the subdomain | `basic-learn` |
| **Skill** | A discrete capability inside the topic | `rename` |
| **Concept** | A single, isolatable idea or parameter inside the skill | `Path` |

## Worked Example
`Rename-Item -Path` lives at:
- URL: `/domains/server/powershell/basic-learn/rename/path/`
- File: `src/content/docs/domains/server/powershell/basic-learn/rename/path.md`
- Sidebar location: `Domains → Server → PowerShell → basic-learn → rename → -Path`

## Placement Rules
1. URL path mirrors the hierarchy.
2. Sidebar nesting mirrors the hierarchy.
3. **Casing**: human-facing labels use community casing (`PowerShell`, `Rename-Item`). URL segments and folder names stay kebab-case lowercase.
4. Don't invent a new layer value for a single page — promote the page up one level.

## Current State
The repository has been migrated to the canonical model. All content lives under `/domains/server/powershell/...`. The first stable concept is `/domains/server/powershell/basic-learn/rename/path/`. New content should slot into this hierarchy.

## Anti-Patterns
- ❌ Sidebar entries that don't reflect the hierarchy (flat lists in deep sections)
- ❌ Inventing a new domain for a single page
- ❌ Mixing two unrelated concepts in one file
- ❌ Sidebar order that contradicts the natural learning order
