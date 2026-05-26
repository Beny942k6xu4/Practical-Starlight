# Logic Flow Index — Practical-Starlight

## Module Files

- **Base.md**
  - Local dev loop and standard iteration cycle
  - Keywords: dev, build, preview

- **Deploy_flow.md**
  - End-to-end from `git push` to live URL
  - Keywords: deploy, ci, github actions, pages

- **Authoring_flow.md**
  - Adding/restructuring docs pages and matching sidebar entries (decision tree level)
  - Keywords: new doc, content, sidebar, frontmatter

- **Note_lifecycle.md** ⭐
  - **Load whenever promoting / refactoring / marking a note's status**
  - State machine: draft → review → stable; promotion mechanics; sidebar.order conventions
  - Keywords: status, draft, review, stable, promote, refactor, lifecycle

## Usage Guidelines
- Load **Base.md** before any build/dev task.
- Load **Deploy_flow.md** for CI troubleshooting or release planning.
- Load **Authoring_flow.md** for the high-level decision tree (where does this page belong?).
- Load **Note_lifecycle.md** for state transitions (is this ready to promote? how do I refactor cleanly?).
