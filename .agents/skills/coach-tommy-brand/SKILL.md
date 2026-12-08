---
name: coach-tommy-brand
description: Use when generating new Coach Tommy Random illustrations, hero banners, avatars, or writing cheeky Coach Tommy UI/README copy and styling for any repository.
---

# Coach Tommy Brand Workflow

This skill orchestrates creating new Coach Tommy Random artwork, repo banners, and matching web copy/styling without duplicating the canonical lore.

## Authoritative References (Read First)

Before writing a prompt or copy, read:
1. **[`PERSONA.md`](../../../PERSONA.md)** — character canon, wedding-suit outfit, props, art style, and public tooling voice.
2. **[`STYLE.md`](../../../STYLE.md)** — CSS tokens, export dimensions, and target-repo asset conventions.
3. **[`prompts/base-template.md`](../../../prompts/base-template.md)** — modular image prompt template.

## Workflow: Generating a New Repo Hero or Icon

1. **Pick the visual pun:** Map the target repo's technical purpose to a literal, humorous workshop or room task Tommy can perform in his formal wedding attire (e.g., *route verifier* → inspecting a map with a magnifying glass; *map tiles* → tiling a half-finished room with OSM map squares).
2. **Compose the prompt:** Fill in `prompts/base-template.md` using the traits and props defined in `PERSONA.md`. Keep **zero text, labels, logos, or watermarks** inside the artwork.
3. **Invoke `image-generator`:** Always pass the canonical reference images from `site/assets/` (`hub-hero.jpg`, `hub-icon.jpg`, `verifier-hero.jpg`, `garage-wedding.webp`, `tiles-hero.jpg`) so character face, suit pattern, cycling cap, and ink-grain texture stay consistent.
4. **Inspect the result:** View the generated image with `read_file`. Check:
   - Outfit fidelity (burgundy damask suit, orange carnation, mustard tie, teal/cream cycling cap).
   - Clean anatomy (hands/fingers, tools, bicycle geometry).
   - No garbled text or logos.
   - Regenerate or refine if any anchor detail drifted.
5. **Archive & export:**
   - Save the unresized master to `gallery/originals/<repo-slug>-hero.<ext>` and record the final prompt in `prompts/<repo-slug>.md`.
   - Export a `1200px`-wide web version (`sips -s format jpeg -s formatOptions 85 --resampleWidth 1200 ...` or `.webp`) into `site/assets/<repo-slug>-hero.jpg` if adding it to the hub showcase, and copy it into `<target-repo>/assets/hero.jpg` (respecting the target repo's layout).
6. **Update the hub (optional):** If the repo is a public Coach Tommy tool, add its card and artwork entry to `site/index.html` using the tokens in `STYLE.md`, then verify visually in a browser.

## Workflow: Writing Public Tommy Copy or Styling

1. Read the **Public Tooling Voice** section of `PERSONA.md` and the tokens in `STYLE.md`.
2. Match the target repo's language (English for global tooling/hub, Polish for Polish-UI apps like `tommy-garage`).
3. Keep copy concise, practical, and gently self-aware—never break privacy or attribute Tommy's principles to third parties.
