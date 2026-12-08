# Coach Tommy Random

![Coach Tommy Random welcoming visitors to his bike tooling workshop](site/assets/hub-hero.jpg)

Central brand hub, character canon, artwork archive, and GitHub Pages landing page for **Coach Tommy Random**'s bike tooling family.

**Live landing page:** <https://michal-fularz.github.io/coach-tommy/>

## What lives here

- **[`PERSONA.md`](PERSONA.md)** — Canonical character sheet, wedding-suit outfit, recurring props, art style, and dual voices.
- **[`STYLE.md`](STYLE.md)** — Shared CSS tokens, typography, and asset sizing conventions.
- **[`.agents/skills/coach-tommy-brand/SKILL.md`](.agents/skills/coach-tommy-brand/SKILL.md)** — Repo-local agent skill for generating new Tommy images and matching UI/README copy (references `PERSONA.md` and `STYLE.md` without duplicating them).
- **[`prompts/`](prompts/)** — Base prompt template and per-repo prompt logs.
- **[`gallery/originals/`](gallery/originals/)** — High-resolution master artwork across all Tommy repos.
- **[`site/`](site/)** — Static landing page published to GitHub Pages via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## Coach Tommy repositories

| Repository | Purpose | Live site |
|---|---|---|
| [`coach-tommy-verifier`](https://github.com/Michal-Fularz/coach-tommy-verifier) | Browser GPS route & corner-cut verifier | <https://michal-fularz.github.io/coach-tommy-verifier/> |
| [`tommy-garage`](https://github.com/Michal-Fularz/tommy-garage) | Offline bike fleet stats & component wear | <https://michal-fularz.github.io/tommy-garage/> |
| [`coach-tommy-tiles`](https://github.com/Michal-Fularz/coach-tommy-tiles) | Offline OSM raster tiles for the verifier | <https://michal-fularz.github.io/coach-tommy-tiles/> |
| `coach-tommy-random` *(private)* | LLM cycling/running coach & Intervals.icu telemetry | — |
