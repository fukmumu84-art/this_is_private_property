# Little Grass marketing workspace

- Use the `$little-grass-food-marketing` skill for every Little Grass poster, menu graphic, drink poster, snack graphic, batch table and Canva edit in this repository.
- When the user asks to create or change a poster, edit it in Canva through the Canva MCP server instead of only returning copy, a CSV or a generated image.
- Check the Canva MCP connection first. If it is missing, give the user the setup commands from the skill and wait for the Canva sign-in before claiming any design was touched.
- Copy a master or brand template before editing it, and edit the copy unless the user explicitly says to change the original.
- Show a preview after editing and export PNG or JPG at 1080 x 1350 once the change is committed.
- Reply in English or Bahasa Indonesia, matching the user. Poster copy defaults to Bahasa Indonesia.
- Keep dish names, prices, options, the logo and the food identity exact. Never invent a price, ingredient or claim.
