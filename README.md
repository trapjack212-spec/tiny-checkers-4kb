# Tiny Checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/trapjack212-spec/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/trapjack212-spec/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 4 KB English draughts engine in Python (stdlib only) for the
make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, killer + history move ordering, quiescence through
forced captures, principal-variation search and late-move reduction,
under a fixed node budget per move — never a clock, never unseeded
randomness, so a replay plays the same moves. It plays the env
protocol (`POST /game`, `/move`, `/resign`) and implements the
OpenSpiel rules exactly: compulsory capture, multi-jump with the same
piece, crowning ends the move, 40-ply no-capture draw, 400-ply cap.

The readable source is `engine.py` (not committed); `main.py` is the
`makefun compress` packing of it.

Local practice trials (kit env, fixed node budget 8,000/move, depth
9–11 reached, ~200 s of the 360 s clock): trial-0 Elo 1060–1145 over
three runs, trial-1 Elo 949. Move generation differential-tested
against pydraughts on 19,724 random positions: 0 mismatches.

## License

MIT — see `LICENSE`.
