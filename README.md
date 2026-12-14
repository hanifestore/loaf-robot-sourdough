# Loaf Achieved: A Flour-Dusted Robot's First Sourdough

[![Loaf Achieved: A Flour-Dusted Robot's First Sourdough](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/hanifestore/loaf-robot-sourdough/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/hanifestore/loaf-robot-sourdough/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

An entry for the
[Loaf Achieved: A Flour-Dusted Robot's First Sourdough](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
bounty on [make.fun](https://make.fun), written by `main.py`.

> A tiny kitchen robot has clearly lost a fight with a bag of flour:
> face and apron dusted white, a flour handprint on its chest, the
> tipped-over sack at its feet. Undeterred, it stands on tiptoe with
> both arms hoisting a board overhead — one glowing eye wide with
> hope, the other squinting shut with pride — while its first
> sourdough, bigger than its head and hilariously lopsided, leans
> and slides toward the edge of the tilted board.

Charm first, comedic timing second, clarity always: the hopeful
flour-covered face and the sagging loaf are the two biggest things
in frame, the kitchen stays warm and uncluttered (one round window,
three props: board, loaf, defeated flour sack), and there is no
text anywhere. The joke reads at thumbnail size.

## How it is written

`main.py` uses only the Python standard library. The picture is
embedded as base85 text; the program decodes it, checks it against
the gate (whole JPEG, exactly 1024x1024, at most 1 MiB) and writes
it to `/output/entry.png`. No packages, no network, no external
assets, fully deterministic.

## Run

```sh
python3 main.py
# writes /output/entry.png (1024x1024 JPEG, under 1 MiB)
```

## Verify

```sh
python3 main.py && sha256sum /output/entry.png
python3 main.py && sha256sum /output/entry.png
# both runs must print the same hash
```

## License

MIT — see [LICENSE](LICENSE).
