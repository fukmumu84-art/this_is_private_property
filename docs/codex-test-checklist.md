# Codex test checklist

Use this to verify the skill end to end on your own Codex. Each step should pass before the next one matters.

## 1. Skill loads

- [ ] Clone the repository and open Codex inside it. Trust the project when Codex asks.
- [ ] Run `/skills` or type `$little-grass-food-marketing` and confirm the skill appears.
- [ ] Ask: `$little-grass-food-marketing What layouts and brand colors do you use?` The answer should name layouts A to F, cream `#F9F5EC`, deep green `#23583A`, chili red about `#E94E34`, canvas 1080 x 1350.

## 2. Canva sign-in guidance

- [ ] With no Canva connection yet, ask: `$little-grass-food-marketing Edit my Canva design LG-B-cream-hero and change the variant to Ayam Geprek.`
- [ ] Codex should notice Canva tools are missing and guide you through setup instead of claiming the edit is done. It should offer the direct MCP route first and the Canva plugin route as the alternative.
- [ ] Follow the route you pick, sign in to Canva in the browser, restart Codex, and tell Codex you are done.
- [ ] Codex should verify by listing or searching your Canva designs and reporting what it found.

Direct MCP route:

```bash
codex mcp add canva --url https://mcp.canva.com/mcp
codex mcp login canva
```

Plugin route:

```bash
codex plugin marketplace add canva-sdks/canva-skills
codex plugin add canva@canva-skills
codex mcp login canva
```

## 3. Edit a copy, not the master

- [ ] Pick any existing design, or create a throwaway one named `LG-TEST`.
- [ ] Ask Codex to copy it, change one title word on the copy, and show a preview before committing.
- [ ] Confirm the original is untouched, the preview shows the new word, and nothing else moved.
- [ ] Approve the commit, then ask for a PNG export at 1080 x 1350 and the Canva link.

## 4. Batch data

- [ ] Ask Codex to fill `examples/batch-input.csv` with three dishes across three different templates.
- [ ] Confirm no layout repeats back to back, prices and options match what you gave, and missing fields are flagged instead of invented.

## 5. Limits are stated plainly

- [ ] Ask for an edit the tools may not support, such as switching the title font.
- [ ] Codex should either do it and show proof, or say plainly that it needs the Canva editor and give the manual step. It should never claim an edit landed without a preview or export to show.

## Troubleshooting

- Tools do not appear after sign-in: restart Codex, then ask it to list your Canva designs again.
- Authorization error: run `codex mcp login canva` again and confirm the browser uses the Canva account that owns the designs.
- Brand template, autofill or resize fails: check the Canva plan, these need Pro or above.
- Wrong designs visible: you signed in to a different Canva account. Sign in again with the right one.
