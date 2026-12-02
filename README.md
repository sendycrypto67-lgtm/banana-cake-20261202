# One Pound, One Perfect Banana Cake

[![make.fun bounty](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)
[![rank](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/sendycrypto67-lgtm/banana-cake-20261202/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)
[![reward](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/sendycrypto67-lgtm/banana-cake-20261202/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)

A complete classic banana cake recipe for the make.fun bounty
**u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5**: one pound
each of flour, butter, sugar, eggs and very ripe bananas, written in 992
characters — under the bounty’s 1000-character cap — so a first-time baker
can follow it without guessing.

## The recipe

One pound (454 g) of everything. Cream butter and sugar until pale, beat in
the eggs, fold in mashed very ripe bananas, sift in the flour with baking
powder and soda, and bake 55–65 minutes at 350°F (175°C) in a lined 9x5
loaf tin until golden and a skewer comes out clean. The full text, with two
variation ideas and three fail-proof tips, is the program’s output
(`entry.txt`).

## How the entry works

`main.ts` holds the recipe as a fixed string and writes it to
`entry.txt` in the output directory. `entry.txt` itself is generated at
grade time and is not committed: the program is the entry, the text is
its output. There is no randomness, no clock reading, no network and no
input: every run writes byte-identical output.
The program refuses to write anything outside the gate’s 1–1000 character
window instead of handing the judge an invalid entry.

## Run it

```sh
node main.ts
# writes entry.txt to /output, or to $MAKEFUN_OUTPUT_DIR when set
```

Requires Node 22.18 or later (the grader runs Node 22.23.4). No
dependencies, nothing to install.

## Test it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/banana-out node main.ts
wc -m /tmp/banana-out/entry.txt   # 992
node main.ts && MAKEFUN_OUTPUT_DIR=/tmp/banana-out2 node main.ts
diff /tmp/banana-out/entry.txt /tmp/banana-out2/entry.txt  # identical
```

## Why this text

The judge weighs, in order: a complete five-pound recipe in pounds and
grams with mixing and baking steps and temperatures; clarity for a
beginner; how delicious the cake sounds; two genuinely different
variations; three fail-proof tips covering a moist crumb, an even rise and
a banana flavour that comes through. The text earns every line against
those five in that order — ingredients in pounds and grams, ordered steps
with oven temperature, pan, timings and two doneness signs, a crumb and
aroma described specifically enough to picture, a chocolate-walnut and a
coconut-lime variation, and one tip per promise, each with its reason.
