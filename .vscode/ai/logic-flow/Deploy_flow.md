# Deploy Flow — Practical-Starlight

## Full Pipeline
```
git push origin main
      │
      ▼
GitHub Actions: deploy.yml triggers
      │
      ├─ build job
      │    1. checkout
      │    2. setup-node 22
      │    3. pnpm/action-setup (standalone)
      │    4. cache pnpm store
      │    5. pnpm install --frozen-lockfile
      │    6. pnpm build
      │    7. upload-pages-artifact (dist/)
      │
      ▼
      ├─ deploy job (needs: build)
      │    1. actions/deploy-pages@v4
      │    2. publishes to environment "github-pages"
      │
      ▼
https://beny942k6xu4.github.io/Practical-Starlight/
```

## Prerequisites (one-time per repo)
See `coding/Workflow.md`. Same checklist as Collections — both projects have separate repos so settings must be applied to each.

## First-Time Setup (if repo not pushed yet)
```powershell
cd C:\project\server\sites\Practical-Starlight
git init
git branch -M main
git add .
git commit -m "chore: initial scaffold + ci"
git remote add origin git@github.com:Beny942k6xu4/Practical-Starlight.git
git push -u origin main
```
Then go set the three GitHub UI settings before the first push triggers CI.

## Verification Checklist After Deploy
- [ ] Actions run shows both `build` and `deploy` green
- [ ] `deploy` job output prints the URL
- [ ] Home page loads and Starlight chrome (top bar, sidebar, search) renders
- [ ] Every sidebar link works (404s here mean broken sidebar config)

## Rollback
Settings → Pages → Deployment history → "Restore" on previous deploy. Or `git revert` and let CI redeploy.
