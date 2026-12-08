# Coach Tommy — Repository Guide

Central hub for **Coach Tommy Random**'s brand canon, shared styling, artwork archive, and public GitHub Pages landing page.

## Key Files

- **[`PERSONA.md`](PERSONA.md)** — Canonical character sheet (appearance, wedding-suit outfit, props, art style, and voice).
- **[`STYLE.md`](STYLE.md)** — Shared CSS tokens and image sizing/naming standards.
- **[`.agents/skills/coach-tommy-brand/SKILL.md`](.agents/skills/coach-tommy-brand/SKILL.md)** — Repo-local skill for generating new Tommy images and matching copy.
- **[`prompts/`](prompts/)** — Reusable base image prompt template and per-repo prompt logs.
- **[`gallery/originals/`](gallery/originals/)** — Master high-resolution artwork across all Tommy repos.
- **[`site/`](site/)** — Static landing page published to GitHub Pages (`actions/upload-pages-artifact` deploys `site/` only).

## Working Rules

- Keep `PERSONA.md` as the single source of truth for Tommy's appearance and voice; do not duplicate character descriptions inside `SKILL.md`.
- Never use spaces in filenames or folders (kebab-case only).
- Never mention third-party individuals or clinics in public Tommy copy or prompts.
- When updating `site/` or `assets/`, keep `site/index.html` self-contained via relative `assets/...` paths.
