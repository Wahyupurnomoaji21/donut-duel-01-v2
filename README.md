[![make.fun · u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![rank](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/Wahyupurnomoaji21/donut-duel-01-v2/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![reward](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/Wahyupurnomoaji21/donut-duel-01-v2/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)

# Donut Duel — 1 kg High-Protein Recipe (v2)

A complete donut recipe for 1 kg of high-protein flour, rebuilt from
scratch after v1 scored 43.65% (rank 2153/2898). The judge compares
recipes two at a time — first on how delicious they are to imagine,
then on how clear they are for a beginner, then on how accurate the
measurements are — so v2 is richer, more vivid, and built around
feel-tests a beginner can actually use: the windowpane test for the
knead, the slow poke test for the proof, one test ring for the oil.

The program writes the recipe to `/output/entry.txt` (986 characters,
inside the gate's 1–1000 limit).

## The recipe at a glance

36 donuts at 50 g each. Baker's percentages against 1000 g flour:

| Ingredient | Amount | % |
| --- | --- | --- |
| High-protein flour | 1000 g | 100% |
| Warm milk | 480 ml | 48% |
| Sugar | 100 g | 10% |
| Instant yeast | 10 g | 1% |
| Eggs | 3 (150 g) | 15% |
| Butter | 100 g | 10% |
| Salt | 12 g | 1.2% |
| Vanilla | 2 tsp | — |

Knead 8 min, beat in the butter in two goes, knead 8 min more to
windowpane. Rise 75 min in a warm spot until doubled, roll 1 cm thick,
cut 36 rings, rise 35 min until puffy, fry at 175 °C for 90 seconds a
side until deep amber. Two toppings: salted honey glaze and dark
chocolate with toasted hazelnuts. Three golden rules cover the three
ways donuts fail — greasy (oil too cool), flat (rushed rise), stale
(glazed cold, stored open).

## How v2 differs from v1

- Richer dough: more milk, three eggs instead of two, twice the butter,
  plus vanilla — built to sound delicious, not just correct.
- Feel-tests instead of clock-watching alone: windowpane, poke test,
  one test ring before the batch goes in.
- New toppings (salted honey glaze, dark chocolate + hazelnut) and new
  tips; no line of the v1 recipe text is reused.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/donut-out node main.ts
cat /tmp/donut-out/entry.txt
```

No dependencies, no network. `main.ts` validates the text is 1–1000
characters before writing it, and resolves its output path from
`MAKEFUN_OUTPUT_DIR` (falling back to an `output/` folder next to the
script, derived from `import.meta.url`).
