# Little Grass Food Marketing Skill

A Codex Agent Skill plus Canva production setup for mass-producing Little Grass style restaurant marketing posters: 1080 x 1350 (4:5) Instagram graphics in a locked cream, deep green and chili red brand system, rotating six layouts.

Codex holds the rules and prepares the batch data. Canva holds the six master designs and renders the posters.

## Layouts

- **A IG breakout** - spoonful over a black Instagram interface bar, full plate below, grains falling across the bar
- **B Cream hero tray** - green main title, red variant, option text, plate on a dark tray
- **C Drink split closeup** - full cup on cream, oversized closeup on deep green
- **D Green texture hero** - leaf line texture, cream title, red variant
- **E IG post popout** - bowl overflowing a white Instagram post card
- **F Meme list annotation** - numbered list with the food as item 3, curved arrow labels

## Use with Codex

The skill lives at `.agents/skills/little-grass-food-marketing/SKILL.md`, which is where Codex looks for repository skills. Clone this repository and open Codex inside it, then invoke the skill explicitly:

> $little-grass-food-marketing Template B, title NASI GORENG, variant Babi Krispi, options: Pilih Sambal, Sambal Embe / Sambal Matah. Prepare the Canva batch row and check it.

To use the skill in every project, copy the `little-grass-food-marketing` folder into `$HOME/.agents/skills/`.

For batch production, ask Codex to fill `examples/batch-input.csv`, one row per poster, then run the batch in Canva following `docs/canva-setup.md`.

## Use with Canva

1. Build the six master designs in Canva at 1080 x 1350 and publish each as a brand template.
2. Tag replaceable elements as data fields with the exact names in `docs/canva-setup.md` (`TITLE`, `VARIANT`, `PRICE`, `OPTIONS`, `DESCRIPTION`, `HOOK`, `LABEL_1`, `LABEL_2`, `DISH_IMAGE`).
3. Run Bulk Create with the CSV Codex prepared, or automate with the Canva Autofill API or a Canva MCP connection when available.
4. Check the first three posters, then export PNG or JPG at 1080 x 1350.

Brand templates and Autofill need Canva Pro, Teams or Enterprise. Image data fields accept uploaded Canva assets only, so upload each cut-out dish photo before filling.

## Core production rule

Do not regenerate the whole poster with AI. Cut out the real dish photo, composite it over the template background in Canva, typeset the text for real, and paste the original logo file. Reserve AI generation for background texture or scene extension only, away from text, logo and the dish itself. This keeps dish names, prices, the logo and the food exact across a batch.

## Brand tokens

- Cream `#F9F5EC`
- Deep green `#23583A`
- Near black `#080808`
- Chili red about `#E94E34`
- Canvas 1080 x 1350, handle `littlegrass_` small at bottom center

## Still needed for full automation

- Original logo file (transparent PNG or SVG)
- Original font files, if exact type matching matters
- High resolution dish photos before cutout
- The six reference JPGs uploaded into `.agents/skills/little-grass-food-marketing/references/`

See `docs/canva-setup.md` for the Canva workflow and `docs/使用說明.md` for the Chinese guide.
