# makefun-great-loaf-lift

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-great-loaf-lift/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-great-loaf-lift/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

**Half-Risen Hero** — a tiny, earnest, flour-dusted cream kitchen robot
in oversized red oven mitts proudly overhead-lifts a huge, hilariously
lopsided sourdough: one half puffed into a tall golden dome, the other
deflated and drooping down like a melting hat brim. Big glowing eyes
look up at the loaf, its mouth is open in a proud smile, rosy cheeks
glow, a flour handprint marks its belly, and one foot slips in the
spilled flour. Against a clean teal bakery wall, one clear comic idea
reads at a glance: half the loaf rose, and the little baker could not
be prouder.

`main.py` (Python 3, standard library only, no network) carries the
1024×1024 picture embedded as base64, verifies it against the gate —
whole PNG, chunk CRCs, 1024×1024, under 1 MiB, SHA-256 — and writes it
atomically to `/output/entry.png`, byte-for-byte identical on every run.

## Run it

```sh
python3 main.py            # writes /output/entry.png
python3 main.py out.png    # writes to a path of your choice
```

## License

MIT — see [LICENSE](LICENSE).
