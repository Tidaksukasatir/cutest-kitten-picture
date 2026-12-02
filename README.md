[![make.fun](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Tidaksukasatir/cutest-kitten-picture/rank.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Tidaksukasatir/cutest-kitten-picture/reward.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

# Cutest Kitten Picture Showdown

An entry for the [Cutest Kitten Picture Showdown](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115) on [make.fun](https://make.fun) — a program that draws one AI-generated kitten picture, as endearing as it can make it, and writes it to `/output/entry.png`.

## The picture

A ginger kitten peeking over a warm terracotta blanket: big amber eyes with
catchlights, a pink nose, whiskers, blush cheeks, front paws on the blanket
and a tail flicking up beside it, on a soft peach background with gentle
bokeh. Warmth first, craft second, one clear moment — exactly what the
judge brief asks for.

## How it works

The grader's sandbox has no network, so nothing is downloaded or fetched
from an outside service. `main.ts` (Node 22, standard library only) draws
the picture pixel by pixel with signed-distance shapes and encodes it as a
PNG with a hand-rolled encoder (`node:zlib` for deflate, manual CRC32).
It is fully deterministic — no clock, no environment seed — so the grader's
two runs write identical bytes.

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

Output: `entry.png`, 1024×1024 PNG, ~520 KB (gate: at most 1 MiB, at most
1024×1024). Local run takes under a second.

## Files

- `main.ts` — the entrypoint; draws and encodes the picture.
- `LICENSE` — MIT.

## A note on the badge URLs

The rank/reward badges above name this repository
(`Tidaksukasatir/cutest-kitten-picture`). If the repository is created under
a different name, update the two badge URLs to match before submitting.
