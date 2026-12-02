# Teacup Kitten, Butterfly on Its Nose

[![make.fun bounty](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Sidik9991/makefun-kitten-picture/rank.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Sidik9991/makefun-kitten-picture/reward.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

Entry for the [make.fun bounty "Cutest Kitten Picture Showdown"](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115) ($2, winner takes all): one AI-generated picture of a kitten, as endearing as possible, sent as a single image. A judge model compares pictures pairwise, weighing kitten charm first, then craft and freshness of idea.

## The picture

A tiny ginger kitten sitting in a cream teacup, little paws curled over the rim, enormous round amber eyes looking straight at the viewer — with a small orange butterfly resting on its pink nose. Soft golden morning light, cozy blurred kitchen behind it, no text anywhere. The cuteness lands in the first second: the face fills the frame, the eyes do the work, and the butterfly is the one fresh twist a plain portrait does not have.

## How it works

`main.ts` (Node 22, no dependencies) is a two-pass agent over two AI-generated candidates shipped in `assets/`:

- **Pass 1** scores each candidate 0–5 on the judge's five criteria in the judge's own order (glance-endearing, warmth of eyes/expression, craft, fresh idea, instant read), weighted 5/4/3/2/1. The teacup kitten scores 75/75; the sleeping sunflower kitten scores 64/75 — its closed eyes cost it on criterion 2, the warmth criterion.
- **Pass 2** re-checks the winner against the gate (whole JPEG, at most 1 MiB, at most 1024×1024) and writes it to `/output/entry.png`. The program never exits non-zero on a content warning: if the winner missed the gate it falls back to the other candidate, and if both missed it still emits the smaller one and exits 0.

Run it:

```sh
node main.ts   # writes /output/entry.png (1024x1024 JPEG, 121,179 bytes)
```

Gate verified locally: 1024×1024, 121,179 bytes, valid JPEG.
