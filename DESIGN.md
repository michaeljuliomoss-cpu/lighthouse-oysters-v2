# Design — Lighthouse Oysters

**Swatch palette (pulled from `hero.jpg`):**

- `#C9973E` — sodium-lamp gold (warm halo from the sky mid-right, reflects off the drawbridge silhouette)
- `#2C4A52` — weathered harbor teal (sampled from the dusk sky top-left and upper-center band)
- `#F4E9D6` — parchment cream (the warm reflection highlight across oyster shell and paper signs)
- `#403627` — driftwood brown (dominant bar-wood and beam tone from the counter and shack frame)
- `#1A1812` — ink black (the deep water and shadow gaps below the counter, anchor for all text)

**Typography:**
- Display/headline: **Fraunces** — a variable Old Style serif with a soft, hand-lettered lapidary feel. Its gentle ink traps and open apertures echo the weathered hand-painted signs of Abaco. Weights: 300 for H1, 400 for subhead.
- Body: **DM Sans** — low-contrast geometric humanist sans. Its open bowls and generous x-height keep menus and long copy legible on small screens without feeling clinical. Nothing like Inter or Roboto.

**Layout:** Single-column, centered, max-width 880px. No sidebars, no multi-col breakouts. The page reads top-to-bottom like a chalkboard.

**Hero placement:** `<img>` inside a `<div style="aspect-ratio: 16/9; overflow: hidden;">`. `object-fit: cover; object-position: center 30%` — the 30% vertical offset pulls the composition upward so the oyster counter and warm sodium glow dominate the frame instead of the dark water. No background image via CSS; the `<img>` element preserves the editorial photo as the sole visual asset.

**Micro-detail accent:** A `1px` solid border in `#F4E9D6` (parchment cream) around the hero wrapper, mimicking the deckle edge of a vintage postcard. This frames the photo like a memento, not a banner.

**Animation:** H1 fades up over 300ms via a `@keyframes fadeUp` that starts `opacity: 0; transform: translateY(8px)` and resolves to `opacity: 1; transform: translateY(0)`. No stagger, no scroll-triggered reveal — one clean entrance as the page loads.

**Why this embodies the brand:** Dusk at a working oyster shack is low-light, low-voice, high-texture. The palette mirrors exactly what's in the frame — not abstract brand colors, but the actual sodium lamp, the actual harbor sky, the actual bar wood. Fraunces adds the hand-lettered warmth that an oyster bar sign would have; DM Sans provides the quiet anchor for a menu that doesn't shout. The single-column postcard layout and vintage-border detail say "this is a real place, not a template."
