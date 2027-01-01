# Pin Pull Rescue

A pin-pull puzzle game set in a snowy house at night. Gold coins, hot coals, and water sit in chambers above a cold family — pull the pins in the right order to warm the stove, fill the bath, and get the gold to Mum without flooding anyone or melting the treasure.

**Play it live:** https://mohammed-anka.github.io/pin-pull-rescue-game/

## How to play

- **Tap a gold pin** to pull it out and release what's behind it.
- **Slide the blue route pins** to aim the flow left to the stove, right to the bath, or open both to drop straight down to Mum.
- Order matters: water cools red-hot coals into safe warm coals, but gold dropped on hot coals melts, and water aimed at Mum floods her.
- Three levels: *Bath & Treasure*, *Warm the Stove*, and *The Full House*, with a goal checklist, score, stars, hint, undo, and restart.

## Run it

The whole game is a single self-contained `index.html` — no build step and no dependencies. Open it in any browser, or serve the folder:

```bash
python3 -m http.server
```

Then visit http://localhost:8000.
