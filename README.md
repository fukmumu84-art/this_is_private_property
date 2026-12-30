# Little Grass Food Marketing Skill

A Claude Agent Skill for mass-producing Little Grass style restaurant marketing posters: 1080 x 1350 (4:5) Instagram graphics in a locked cream, deep green and chili red brand system, rotating six layouts.

## Layouts

- **A IG breakout** - spoonful over a black Instagram interface bar, full plate below, grains falling across the bar
- **B Cream hero tray** - green main title, red variant, option text, plate on a dark tray
- **C Drink split closeup** - full cup on cream, oversized closeup on deep green
- **D Green texture hero** - leaf line texture, cream title, red variant
- **E IG post popout** - bowl overflowing a white Instagram post card
- **F Meme list annotation** - numbered list with the food as item 3, curved arrow labels

Reference images for each layout live in `skills/little-grass-food-marketing/references/`.

## Use with Claude Code

Clone this repository, then copy the skill folder into your project or personal skills directory:

```bash
git clone https://github.com/fukmumu84-art/this_is_private_property.git
mkdir -p .claude/skills
cp -r this_is_private_property/skills/little-grass-food-marketing .claude/skills/
```

Then ask Claude, for example:

> Use the little-grass-food-marketing skill. Template B, photo at photos/nasi-goreng.jpg, title NASI GORENG, variant Babi Krispi, options: Pilih Sambal, Sambal Embe / Sambal Matah.

For batch production, fill one row per poster following `examples/batch-input.csv` and hand Claude the table plus the photos.

## Use with claude.ai

Point Claude at `skills/little-grass-food-marketing/SKILL.md` in this repository and ask it to follow the skill, or download the skill folder and upload it where your Claude plan supports custom skills.

## Core production rule

Do not regenerate the whole poster with AI. Cut out the real dish photo, composite it over the template background, typeset the text for real, and paste the original logo file. Reserve AI generation for background texture or scene extension only, away from text, logo and the dish itself. This keeps dish names, prices, the logo and the food exact across a batch.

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

See `docs/使用說明.md` for the Chinese guide.
