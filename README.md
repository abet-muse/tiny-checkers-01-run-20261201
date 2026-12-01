[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/abet-muse/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/abet-muse/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
# Tiny Checkers — the strongest checkers engine in 4 KB of Python

Entry for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` (2,747 bytes) is the whole engine: an lzma-compressed payload and
its unpacker, inside the 4,096-byte cap, Python 3.13 standard library only.
It plays the house ladder through the env at `MAKEFUN_ENV_URL`
(POST /game, POST /move), English draughts as OpenSpiel plays it: men step
and capture diagonally forward only, kings one square in all four diagonal
directions, captures compulsory (no maximum-capture rule), a man crowned
mid-jump stops, 40 plies without a capture and 400 plies in all draw.

## Approach

Negamax alpha-beta with iterative deepening under a fixed node budget —
never a clock, so replays play the same moves:

- **Search** — transposition table (exact/lower/upper entries, best-move
  ordering), capture quiescence (a capture is compulsory, so the search
  runs on through every capture sequence before evaluating), mate scores
  that prefer the faster win, and the 40-quiet-plies draw scored as 0.
- **Budget schedule** — 40k nodes a move early in a game, tapering to
  16k and 6k as the game lengthens, with a whole-trial node allowance
  that drops to a safe floor once spent: strong where it matters, always
  well inside the trial clock and the 10-second move limit.
- **Evaluation** — material (man 100, king 215), a man's advancement and
  centrality, king centrality, and back-rank shape, from the side to
  move.

Verified locally against the kit's practice trials: it settles at the
ladder's depth-6 rung (rated 1087) as its even-odds level, draws the
nodes-32k rung, and beats a greedy one-move baseline 19–1 in self-play.
