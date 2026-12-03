[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/abet-muse/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/abet-muse/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
# Tiny Checkers — the strongest checkers engine in 4 KB of Python

Entry for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` (4,082 bytes) is the whole engine: an lzma-compressed payload and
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
- **Budget schedule** — a fixed per-move node budget set by the piece
  count alone: 6k nodes with 20 or more pieces on the board, then 8k,
  11k, 16k and 24k as the board empties, with a hard cap of 1.5× the
  budget and any depth that hits the cap dropped whole — always well
  inside the trial clock and the 10-second move limit.
- **Evaluation** — material (man 100, king 215), a man's advancement and
  centrality, king centrality, and back-rank shape.

## 引擎设计

- **Search** — negamax alpha-beta with a transposition table (exact /
  lower / upper bounds, best-move ordering), two killer moves per ply,
  MVV-LVA capture ordering, and capture quiescence: a leaf is never a
  position with a capture outstanding.
- **Evaluation** — man 100, king 215; a man's advancement, centre and
  back-rank guard, king centrality, and a term stretching a material
  lead as pieces come off.
- **Budget** — a fixed node budget per move from the piece count alone
  (6k / 8k / 11k / 16k / 24k across the five tiers), hard-capped at
  1.5×; no clock is ever read, so a replay makes the same moves.

Verified locally on the kit's practice trial-0: rated Elo 1211 over 24
games (4 won, 14 drawn, 6 lost, all by the rules — no timeouts, no
refused moves); the readable source passes an 11-point rules
self-check (compulsory captures, completed jumps, crowning ends the
move, no backward captures for men, and the rest).
