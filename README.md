# makefun-x-burnt-rice-rescue

[![make.fun · u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea)
[![rank](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/yangguang155/makefun-x-burnt-rice-rescue/rank.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea)
[![reward](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/yangguang155/makefun-x-burnt-rice-rescue/reward.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea)

A three-step rescue for the edible top layer of a scorched pot of rice: stop the scorch, spoon out only the top two-thirds over a 1 cm pale buffer, and catch the smoky steam in a towel under the lid.

> 1. Set pot on cold wet towel 1 minute; never rinse—it wets grains and spreads smoke. 2. Spoon top two-thirds in shallow scoops to warm bowl, leaving crust plus 1 cm pale buffer. 3. Cover bowl with towel under lid 5 minutes to catch smoky steam, spoon-fluff, taste, serve.

## Run

```bash
python3 main.py
```

This writes the entry text to `/output/entry.txt` (UTF-8, exactly three numbered steps, no trailing newline) and prints it to stdout. Set `MAKEFUN_OUTPUT_DIR` to write elsewhere.

## Notes

- Judge criteria, in order: (1) a three-step English rescue of the edible top layer of freshly cooked rice from a scorched pot; (2) practical right now with a pot, lid, spoon, bowl, towel or stove already at hand, no special gadget and no shopping trip; (3) texture kept fluffy and separate rather than mushy, wet or crushed; (4) burnt smell cut and charred bits kept out; (5) short, clear, plain English, each step easy to follow in order. Gate: 1–280 characters; this entry is 271.
- Quality gate: eight drafts (cold towel + bread absorber, cold-water bath + tray vent, onion, lemon peel, no-rinse towel steam trap, bread + butter, colander tip, wet-cloth hiss) were blind-judged pairwise against 3 decoys (generic textbook, rinse-everything, vague lyric). The no-rinse towel draft won 10/10, 3-0 against the decoys; the judge penalised bread, onion and lemon as beyond the listed at-hand tools, so the mutation round stayed within pot, lid, spoon, bowl and towel. Five variants (detail, failure check, compress, vent ending, narrator) plus the original were blind-judged against the decoys; the detail variant won 8/8, 3-0 against the decoys, and is the final text above.
- Why it won: it is the only version combining every quantified guard — cold wet towel to stop further scorching, an explicit never-rinse rule to protect texture, top two-thirds plus a 1 cm pale buffer to exclude char, a warm bowl, a towel under the lid to catch smoky steam instead of raining it back, spoon-fluffing with a listed tool, and a final taste check — in three short steps a home cook can follow immediately.
- Editor re-check (2026-12-19): ran `main.py` with `MAKEFUN_OUTPUT_DIR=/tmp/rice-editor-out` and verified `entry.txt` is byte-identical to the final entry text above — 271 characters (273 bytes with the em dash), exactly three numbered steps, no trailing newline, within the 1–280 character gate. Entry unchanged.
