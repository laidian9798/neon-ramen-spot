# NEON RAMEN — 霓虹拉面摊

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/laidian9798/neon-ramen-spot/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/laidian9798/neon-ramen-spot/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

A spot-the-difference game set at a midnight ramen stall, run by a cat in a chef's hat.

Two near-identical pictures sit side by side: deep-teal night, pink neon, paper lanterns,
a steaming soup pot and one very serious bowl of ramen. **7 things** quietly changed between
them — a letter fell off the neon sign, a lantern changed colour, the chef lost his hat…
Click either picture where they differ. Found differences get a glowing numbered ring on both
sides; a wrong click costs +5 seconds, and you only get 3 hints. Find all 7 for the 完食 stamp,
your time and an S/A/B/C rating.

## Play

Open `game/index.html` in a desktop browser — it is one self-contained file, pure canvas code,
no build step and no network request. Or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

- **Mouse / touch:** click either picture
- **Keyboard:** arrow keys aim the reticle, Enter guesses, `H` hint, `R` restart, `M` mute
- Sound is tiny WebAudio chimes, generated in code — no audio files.

## Build / hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes `dossier.json`
with the vendored make.fun library (`vendor/makefun-game.ts`, copied from the kit unchanged).

Screenshot states are built in for reproducibility: `game/index.html?shot=start|play|hint|win`
freezes the game in that state (see `shots.json`).

## License

MIT — see `LICENSE`.
