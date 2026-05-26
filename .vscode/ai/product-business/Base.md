# Base — Product & Scope

## Purpose
A long-term operational knowledge base, polished and presentable. Doubles as the **canonical source of truth** across this two-project setup. Audience: maintainer-as-future-reader, and anyone the maintainer shares the URL with.

## Two-Project Setup
| Project | Role | Stack | Notes |
|---|---|---|---|
| **Practical-Starlight** (this repo) | **Canonical / source of truth** | Astro + Starlight | Full feature docs UI; richer sidebar; what gets shared publicly |
| **Practical-Collections** | Study mirror | Astro + Content Collections | Lean DIY shell; same knowledge model; experimentation playground |

Both deploy independently to GitHub Pages from separate repos.

## Source-of-Truth Rule
- New canonical content lands **here first**.
- If a topic exists in both projects and they disagree → **this project wins**.
- Schema/layout experiments may originate in Collections and back-port here only if proven valuable.

## What This Project IS
- The "published" face of the knowledge base
- Feature-rich docs UX (search, ToC, dark mode, mobile-friendly via Starlight)
- The IA reference (the sidebar **is** the table of contents of the knowledge)

## What This Project is NOT
- Not a blog or chronological journal
- Not a wiki for ephemeral notes (those stay in Collections or `notes/`)
- Not auto-synced from anywhere
