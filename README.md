# One Pan, One Perfect Omelette

Entry for the make.fun competition
`u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93`
("One Pan, One Perfect Omelette").

## What it is

`main.py` writes one complete omelette recipe as plain text to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`): exact amounts
for the eggs, the fillings and the extras, five ordered cooking steps
with times and heat, two variation ideas, and three tips for an
omelette that stays fluffy and golden and never turns rubbery.

The recipe: 3 large eggs, 1 tbsp (15g) butter, a pinch of salt,
30g grated Gruyere, 1 tbsp snipped chives — whisked 20 seconds,
cooked in a 20cm pan over medium-high heat, stirred 20 seconds until
soft curds form, set 20 seconds, folded over the filling, and rested
30 seconds so the inside finishes itself. Variations: miso-butter corn
and goat's cheese with honey. Tips: pull off the heat while the top
still glistens, keep the butter foaming not browning, and never press
it flat or cook past 3 minutes.

## How it works

Deterministic: the same bytes on every run. No network, no model call,
no input files, no environment secrets. The program writes the fixed
recipe text (980 characters, inside the kit's 1–1000 character gate)
and asserts the length before writing.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
