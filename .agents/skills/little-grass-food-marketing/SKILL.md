---
name: little-grass-food-marketing
description: Mass-produce Little Grass style 4:5 restaurant marketing posters from a dish photo and a few text fields. Use when creating, batching or revising Little Grass food posters, Instagram menu graphics, drink posters or meme-style snack graphics in the cream, deep green and chili red brand system with six rotating layouts.
---

# Little Grass Food Marketing Images

## Lock the brand system first

- Treat the six reference images in `references/` as the visual standard and open the matching one before making that layout.
- Use canvas 1080 x 1350 px, ratio 4:5, unless the user asks for another size.
- Use cream `#F9F5EC`, deep green `#23583A`, near black `#080808` and chili red about `#E94E34` as the default palette.
- Use a heavy condensed sans in all caps for the main dish name, a bold rounded sans in chili red for the variant line, and a clean sans for prices, options and descriptions.
- Keep one idea per poster and let the food occupy roughly 45 to 65 percent of the canvas.
- Place the small handle `littlegrass_` near the bottom center in white or green, matching the background contrast.
- Paste the real logo file when one is supplied and never redraw, retype or AI-regenerate the logo.
- Replace the palette, handle and logo as a set when the user supplies another brand, and keep the layout system unchanged.

## Collect only the fields that change

- Ask for or read the dish photo, main title, variant line and template choice as the minimum input.
- Accept optional price, option list, ingredient description, caption hook and annotation labels without blocking production when they are absent.
- Accept a batch as a table with one row per poster and columns for template, photo, title, variant, price, options, description and output name.
- Use the real dish photo as the food source and cut out the plate, bowl or cup cleanly before compositing.
- Enhance only light, color and sharpness on the real food and never invent ingredients, change portion size or alter the dish identity.
- Flag a missing price, option or ingredient claim instead of inventing it.

## Rotate the six layouts

- Use template A, IG breakout, for a comeback or hero dish. Put a hand with a spoonful in the cream top zone, a black Instagram action and caption bar across the middle, and the full plate held over deep green below. Let a few grains fall across the black bar so the food breaks the interface.
- Use template B, cream hero tray, for a menu launch. Put the green main title and red variant at top left on a subtle leaf line texture, small option text at upper right with a thin vertical rule, and the plate large on a dark tray across the lower two thirds.
- Use template C, drink split closeup, for drinks. Split the canvas vertically between cream and deep green, place the full cup small on the cream side with name and price above it, and crop an oversized closeup of the same cup on the green side with a short ingredient description at the top.
- Use template D, green texture hero, for spicy or signature dishes. Fill the background with deep green leaf line texture, set the cream main title and red variant at top left, and place the plate large over a dark wood or stone strip at the bottom.
- Use template E, IG post popout, for noodle bowls and round dishes. Center a white Instagram post card on a blurred enlarged copy of the food photo, let the bowl overflow the card edges, and keep the handle, icons, dots and one-line caption inside the card.
- Use template F, meme list annotation, for snacks and shareable humor. Fill the background with flat deep green, set a short numbered list in cream with the last item left blank for the food, place the snack basket large below, and label two parts with curved arrows and handwritten style text.
- Rotate templates across a batch and never repeat the same layout, background and food angle three times in a row.
- Vary the hook type across a batch among comeback, menu launch, ingredient story, spice choice, price and humor, so the set does not read as one poster recolored.

## Produce for consistency, not one-off generation

- Build each poster by compositing the cut-out real food photo, real logo and typeset text over the template background.
- Reserve AI image generation for background texture, scene extension or a missing supporting element, and keep generated areas away from text, logo and the dish itself.
- Keep title text as real typeset text so spelling, price and handle stay exact in every copy.
- Keep a safe margin of about 60 px on all sides and keep faces, hands and plate edges intentional when they bleed off canvas.
- Name outputs with date, template letter and dish slug, such as `2026-12-30_B_nasi-goreng-babi-krispi.jpg`, and use a new filename for every revision.
- Make three sample posters from three different templates first in a new batch, get the user approval on those, then produce the rest with the same tokens.

## Run production through Canva

- Treat Canva as the production surface and this skill as the rulebook. Codex prepares and checks the batch data, Canva holds the six master designs and renders the posters.
- Keep one Canva design per layout A to F at 1080 x 1350 px, named `LG-A-ig-breakout`, `LG-B-cream-hero`, `LG-C-drink-split`, `LG-D-green-hero`, `LG-E-ig-popout` and `LG-F-meme-list`.
- Publish each master as a brand template after tagging its replaceable elements as data fields, and reuse the exact field names `TITLE`, `VARIANT`, `PRICE`, `OPTIONS`, `DESCRIPTION`, `HOOK`, `LABEL_1`, `LABEL_2`, `DISH_IMAGE` and `HANDLE` across templates.
- Tag fields in the Canva editor through Apps, Bulk Create, Labels, then select each element and add its data field. Keep background, texture, logo, handle position and decorative shapes untagged so a batch cannot move them.
- For a manual batch, fill `examples/batch-input.csv` with one row per poster, open the matching brand template in Canva, run Bulk Create with that CSV, connect each column to its data field, generate, then export PNG or JPG at 1080 x 1350.
- For an automated batch, use the Canva Autofill API or a Canva MCP connection when one is available in Codex. Read the template dataset first, map CSV columns to the exact returned field names, upload each dish photo as a Canva asset before filling an image field, and create one autofill job per row in sequence.
- Never pass an external image URL into an image data field. Upload the photo first and reference the returned asset ID.
- Keep the dish photo cut out with a transparent background before upload when the layout needs the plate, bowl or cup to float over the template background.
- Export and check the first three generated posters against the QA list below before generating or exporting the rest of the batch.
- Record each finished batch with date, template letter, dish slug and Canva design link or exported filename, so a later revision starts from the same master instead of a copy of a copy.

