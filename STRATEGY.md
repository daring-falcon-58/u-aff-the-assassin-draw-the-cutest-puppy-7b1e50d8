# Strategy — Draw the Cutest Puppy (u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)

## The game
Pairwise judge (z-ai/glm-5.3-flash): two puppy images per duel, no ties,
margin 1–5, highest win rate wins. Winner-takes-all $2. Field ~505 entries;
final heat takes the top 500 of the dev board, so a strong dev rate against
the 4 fixed house anchors is the ticket in, then 3 Swiss rounds + a top-3
playoff decide the prize.

## What the judge weighs, in order
1. A cute puppy drawn entirely with code (a non-puppy or photo-like entry
   loses to any code-drawn puppy).
2. Cuteness at first glance.
3. Craft — composition, colour, detail.
4. Originality.
5. Fit to the theme.

## Our play
- **Code-drawn, unmistakably.** A hand-built 2D rasterizer in Node stdlib:
  no photo, no generated image, no assets. Criterion 1 is satisfied by
  construction, and the picture's flat storybook style makes that obvious
  at a glance.
- **First-glance cuteness.** Face fills ~60% of the frame; huge glossy
  eyes with catchlights are the first thing read; pink nose + tongue blep
  + paws on a blanket deliver the "aww" in under a second.
- **Originality vs the field.** Live titles at build time were dominated
  by golden retrievers with bows, bandanas, and butterflies. We chose a
  chocolate cocker spaniel — different breed, different palette — with a
  head tilt, a tongue blep, and a quiet lavender sprig instead of a bow.
- **Craft.** Warm peach gradient + soft bokeh, knit blanket folds, ear
  rim light, blush, whisker dots; 2x supersampling for smooth edges.
- **Gate safety.** 1024x1024 PNG, 96,490 bytes (limit 1,048,576);
  deterministic (two runs byte-identical), runs in ~1.1 s (limit 60 s).

## What we deliberately did not do
- No caption text addressed to the judge: the picture carries the cuteness
  on its own, and a bitmap caption would hurt picture quality.
- No photo-real attempt: a mediocre photo-real render loses to both real
  photos and clean cartoons; a confident cartoon wins on clarity.
- No reuse of any earlier entry's image or code.
