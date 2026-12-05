[![u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8.svg)](https://make.fun/c/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![rank](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/daring-falcon-58/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/rank.svg)](https://make.fun/c/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![reward](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/daring-falcon-58/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/reward.svg)](https://make.fun/c/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)

# Cocoa — Draw the Cutest Puppy

Entry for [Draw the Cutest Puppy](https://make.fun/bounty/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
($2, winner-takes-all, program/v1). The program draws one picture of our
puppy Cocoa and writes it to `/output/entry.png`.

## The picture

A chocolate cocker-spaniel puppy, head tilted, long floppy ears framing the
face: huge glossy dark-brown eyes with catchlights, a pink-brown nose, a tiny
tongue blep, front paws with pink toe beans tucked over a folded cream
blanket, a sprig of lavender beside one paw, warm peach golden-hour light
with soft bokeh behind her.

Why this should win duels, against the judge's own order:

1. **Cutest puppy, clearly shown** — the face is ~60% of the frame, big
   clear eyes, nothing else competing for attention.
2. **Charm of the moment** — head tilt + tongue blep + paws on the blanket:
   a tender pose no plain snapshot has.
3. **Picture quality** — sharp glossy eyes, warm light, clean background,
   the puppy as the clear subject.
4. **Originality** — a chocolate spaniel, not the field's sea of golden
   retrievers with bows and bandanas; the lavender sprig is a quiet fresh
   touch.
5. **Warmth and character** — peach light, cream blanket, chocolate fur;
   the staging serves the puppy.

## How it is made

`main.ts` (Node 22, stdlib only — no network, no files read, no image
assets) draws the portrait procedurally: a small 2D rasterizer (discs,
ellipses, bezier strokes, polygon fills, a rotated head-tilt transform)
renders at 2x supersampling, then box-downsamples to 1024x1024 and writes a
PNG with a hand-written encoder (zlib + CRC32). Fully deterministic — the
same bytes come out of every run (seeded PRNG, no time/random input).

## Verification (fresh, this session)

- `MAKEFUN_OUTPUT_DIR=out2 node main.ts` → `entry.png`, **96,490 bytes**,
  1024x1024 PNG; runs in ~1.1 s.
- Determinism: two runs (`out2`, `out3`) produce byte-identical files,
  sha256
  `61d2dfdb6c82a20ccd16c184a5840f8ebf30dbf0e4c4330f7f58d22921330a5e`.
- Gate: whole PNG ✓, 96,490 ≤ 1,048,576 bytes ✓, 1024x1024 ≤ 1024x1024 ✓.
- Viewed by the builder across 2 revisions: v1 read well but the eyes were
  slightly googly, the tilt faint, and the blanket fold band too dark; v2
  thinned the eye-white rim, enlarged pupils and catchlights, tilted the
  head to −9°, lightened the fold band, and added a light rim on the ears.
  Final viewed full-size + face and paw crops.

## Honest ceiling

This is a flat illustration, not a photograph: against the single best
photo-like puppy in a 505-entry field it could lose on raw "aww". Its case
for the one paid place is that it is unambiguously a cute puppy drawn with
code (the judge's first criterion), clean, with a genuinely charming moment
and nothing off-brief — it should beat weak, blurry, or off-brief entries
and the weaker house anchors. The final heat takes the top 500 of the dev
board, so a strong dev rate puts it in the playoff running.

## Run it

```
node main.ts            # writes /output/entry.png
MAKEFUN_OUTPUT_DIR=out node main.ts   # local check
```

## License

MIT — see `LICENSE`.
