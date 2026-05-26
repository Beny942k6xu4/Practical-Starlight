# Base Flow — Local Development

## Daily Loop
```
edit src/content/docs/**.md       ← write content
      │
      ▼
(if added new page) edit sidebar in astro.config.mjs
      │
      ▼
pnpm dev                          ← hot reload at http://localhost:4321/Practical-Starlight/
      │
      ▼
pnpm build                        ← validates sidebar links & content
      │
      ▼
git add . && git commit && git push
      │
      ▼
(CI takes over → see Deploy_flow.md)
```

## When `pnpm build` Fails
1. **Sidebar entry without page** → "Could not resolve link" → either create the page or remove the sidebar entry.
2. **`ERR_PNPM_IGNORED_BUILDS`** → re-check `pnpm-workspace.yaml`.
3. **MDX parse errors** → usually a component import line missing semicolon or wrong path.

## When Dev Server Hangs on Windows
Kill terminal, delete `node_modules/.vite`, restart `pnpm dev`. Astro re-optimization can stall after schema or config edits.
