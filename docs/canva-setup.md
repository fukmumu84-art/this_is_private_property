# Canva setup for Little Grass batch production

Codex holds the rules and prepares the data. Canva holds the six master designs and renders the posters.

## Connect Codex to Canva MCP

Run once on the machine where Codex runs:

```bash
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

Sign in to Canva in the browser, restart Codex, then ask Codex to list your Canva designs to verify the connection. The repository `.codex/config.toml` carries the same server entry.

With the connection live, Codex can search and read designs, copy a master, edit text, images, positions and colors in an editing transaction, create designs from brand templates, autofill batches, remove photo backgrounds, separate a flat poster into editable layers, and export PNG or JPG. Masters are copied before editing, previews come before commit when approval is wanted, and page deletion, page merging and brand template publishing need explicit approval.

## One-time setup in Canva

1. Create six designs at 1080 x 1350 px, one per layout, named `LG-A-ig-breakout`, `LG-B-cream-hero`, `LG-C-drink-split`, `LG-D-green-hero`, `LG-E-ig-popout`, `LG-F-meme-list`.
2. Build each master from the reference image description in the skill. Lock the background, texture, logo and handle position.
3. Tag the replaceable elements as data fields: in the editor open Apps, search Bulk Create, select Labels, click an element and add its data field.
4. Publish each design as a brand template. Brand templates and Autofill need Canva Pro, Teams or Enterprise.

## Data fields by template

Use these exact field names in every template so one CSV works across layouts:

- A IG breakout: `HOOK` (caption line), `DISH_IMAGE` (plate), plus the spoon photo baked into the master or tagged as a second image field `SPOON_IMAGE`
- B Cream hero: `TITLE`, `VARIANT`, `OPTIONS`, `DISH_IMAGE`
- C Drink split: `TITLE`, `PRICE`, `DESCRIPTION`, `DISH_IMAGE` (used twice, full cup and closeup)
- D Green hero: `TITLE`, `VARIANT`, `DISH_IMAGE`
- E IG popout: `HOOK` (one-line caption), `DISH_IMAGE` (bowl)
- F Meme list: `TITLE` (list heading), `LABEL_1`, `LABEL_2`, `DISH_IMAGE` (basket)

Keep `HANDLE` as fixed text `littlegrass_` in the master unless the account name changes.

## Manual batch with Bulk Create

1. Ask Codex to fill `examples/batch-input.csv`, one row per poster, and to check spelling, prices and template rotation.
2. Cut out each dish photo with a transparent background and upload it to Canva.
3. Open the matching brand template, run Bulk Create, upload the CSV, connect columns to data fields, generate the designs.
4. Check the first three posters at phone size, then export the batch as PNG or JPG at 1080 x 1350.

## Automated batch with Autofill

When Codex has a Canva MCP connection or API access:

1. Read the brand template dataset first and map CSV columns to the exact field names returned.
2. Upload every dish photo as a Canva asset. Image fields accept uploaded assets only, referenced by asset ID, never external URLs.
3. Create one autofill job per CSV row, in sequence, titled with date, template letter and dish slug.
4. Export, run the QA checklist in SKILL.md, and report design links or filenames per row.

## QA before export

- Title, variant, price, options and handle spelled exactly as the CSV
- Logo is the original artwork, undistorted
- Food matches the supplied photo, no invented ingredients
- No layout, background or hook repeated three times in a row
