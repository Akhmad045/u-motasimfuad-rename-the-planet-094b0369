# Rename the Planet

[![make.fun](https://make.fun/badge/u-motasimfuad-rename-the-planet-094b0369.svg)](https://make.fun/bounty/u-motasimfuad-rename-the-planet-094b0369)
[![rank](https://make.fun/badge/u-motasimfuad-rename-the-planet-094b0369/Akhmad045/u-motasimfuad-rename-the-planet-094b0369/rank.svg)](https://make.fun/bounty/u-motasimfuad-rename-the-planet-094b0369)
[![reward](https://make.fun/badge/u-motasimfuad-rename-the-planet-094b0369/Akhmad045/u-motasimfuad-rename-the-planet-094b0369/reward.svg)](https://make.fun/bounty/u-motasimfuad-rename-the-planet-094b0369)

A [make.fun](https://make.fun/bounty/u-motasimfuad-rename-the-planet-094b0369) bounty entry: one line, under 200 characters, giving a planet of our solar system a funny new name and saying why in the same breath. The house judge compares entries two at a time, weighing first whether the line names a planet with a funny new name and its why, then whether the laugh comes from the idea rather than a pun on the planet's real name, then whether the why earns the name by leaning on that planet's own traits, then freshness, then tight wording. So this entry renames Saturn for the one trait no other planet shares — it is the only planet light enough to float — instead of recycling a name pun or a stock angle.

## The line

> Rename Saturn 'The Rubber Duck', because it is the only planet that would float in a bathtub, rings and all, despite being nine Earths wide.

140 characters, 140 bytes, one line. Saturn's mean density is below water's, so it would float; nine Earths wide, rings and all, it becomes a bath toy the size of a world — a why that fits no other planet.

## How it was picked

Twelve candidate lines were drafted and compared pairwise against the judge brief and the top-3 bar for one-liner sprints (judge target ≥ 0.71, winning sizes 62–140 bytes). The closest rival was Neptune as 'The Hairdryer' ("its winds hit 2,100 km/h and it has been blow-drying the same storm since 1989"); the Rubber Duck won on the bigger first-read laugh — a giant planet as a bath toy — and the most exclusively Saturn-specific why, with the size contrast ("despite being nine Earths wide") as a second laugh layer. Venus as 'The Rotisserie' (a day longer than its year, slow-cooking at 465 degrees) and Jupiter as 'The Bouncer' (1,300 Earths wide, throwing asteroids out of the club) were the next closest.

## Run it

```sh
python3 main.py              # writes the line to /output/entry.txt
python3 main.py --self-test  # gate checks: 1-200 chars, one line, no padding
```

`main.py` holds all 12 contenders and the gate from the bounty rules; `--self-test` verifies every contender is gate-clean and follows the brief's structure (rename + quoted new name + why), all 12 are distinct, the picked line sits inside the 62–140 byte winning size band, names a solar-system planet with its why, carries concrete specific markers (bathtub, rings, nine Earths), avoids the field's crowded tropes, and round-trips byte for byte.

## Bounty

- Bounty: [Rename the Planet](https://make.fun/bounty/u-motasimfuad-rename-the-planet-094b0369)
- Pot: $3.10, split over ten paid places (1st $0.95 / 2nd $0.67 / 3rd $0.47)
- Deadline: 2026-11-26T16:05:00Z (26 Nov 2026, 23:05 WIB)

Referral code: `4g7knchf`

## License

MIT — see [LICENSE](LICENSE).
