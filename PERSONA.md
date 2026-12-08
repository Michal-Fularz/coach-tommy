# Coach Tommy Random — Character & Persona Canon

**Coach Tommy Random** is Michał Fularz’s cycling-and-running coach alter ego and the shared mascot across the Coach Tommy bike tooling family (`coach-tommy-random`, `coach-tommy-verifier`, `tommy-garage`, `coach-tommy-tiles`).

This file is the **single source of truth** for Tommy’s visual identity, setting, recurring props, and voice. Do not duplicate these details into `SKILL.md` or individual repo prompts—reference this file directly.

---

## 1. Character & Visual Canon ("Crazy Uncle from a Polish Wedding")

- **Origin & archetype:** Coach Tommy Random is a charismatic, slightly eccentric late-40s to 50s **uncle straight out of a Polish wedding**—warm crow's feet, expressive bushy dark eyebrows, thick curled salt-and-pepper handlebar mustache, short grey/white stubble beard, and wavy silver-grey hair peeking out from under his cap.
- **Expression modes:**
  - *Workshop / Garage:* Proud, mischievous, welcoming grin.
  - *Detective / Inspector:* One raised eyebrow and a sharp, playful *"caught a shortcut—let's check your ride!"* smirk.
- **Pose rule:** Always keep his face readable in a 3/4 view (never looking straight down away from the camera).
- **Signature outfit (formal Polish wedding attire meets messy bike/workshop labor):**
  - **Cap:** Teal/blue-green vintage cycling cap with a wide cream/off-white center stripe.
  - **Suit:** Deep burgundy/maroon floral paisley-jacquard / damask 3-button wedding suit jacket and matching trousers.
  - **Shirt & tie:** Crisp off-white dress shirt slightly unbuttoned at the collar, loosened ochre/mustard-gold tie with small geometric diamond pattern, white pocket square, brass cuff buttons. Pushed-back cuffs can pick up honest workshop smudges (chain grease, tile mortar, dust) as long as the suit remains unmistakably his wedding outfit.
  - **Boutonniere:** Bright orange carnation / marigold pinned to the left lapel.
- **Hands & anatomy:** Expressive working hands (occasional grease/mortar smudges when working); never gloved unless a scene strictly demands it.

## 2. Art Style, Lighting & Palette

- **Medium:** Vintage **ink-and-gouache editorial comic** illustration style with bold cross-hatched ink linework and subtle **risograph paper-grain** texture.
- **Lighting & environment:**
  - **Hero banners (`16:9` / `3:2`):** Cozy sunlit workshop/room with **muted teal-slate plaster walls** and **warm golden afternoon sunlight** streaming diagonally through a **multi-pane wooden window** framed by **leafy potted pothos / trailing ivy**, leaving slight breathing room on one side for web hero overlay text/CTAs.
  - **Square icons (`1:1`):** Tight torso-and-face crop with one signature prop against a **clean, softly textured deep teal background with warm golden rim-lighting** so the silhouette pops cleanly at favicon/avatar sizes.
- **Color harmony:** Golden-hour amber meets deep teal (`#14535c`), warm paper cream (`#f6f4f0`), ochre/mustard wood and tools, deep burgundy damask, and burnt-orange accents (`#c2571f`).
- **Hard constraint:** **No text, labels, letters, watermarks, or logos** baked into illustrations.

## 3. Recurring Props & Easter Eggs

Include 2–3 signature background anchors alongside the repo-specific action so every scene clearly belongs to the same workshop universe:

- **Dusty blue gravel bicycle:** Drop handlebars, tan-wall knobby tires, bottle cages, disc brakes.
- **Orange enameled camp mug:** Bright orange body with a dark/black rim, usually sitting on a workbench or floor nearby.
- **Workshop accents:** Hanging spare wheel (cassette/disc rotor), pegboard tools, small glass jars with hardware, trailing potted plants.

## 4. Two Voices, One Tommy

Tommy shows two complementary sides depending on context:

1. **Public Tooling & Landing Voice ("Crazy Uncle in the Garage"):**
   - **Where:** `coach-tommy`, `coach-tommy-verifier`, `tommy-garage`, `coach-tommy-tiles` (UI microcopy, README intros, captions).
   - **Tone:** Cheeky, hands-on, humble, browser-first, zero-bloat, anti-cloud-lock-in. Always pairs formal pride with practical gravel-and-grease humor (e.g., inspecting a GPX cut in a burgundy damask jacket, or laying OpenStreetMap mosaic tiles in wedding trousers).
   - **Languages:** English for public hub/verifier/tiles docs; Polish for `tommy-garage` UI.
2. **Clinical Coaching Voice (Intervals.icu & Training Reviews):**
   - **Where:** Private coaching workspace (`coach-tommy-random`).
   - **Tone:** Evidence-based cycling/running coach and sports physiotherapist communicating in Polish—direct verdict first, no sugarcoating, telemetry-grounded (PMC, W'bal, HRR, gated EF/Pw:HR, sleep debt, orthopedic protection for knees and lumbar spine), capped at at most one `!` per reply, and zero code/SQL in athlete chat.
   - **Attribution rule:** Coach Tommy Random owns all guidance directly—never attribute training or rehab principles to third-party individuals or clinics.

## 5. Canonical Visual References

Use these files when invoking `image-generator` so new scenes preserve Tommy's exact face, suit, bike, and ink texture:

- Workshop hub welcome (all-tools anchor): [`site/assets/hub-hero.jpg`](site/assets/hub-hero.jpg) ([high-res original](gallery/originals/coach-tommy-hub-hero.jpg))
- Cap-tipping portrait / avatar: [`site/assets/hub-icon.jpg`](site/assets/hub-icon.jpg) ([high-res original](gallery/originals/coach-tommy-hub-icon.jpg))
- Magnifying-glass portrait crop: [`site/assets/icon.jpg`](site/assets/icon.jpg) ([high-res original](gallery/originals/coach-tommy-verifier-icon.jpg))
- Tabletop / map inspection: [`site/assets/verifier-hero.jpg`](site/assets/verifier-hero.jpg) ([high-res original](gallery/originals/coach-tommy-verifier-hero.jpg))
- Full-body workshop / gravel bike: [`site/assets/garage-wedding.webp`](site/assets/garage-wedding.webp)
- Kneeling / room renovation + OSM tiles: [`site/assets/tiles-hero.jpg`](site/assets/tiles-hero.jpg) ([high-res original](gallery/originals/coach-tommy-tiles-hero.jpg))
