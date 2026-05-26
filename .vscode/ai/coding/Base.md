# Base — Practical-Starlight

## Project Layout
```text
Practical-Starlight/
├── .github/workflows/deploy.yml   # Pages CI
├── .vscode/ai/                    # this AI context
├── astro.config.mjs               # site + base + Starlight config (sidebar lives here)
├── package.json                   # pinned deps
├── pnpm-workspace.yaml            # REQUIRED: pnpm 11 build-script approvals
├── .npmrc                         # save-exact=true
├── src/
│   └── content/docs/              # all docs pages live here (Starlight convention)
└── dist/                          # build output (gitignored)
```

## Pinned Versions (do NOT bump casually)
- Astro `6.3.7`, `@astrojs/starlight` `0.39.2`, `sharp` `0.34.3`
- pnpm `11.0.8`, Node `>=22.0.0` (CI uses Node 22)
- `packageManager` field in `package.json` pins pnpm

## Critical: pnpm 11 Build-Script Approval
pnpm 11 blocks postinstall scripts by default. Without approval, `pnpm install` exits 1 with:
```
ERR_PNPM_IGNORED_BUILDS  Ignored build scripts: esbuild, sharp
```

**Only working mechanism**: `pnpm-workspace.yaml` at project root:
```yaml
allowBuilds:
  esbuild: true
  sharp: true
```
`.npmrc only-built-dependencies[]` and `package.json pnpm.onlyBuiltDependencies` do NOT work in pnpm 11.

## Base Path Rule
- `astro.config.mjs` has `base: '/Practical-Starlight/'` for GitHub Pages **project site**.
- Starlight handles internal navigation, so links inside sidebar config use absolute paths like `/domains/powershell/` — Starlight prepends `base` automatically.
- `trailingSlash: 'always'`.

## Local Commands
```powershell
pnpm install                # respects pnpm-workspace.yaml
pnpm dev                    # http://localhost:4321/Practical-Starlight/
pnpm build                  # output to dist/
pnpm preview                # serve dist/ locally
```

## Source-of-Truth Rule
This project IS the canonical content. When `Practical-Collections` (the study mirror) disagrees with this project, **Starlight wins**.

## Git Initialisation (if not done yet)
```powershell
git init
git branch -M main
git add .
git commit -m "chore: initial scaffold"
git remote add origin git@github.com:Beny942k6xu4/Practical-Starlight.git
git push -u origin main
```