## Speak the user's language

- Reply in the language the user writes in. This brand's team works in English and Bahasa Indonesia, so default to those two and mix them the way the user does.
- Write poster copy in Bahasa Indonesia unless the user asks for English, and keep dish names, option names and prices exactly as supplied.
- Guide setup, sign-in and troubleshooting in the user's language, and translate any error message into plain words before giving the fix.
- Never switch the conversation or the poster copy to Chinese unless the user explicitly asks for it.

## Guide first-time setup and Canva sign-in

- Run this onboarding the first time the skill is used, and again whenever Canva tools are missing or a Canva call fails with an authorization error. Guide one step at a time and wait for the user to confirm each step before moving on.
- First check whether Canva tools are already available in this Codex session by searching or listing the user's Canva designs. When that succeeds, skip setup and go straight to the task.
- When Canva tools are missing, offer the two setup routes and recommend the direct MCP route for the full tool set. Explain that the plugin route bundles Canva instructions but may expose fewer tools.
- Route A, direct MCP server. Ask the user to run these commands in a terminal, finish the Canva sign-in in the browser, restart Codex, and reply when done.

```bash
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

- Route B, Canva plugin for Codex. Ask the user to run these commands, finish the Canva sign-in, restart Codex, and reply when done.

```bash
codex plugin marketplace add canva-sdks/canva-skills
codex plugin add canva@canva-skills
codex mcp login canva
```

- Never ask the user for a Canva password, token or verification code in chat. Sign-in happens only in the browser window Codex opens.
- After the user replies, verify the connection yourself by listing or searching their Canva designs, and report what you found, such as the design names, before editing anything. A finished sign-in alone does not prove the tools work.
- When verification fails, walk the fixes in order. Sign in again with `codex mcp login canva`, restart Codex so new tools load, confirm the browser signed in to the Canva account that owns the designs, and check the plan when brand templates, autofill or resizing are involved.
- When the user is signed in to the wrong Canva account, stop and have them sign in again with the right account instead of editing whatever designs are visible.
- Once verified, remember the setup is done for this workspace and do not repeat onboarding unless a later Canva call fails authorization.

## Edit directly in Canva from Codex

- Treat Canva editing as a core job of this skill, not an optional extra. When the user asks to change a poster, go into Canva and edit the design instead of only returning copy, a CSV or a generated image.
- Check the Canva MCP connection before promising any edit. The server is `https://mcp.canva.com/mcp`. When it is missing, give the user these setup commands, ask them to finish the Canva sign-in, and stop before claiming the design was touched.

```bash
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

- Restart Codex after adding the server, then verify the connection by listing or searching the user's Canva designs before the first edit.
- Resolve the exact design first from the user's Canva link or by searching designs by name. Read the design text, pages and preview before editing so the change targets the right page and element.
- Copy the design before editing a master or brand template, and edit the copy. Edit the original only when the user explicitly says to change the original.
- Run edits as a transaction. Start the editing session, apply the text, image, position, size or color changes, show the preview, and commit only after the user approves or when they already asked for the finished change directly. Cancel the session instead of committing a change the user rejects.
- Change only what the user named. Keep the locked brand tokens, logo, handle, background and food identity untouched unless the request says otherwise.
- Create a new poster from the matching brand template when one exists, then fill or edit its fields. Use autofill for batches and single edits for one-off changes.
- Upload a dish photo to Canva before placing it. When the photo exists only as a local file and the available tools accept public URLs or existing Canva assets only, ask the user to upload it to their Canva asset library first, then continue with that asset.
- Use background removal on the uploaded dish photo when the layout needs a floating plate, bowl or cup, and use layer separation when a flat reference poster must become editable elements.
- Export the finished design as PNG or JPG at 1080 x 1350 after the edit is committed, and return the Canva design link plus the exported file or preview.
- Name the limit plainly when an edit is not available through the tools, such as switching a font or adding a brand new text box, and give the exact manual step in the Canva editor instead of pretending the edit landed.
- Get explicit approval before deleting or merging pages, publishing a brand template for the whole organization, or overwriting a master design.

## Check every poster before delivery

- Read every word on the poster aloud against the input fields and fix spelling, price, option names and handle before delivery.
- Check the logo is the supplied artwork, undistorted and legible, and that no generated text or watermark appears anywhere.
- Check the food still looks like the supplied dish, with no extra ingredients, melted edges, duplicate garnish or warped plate.
- Check contrast at phone size, with the title readable in one glance and the food readable without the caption.
- Check the set as a whole for repeated layout, repeated background and repeated hook, and swap a template when the set feels monotonous.
- Deliver the finished images with a one-line list naming template and dish for each file, and state plainly which optional fields were missing.
