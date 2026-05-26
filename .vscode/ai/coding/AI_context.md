# Coding Guidelines Index — Practical-Starlight

This project's **primary use case is writing notes**. The most-loaded modules will be `Note_templates.md` and `Writing_style.md`.

## Module Files

- **Base.md**
  - **Always read for any task**
  - Project layout, pinned versions, pnpm 11 quirk, base path, env requirements
  - Keywords: setup, install, build, structure, conventions, pnpm, node

- **Note_templates.md** ⭐
  - **Load whenever creating a new page** (concept / skill / topic / subdomain / domain)
  - Copy-paste templates for every level of the hierarchy plus full frontmatter reference
  - Keywords: template, new note, frontmatter, concept page, skill landing, topic landing

- **Writing_style.md** ⭐
  - **Load whenever writing or revising content**
  - Tone, structure, terminology, when to use MDX components, what to avoid
  - Keywords: style, voice, tone, formatting, mdx components, conventions

- **Starlight_config.md**
  - Applicable: editing `astro.config.mjs`, sidebar entries, theme, locales, social links
  - Keywords: starlight, sidebar, navigation, theme, integration, locale

- **Content_authoring.md**
  - Applicable: high-level authoring workflow, where files live, MDX vs MD decision
  - Keywords: docs, markdown, frontmatter, page, content, mdx

- **Workflow.md**
  - Applicable: editing `.github/workflows/deploy.yml`, CI debugging
  - Keywords: github actions, deploy, pnpm action-setup, standalone, pages

## Usage Guidelines
- **`Base.md`** is mandatory for any code change.
- **`Note_templates.md`** + **`Writing_style.md`** are the daily-driver pair for note writing.
- **`Starlight_config.md`** for sidebar/theme/navigation changes.
- **`Content_authoring.md`** for the meta-level authoring workflow (when to use MDX, where files live).
- **`Workflow.md`** only for CI/CD changes.
