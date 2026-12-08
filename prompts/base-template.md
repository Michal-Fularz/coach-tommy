# Base Image Prompt Template

Combine the canonical traits in [`../PERSONA.md`](../PERSONA.md) with a repo-specific scene below and attach the reference images in `site/assets/` when calling `image-generator`.

```text
Generate a 16:9 landscape hero illustration in the exact same vintage ink-and-watercolor editorial comic style, warm paper-grain texture, and color palette as the reference images:
- site/assets/verifier-hero.jpg
- site/assets/icon.jpg
- site/assets/garage-wedding.webp
- site/assets/tiles-hero.jpg

Character & outfit consistency (match reference images):
- Coach Tommy Random: late-40s/50s eccentric uncle with wavy silver-grey hair peeking out under a teal vintage cycling cap with a wide cream center stripe, expressive eyebrows, thick salt-and-pepper handlebar mustache, short grey stubble, and a proud mischievous grin.
- Dressed in his deep burgundy floral damask 3-button wedding suit jacket (and matching trousers if full-body), unbuttoned off-white dress shirt, loosened mustard-gold geometric tie, white pocket square, and bright orange carnation boutonniere on the left lapel.

Scene & action (<REPO-SPECIFIC PUN>):
- Setting: sunlit workshop/room with muted teal-slate plaster walls and golden afternoon light streaming through a multi-pane wooden window with trailing potted pothos plants.
- Action: <DESCRIBE WHAT TOMMY IS DOING TO LITERALLY ACT OUT THE REPO'S PURPOSE, WITH MINOR HONEST SMUDGES ON HANDS/CUFFS>.
- Repo-specific props: <LIST 3-4 TOOLS/OBJECTS RELATED TO THE REPO>.
- Signature background anchors: dusty blue gravel bike with drop bars and tan-wall knobby tires, and his orange enameled camp mug with a dark rim.

Constraints:
- Bold dark ink outlines, subtle cross-hatching, warm teal/ochre/burgundy/orange palette.
- NO text, NO labels, NO watermarks, NO logos anywhere in the image.
```
