# Coach Tommy — Visual & Asset Style Guide

Shared UI tokens, layout conventions, and asset export specs for public Coach Tommy web apps and repositories.

---

## 1. CSS Design Tokens

Derived from the Coach Tommy hub/verifier theme:

```css
:root {
  --bg: #f6f4f0;
  --card: #ffffff;
  --border: #e3ded6;
  --ink: #2b2b2b;
  --muted: #5c574f;
  --subtle: #8a8378;
  --teal: #14535c;
  --teal-dark: #0f3f46;
  --accent: #c2571f;
  --accent-hover: #a74717;
}
```

- **Typography & layout:** System sans-serif stack (`-apple-system, "Segoe UI", Roboto, sans-serif`), `15.5px/1.55` body inside a `980px` centered container, crisp uppercase `12px` section eyebrows (`letter-spacing: .09em`).
- **Cards & surfaces:** White `#ffffff` cards with `1px solid #e3ded6`, `14px` radius (`16px` on the split hero container), subtle hover lift.
- **Buttons:** Primary actions use `--accent` (`#c2571f`); secondary actions use transparent background with `--teal` text and `--border` outline.

## 2. Repository Image Standards

| Asset | Format | Dimensions | Notes |
|---|---|---|---|
| **Original master** | `.jpg` or `.webp` | Native generator size (e.g. `1344x756` or `1376x768`) | Archived in `gallery/originals/<repo>-hero.<ext>` (and optionally in the target repo's `assets/originals/`). |
| **Repo hero banner** | `.jpg` (q85) or `.webp` | `1200x675` / `1200x669` (16:9) or `1200x800` (3:2) | Placed at `<target-repo>/assets/hero.jpg` (or `<target-repo>/src/assets/` for bundled apps) and `site/assets/<repo>-hero.jpg` for the hub. |
| **Avatar / favicon** | `.jpg` | `256x256` (1:1) | Square portrait crop at `assets/icon.jpg` (or `site/assets/hub-icon.jpg` on the hub). |

## 3. Naming & Placement Conventions

- Use **kebab-case** for all files and folders (never spaces).
- Keep target repositories self-contained: copy the resized web export into `<target-repo>/assets/` rather than hotlinking across repos so offline bundles and GitHub Pages builds stay independent.
