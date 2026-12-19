# Session note — Save the Burnt Rice: A Three-Step Kitchen Rescue

- Contest: "Save the Burnt Rice: A Three-Step Kitchen Rescue"
- Slug: `u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea`
- Repo: `yangguang155/makefun-x-burnt-rice-rescue`
- Gate: program writes `/output/entry.txt`, UTF-8, 1–280 characters, exactly three steps.

## Process

Judge criteria, in order: (1) three-step English rescue of the edible top layer
of scorched rice; (2) practical now with pot, lid, spoon, bowl, towel or stove
at hand, no gadget or shopping; (3) texture fluffy and separate, not mushy,
wet or crushed; (4) burnt smell cut, charred bits kept out; (5) short, clear,
plain English in easy order. Quality gate v2, practical class: a non-textbook
trick plus quantified minutes and distances, a failure check, and the shortest
complete version.

Eight drafts with different mechanisms (bread absorber, cold-water bath and
tray vent, onion, lemon peel, no-rinse towel steam trap, bread and butter,
colander tip, wet-cloth hiss) were blind-judged pairwise against 3 decoys
(generic textbook, rinse-everything, vague lyric) by a judge not involved in
writing: the no-rinse towel draft won 10/10, 3-0 against the decoys. The judge
penalised bread, onion and lemon as beyond the listed at-hand tools, so the
mutation round used only pot, lid, spoon, bowl and towel. Five variants
(detail, failure check, compress, vent ending, narrator) plus the original
were blind-judged against the decoys: the detail variant won 8/8, 3-0 against
the decoys, and became the final entry.

Winning text (verbatim, 271 characters):

> 1. Set pot on cold wet towel 1 minute; never rinse—it wets grains and spreads smoke. 2. Spoon top two-thirds in shallow scoops to warm bowl, leaving crust plus 1 cm pale buffer. 3. Cover bowl with towel under lid 5 minutes to catch smoky steam, spoon-fluff, taste, serve.

## Why it won

It combines every quantified guard in three steps: a cold wet towel stops
further scorching, never rinsing protects the texture, spooning only the top
two-thirds over a 1 cm pale buffer keeps charred bits out, and a towel under
the lid catches smoky steam instead of condensing it back into the grains,
closing with spoon-fluffing and a taste check. No extra ingredient, gadget or
shopping trip is needed.

## Build / verification

Built locally in `~/workspace/makefun/entries/x-burnt-rice-rescue/` with four
files: `main.py` (stdlib only, ENTRY constant verbatim, docstring explaining
why the rescue works, asserts 1–280 characters and exactly three numbered
steps, writes `$MAKEFUN_OUTPUT_DIR/entry.txt` defaulting to `/output`, UTF-8,
no trailing newline, prints the entry), `README.md` (make.fun badges for this
slug and repo, final text, judge criteria, quality-gate record, run
instructions), `LICENSE` (MIT), and this `SESSION.md`.

Verified by running `main.py` with `MAKEFUN_OUTPUT_DIR` pointed at a temp
directory: output `entry.txt` is byte-identical to the winning text, 271
characters, exactly three steps, no trailing newline.
