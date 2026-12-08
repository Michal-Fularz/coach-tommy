# Base Image Prompt Templates

Combine the canonical traits in [`../PERSONA.md`](../PERSONA.md) with a repo-specific scene below and attach the reference images in `site/assets/` when calling `image-generator`.

## 1. Wide Hero Banner (`16:9` / `3:2`)

```text
Generate a wide hero banner illustration (16:9 aspect ratio) in the exact same vintage ink-and-gouache editorial comic illustration style, warm cross-hatched ink linework, subtle risograph paper grain, and golden-hour-amber-meets-teal color palette as the reference images:
- site/assets/hub-hero.jpg
- site/assets/hub-icon.jpg
- site/assets/verifier-hero.jpg
- site/assets/garage-wedding.webp
- site/assets/tiles-hero.jpg

Character & outfit consistency (match reference images):
- Coach Tommy Random: charismatic late-40s/50s eccentric Polish wedding uncle with wavy salt-and-pepper hair peeking out under a teal vintage cycling cap with a wide cream center stripe, expressive eyebrows, thick curled salt-and-pepper handlebar mustache, short grey stubble, and warm crow's feet.
- Dressed in his deep burgundy/maroon floral paisley-jacquard wedding suit jacket (and matching trousers if full-body), unbuttoned off-white dress shirt with pushed-back cuffs, loosened mustard-orange geometric tie, white pocket square, and bright orange carnation boutonniere on the left lapel.

Scene & action (<REPO-SPECIFIC PUN>):
- Setting: cozy sunlit workshop/room with muted teal-slate plaster walls and golden afternoon sunlight streaming through a multi-pane wooden window with trailing potted pothos/ivy plants.
- Pose & expression: 3/4 view (face clearly visible) — <CHOOSE: proud mischievous workshop grin OR raised-eyebrow detective smirk>. <DESCRIBE WHAT TOMMY IS DOING TO LITERALLY ACT OUT THE REPO'S PURPOSE, WITH HONEST SMUDGES ON HANDS/CUFFS>.
- Repo-specific props: <LIST 3-4 TOOLS/OBJECTS RELATED TO THE REPO>.
- Signature background anchors: dusty blue gravel bike with drop bars and tan-wall knobby tires, and his orange enameled camp mug with a dark rim.
- Composition: balanced 16:9 framing with slight breathing room on one side for web hero overlay text/CTA.

Constraints:
- NO text, NO labels, NO letters, NO watermarks, NO logos anywhere in the image.
```

## 2. Square App Icon / Avatar (`1:1`)

```text
Generate a 1:1 square icon illustration in the exact same vintage ink-and-gouache editorial comic illustration style, bold cross-hatched ink linework, subtle risograph paper grain, and golden-hour-amber-meets-teal color palette as the reference images:
- site/assets/icon.jpg
- site/assets/garage-wedding.webp

Framing & Character:
- Tight 1:1 composition centered on Coach Tommy Random's upper torso, expressive face, and one signature repo prop — clean, bold, and readable at small favicon/avatar sizes.
- Same Polish wedding uncle look: teal cycling cap with cream center stripe, wavy salt-and-pepper hair, thick mustache, stubble, burgundy paisley-jacquard wedding suit jacket, white pocket square, orange carnation boutonniere, and mustard-orange patterned tie.
- Expression & prop: <EXPRESSION + ONE KEY PROP FROM THE REPO>.
- Background: clean, softly textured deep teal background with warm golden rim-lighting so the silhouette pops cleanly. No clutter, no text, no letters, no watermarks.
```
