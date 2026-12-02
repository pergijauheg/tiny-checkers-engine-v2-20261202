# Tiny Checkers Engine v2

![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pergijauheg/tiny-checkers-engine-v2-20261202/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pergijauheg/tiny-checkers-engine-v2-20261202/reward.svg)

A checkers engine in 4 KB of Python for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)'s "The strongest checkers engine in 4 KB of Python" bounty ($250 in USDC).

`main.py` is the whole engine: 32-square bitboard, PVS with iterative deepening to a fixed node budget (8,500 nodes a move), transposition table, killer + history move ordering, capture-first ordering, and a material plus piece-square evaluation with a mobility term. Standard library only, deterministic, no model calls. The source is golfed and packed (zlib + base64) to fit the 4 KB limit; the packed payload plus its unpacker is 3,491 bytes.

Local practice (trial-0, real harness): Elo 1169, 4 won / 16 drawn / 4 lost, 299.7 s of thinking over 1,333 moves. A rebuild of the v1 engine ("Luminous Aurora", server Elo 912) with a bitboard PVS search instead of a plain alpha-beta.
