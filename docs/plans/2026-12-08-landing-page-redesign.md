# Landing Page Redesign Plan (`coach-tommy`)

## Task & Context

Recreate and improve the Coach Tommy Random hub landing page inside [`site/index.html`](../../site/index.html) so it becomes the canonical home for all Coach Tommy Random bike tools. Removing the legacy landing page from `coach-tommy-verifier` is intentionally deferred to a separate follow-up task in that repository.

## Problems in the Initial Landing Page

1. **Oversized hero on desktop:** A full-viewport-width hero (`100%` width, up to `430px` tall) pushes the tool cards below the fold on PC monitors, even though the compact vertical crop works well on mobile.
2. **Repeated copy and duplicated links:** The hero subtitle, `.hello` intro box, tool cards, *From the Workshop* gallery, and footer repeat the same tool explanations and GitHub/Pages links multiple times.
3. **Reused avatar pose:** `site/assets/icon.jpg` is a cropped version of the magnifying-glass pose from `verifier-hero.jpg` rather than a distinct Coach Tommy portrait.

## Design & Implementation Plan

1. **Generate distinct landing-page artwork (following [`PERSONA.md`](../../PERSONA.md) & [`coach-tommy-brand`](../../.agents/skills/coach-tommy-brand/SKILL.md)):**
   - **Hub hero (`16:9` -> `site/assets/hub-hero.jpg`, archived in `gallery/originals/`):** Coach Tommy welcoming visitors in his sunlit workshop holding his orange enamel mug by a bench with subtle nods to all tools (folded topo map, cassette/wrenches, stacked map tiles, blue gravel bike) — distinct from the verifier magnifying-glass scene.
   - **Hub icon/avatar (`1:1` -> `site/assets/hub-icon.jpg`, archived in `gallery/originals/`):** Tight portrait of Coach Tommy tipping his teal cycling cap on a deep teal background with golden rim-lighting — distinct from any hero banner pose.
2. **Responsive hero layout (desktop vs. mobile):**
   - **Desktop (`>= 768px`):** Constrain the hero inside the centered page container (`max-width: 960px`) as a compact 2-column split card: left column holds the distinct avatar, heading, and a single concise 1–2 sentence intro (replacing the redundant `.hello` box); right column frames the hub illustration at a controlled height (`~300px–340px`) so the tool cards stay visible above the fold.
   - **Mobile (`< 768px`):** Stack the illustration cleanly above the title/intro as a sleek vertical banner.
3. **Deduplicated tool cards (single pass per tool):**
   - Merge the tool cards and artwork gallery into one 3-card grid (**Route Verifier**, **Tommy's Garage**, **Offline Map Tiles**).
   - Each card displays its repo's own artwork (`verifier-hero.jpg`, `garage-wedding.webp`, `tiles-hero.jpg`), a concise 1–2 line summary, and non-duplicated actions (primary action + single GitHub/Pages link).
4. **Clean News & Updates + minimalist footer:**
   - Keep the compact **News & Updates** signup card.
   - Trim the footer to a single credit line with a link to `coach-tommy` (no repeated repo link list).
5. **Documentation & prompt archive:**
   - Save the new prompts in `prompts/` and update `PERSONA.md` references once the new images are approved.
6. **Verification before PR:**
   - Inspect rendered layout and screenshots on both desktop (`1440x900`) and mobile (`390x844`) viewports via `agent-browser`, confirming zero broken images, clean above-the-fold framing, and responsive stacking.
