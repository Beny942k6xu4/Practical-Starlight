# Starlight Configuration — Practical-Starlight

## Config Location
Single file: `astro.config.mjs`. The `starlight({...})` integration block holds everything UI-related.

## Key Config Sections
| Block | Purpose |
|---|---|
| `title` / `description` | Site metadata in `<head>` |
| `defaultLocale` / `locales` | Currently `zh-TW`; add more locales here |
| `social` | Footer/header icons; currently GitHub only |
| `sidebar` | **The site's IA lives here** — manually authored tree of labels and links |

## Sidebar Pattern (current)
```js
sidebar: [
  {
    label: '入口',
    items: [{ label: '首頁', link: '/' }],
  },
  {
    label: 'Domains',
    items: [
      {
        label: 'PowerShell',
        items: [
          { label: '總覽', link: '/domains/powershell/' },
          {
            label: 'Rename-Item',
            items: [
              { label: '主題總覽', link: '/domains/powershell/rename-item/' },
              { label: '-Path',     link: '/domains/powershell/rename-item/path/' },
            ],
          },
        ],
      },
    ],
  },
  {
    label: '系統說明',
    items: [
      { label: '知識組織原則', link: '/meta/principles/' },
    ],
  },
],
```

## Sidebar Reflects the Canonical Knowledge Model
Current sidebar is fully aligned with the five-layer model:
```
Server (domain) → PowerShell (subdomain) → basic-learn (topic) → rename (skill) → Path (concept)
```
When adding a new concept page, **mirror its hierarchical position in the sidebar tree**. Don't flatten deep entries into shallow lists — the nesting IS the IA.

## Adding a New Doc Page
1. Create file under `src/content/docs/`, mirroring desired URL path. Example URL `/domains/server/powershell/basic-learn/rename/path/` → file `src/content/docs/domains/server/powershell/basic-learn/rename/path.md`.
2. Add Starlight frontmatter:
   ```yaml
   ---
   title: 'Rename-Item -Path'
   description: 'Renaming with explicit -Path parameter'
   ---
   ```
3. Add a matching entry in `sidebar` config or rely on autogeneration if you switch to `{ autogenerate: { directory: '...' } }`.
4. Run `pnpm build` to validate.

## Autogenerate vs Manual Sidebar
- Manual (current): explicit ordering and labels, but every new page needs a manual entry.
- Autogenerate: `{ label: 'X', autogenerate: { directory: 'domains/server' } }` — pulls from folder structure automatically.
- Decision: keep **manual** for now to control wording and ordering precisely. Switch to autogenerate per-section only if scale demands it.

## Theming
Starlight default theme is used as-is. Customisations would go in `src/styles/` and registered via `customCss` in the config block.
