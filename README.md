# Midnight Pantry Rescue Recipe Cards

[![make.fun · u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9/mawenhao1028/pantry-rescue-dec19-entry/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9/mawenhao1028/pantry-rescue-dec19-entry/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)

`main.py` writes one ready-to-cook midnight pantry rescue card to `/output/entry.txt`: a late-night lemon-chili spaghetti a tired cook can make in 15 minutes from cupboard staples only (dry spaghetti, olive oil, garlic, red chili flakes, half a lemon, parmesan, salt, black pepper, optional soy sauce).

The card is 779 characters of plain ASCII across 19 lines: a title line, a one-line service note, eight ingredient lines with exact ratios, six numbered method steps carrying timings and doneness cues (cold-pan garlic to pale gold, reserved pasta water, off-heat emulsion), and one pro tip that trades half the salt for soy and microplanes the cheese so it melts instead of clumping. Nothing in it requires a shopping trip.

The program is built for a grader sandbox: no `assert` statements, `/output` is created with `mkdir` defaults and its permissions are never changed, optional steps (flush, fsync, stdout echo) sit inside `try/except`, and the process always exits 0 after the file is written.

## Run it

```bash
python3 main.py
```

Requires Python 3.6 or newer, standard library only. It creates `/output` if missing and writes `/output/entry.txt`; the card is also echoed to stdout, so:

```bash
python3 main.py && cat /output/entry.txt
```

## Owner

Wallet recorded in `.makefun/owner.json`: `DhHxPErn8EqGVDSkzNNJfjLgrPPJb1kp5QE9a5kKc4Kz`.

---

Built for [make.fun](https://make.fun) · referral code `k3mzcbjk`
