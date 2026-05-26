# GitHub Actions Workflow — Practical-Starlight

## File
`.github/workflows/deploy.yml`. Same structure as Collections: `build` then `deploy` to `github-pages`.

## Required GitHub Settings (one-time)
1. **Settings → Pages → Source = `GitHub Actions`** — without this, deploy fails with `Get Pages site failed`.
2. **Settings → Actions → General → Workflow permissions = `Read and write`**.
3. **Settings → Actions → General → Actions permissions = `Allow all actions and reusable workflows`**.

## Critical: pnpm 11 Engine Conflict
`pnpm/action-setup@v4` runs on the runner's **Node 20** runtime, regardless of `setup-node` PATH. pnpm 11 needs Node ≥22.13, so the default install fails:
```
ERR_PNPM_UNSUPPORTED_ENGINE  Expected version: >=22.13  Got: v20.20.2
```
**Fix**: `standalone: true` downloads the prebuilt binary, bypassing `npm install`:
```yaml
- uses: pnpm/action-setup@v4
  with:
    version: 11.0.8
    standalone: true
```

## Step Order
```yaml
- actions/checkout@v4
- actions/setup-node@v4 (node 22, no cache)
- pnpm/action-setup@v4 (standalone: true)
- echo pnpm store path → $GITHUB_ENV
- actions/cache@v4 (pnpm store)
- pnpm install --frozen-lockfile
- pnpm build
- actions/upload-pages-artifact@v3
```
Then `deploy` job uses `actions/deploy-pages@v4`.

## Diagnosing Failures (cheat sheet)
| Symptom | Fix |
|---|---|
| `Get Pages site failed` | Pages Source not set to GitHub Actions |
| `Resource not accessible by integration` | Workflow permissions not Read+Write |
| `ERR_PNPM_UNSUPPORTED_ENGINE` | Missing `standalone: true` on pnpm setup |
| `ERR_PNPM_IGNORED_BUILDS` | `pnpm-workspace.yaml` not committed |
| `Lockfile out of date` | Re-run `pnpm install` locally, commit `pnpm-lock.yaml` |
| Sidebar link 404 in build | A `sidebar` entry in `astro.config.mjs` points to a non-existent page |

## Do NOT
- Don't add `cache: pnpm` to `setup-node` when pnpm isn't on PATH yet.
- Don't downgrade pnpm to 10.x to "fix" the engine issue — break parity with local dev.
- Don't `git push --force` against `main` once deploy is wired up — it will trigger a redeploy that may overwrite a known-good URL while the new build runs.
