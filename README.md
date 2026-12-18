# makefun-great-loaf-lift

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-great-loaf-lift/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-great-loaf-lift/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

**The Great Loaf Lift** — a tiny, earnest, flour-dusted kitchen robot in
oversized red oven mitts strains heroically under a comically oversized,
hilariously lopsided sourdough loaf held overhead. Its knees buckle, one
foot slips in the spilled flour, flour puffs around its feet — and its
determined, proud little face says it would do it all again. One clear
comic idea, readable at a glance: the trying is the picture.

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
