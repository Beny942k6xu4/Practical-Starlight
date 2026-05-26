# Authoring Flow — Adding/Editing a Doc Page

## Decision Tree
```
Adding a new page?
    │
    ├─ Fits existing sidebar section?
    │       │
    │       ├─ YES → create page file + add one `link` entry to that section
    │       └─ NO  → create page file + add new section (or sub-section) in sidebar
    │
    └─ Editing existing page?
            │
            ├─ Content change → just edit body
            └─ URL change → move file + update sidebar entry
                           + add redirect note in PR if URL was published
```

## Step-by-Step: Brand New Doc Page
1. Decide URL based on 5-layer knowledge model. Example: `Server / PowerShell / basic-learn / rename / Path` → URL `/domains/server/powershell/basic-learn/rename/path/`.
2. Create file mirroring URL:
   ```
   src/content/docs/domains/server/powershell/basic-learn/rename/path.md
   ```
3. Add frontmatter:
   ```yaml
   ---
   title: 'Rename-Item -Path'
   description: 'Renaming with explicit -Path parameter'
   ---
   ```
4. Write body. Use `##` and lower (Starlight renders `title` as `<h1>`).
5. Edit `astro.config.mjs` sidebar to add the link in the correct nested section.
6. `pnpm dev` and verify — check the page renders AND the sidebar entry appears in the correct place.
7. `pnpm build` — must pass without "Could not resolve link" warnings.
8. Commit both content file and config change together.

## Restructuring an Existing Section
When sidebar IA changes (e.g. nesting PowerShell under Server):
1. Move files to new folder structure.
2. Update sidebar tree in `astro.config.mjs`.
3. `pnpm build` to catch every broken reference.
4. If URLs change for already-published pages, consider adding a redirects file or note in commit message.

## Mirror to Collections (optional)
Once content is stable here, you may copy the page to `Practical-Collections` and add the 5-layer frontmatter (`domain`, `subdomain`, `topic`, `skill`, `concept`). That mirror is for study, not for canonical reference.
