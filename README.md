# Connect 4

[![Built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)
[![Games](https://img.shields.io/badge/games-2%2C000-lightgrey)](matches.json)
[![Moves](https://img.shields.io/badge/moves-47%2C708-black)](verify.kujo)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

Blitz plays to attack. Ghost plays to block. Give them the same opening, swap who goes first, and see which strategy wins.

**Blitz won by 55 games.** The video replays all 2,000 games from the [move log](matches.json).

https://github.com/user-attachments/assets/86315fbf-7843-417f-88f1-e31859255da7

[Download the original MP4](https://raw.githubusercontent.com/kujolang/kujo/ecfc319bc3d2078f854b26ef67ccc7bc414b5150/media/kujo-duel/connect-4/Connect-4.mp4) · [Captions](media/captions.srt) · [Transcript](media/transcript.txt)

## Run the tournament

Install [Kujo](https://github.com/kujolang/kujo). We used version 1.11.0. The simulation and verifier run locally with no other dependencies.

```sh
git clone https://github.com/kujolang/connect-4.git
cd connect-4
kujo run duel.kujo > replay.json
cmp matches.json replay.json
kujo run verify.kujo
```

`cmp` prints nothing when the files match. [The verifier](verify.kujo) rebuilds the boards in `matches.json` without calling either bot. It checks each drop, rejects moves after a win, checks the opening pairs and counts the results.

| Blitz wins | Ghost wins | Draws | Moves |
|---:|---:|---:|---:|
| 957 | 902 | 141 | 47,708 |

## How the bots choose a move

[The engine](duel.kujo) checks every column with room for another piece. Both bots take an immediate win first. Otherwise, they block an immediate threat when they can.

For other moves, the engine counts the pieces a drop would connect horizontally, vertically and along both diagonals. It squares each line length and adds the four scores. It does this once for the bot and once for its opponent.

| Bot | Score |
|---|---|
| Blitz | 3 × attack + block |
| Ghost | attack + 3 × block |

Ties go to the first column in the search order, starting in the center and working outward. Neither bot calls a model or searches a tree of future moves.

## Why play each opening twice?

The starting player won 1,034 games. To give each bot the same chances to open, the program uses 1,000 distinct sequences of four scripted drops. It plays each sequence twice, once with Blitz first and once with Ghost first. The bots choose every move after those four.

In the [log](matches.json), `first` and `winner` use 1 for Blitz and 2 for Ghost. A winner of 0 means a draw. Each entry in `moves` is a column from 0 on the left to 6 on the right.

## Try a different strategy

Change the weights in `play` in [duel.kujo](duel.kujo). Keep the openings fixed so you can compare the results. Run the tournament again and save the new log separately.

[MIT license](LICENSE) · [Original tournament and film](https://github.com/kujolang/kujo/tree/ecfc319bc3d2078f854b26ef67ccc7bc414b5150/media/kujo-duel/connect-4)
