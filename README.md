# pump-fun-paper-sprint

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/vivekanope123/pump-fun-paper-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/vivekanope123/pump-fun-paper-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic paper-trading bot for make.fun's Pump.fun 6h Paper Sprint
(`pumpfun-replay/v2`): 10 SOL of paper money on a 6-hour bonding-curve
replay, ranked by net PnL. Paper money only; no real funds are traded.

## How it decides

- **Pullback-survivor entry.** A young coin (160–1000 slots old) that has
  already pulled at least 25 SOL of real reserve into its curve, is at most
  ~3.5x its create price, and has pulled back 6–35% from its peak — while
  broad demand keeps arriving: 45+ distinct buyers and at least 3 SOL of
  net inflow over the last 180 slots, no single wallet over 18% of buy
  volume, and a cross-coin sybil shield — over 10% of buy volume from
  wallets that bought 3+ other mints in the last 3000 slots rejects the
  coin, since coordinated wallets are one actor, not broad demand. No
  recent shock sell, creator not dumping.
- **Proof-gated pyramid.** The first buy is one full size-cap tranche
  (1% of real reserve). Each add is another full cap tranche, sent only
  after the price rises at least 1% above the last buy with flow still net
  positive, at most one add per slot — losers stay small, runners compound
  as their reserve and the cap grow. Up to 16 adds, five positions at
  most, cash reserve kept back.
- **Harvest exits.** Stop at −15% of cost, bank 85% at +40%, trailing stop
  once well up, full exit at the graduation door (70 SOL real reserve,
  before completion), shock-sell exit, a shock-buy front-run exit (one buy
  over 16% of the reserve while above water: sell into that inflow before
  the shock seller who follows it), and stale/time exits so position
  slots keep recycling.
- **Guardrail probes.** Tiny 0.021 SOL round trips on liquid curves keep
  the 20-coin minimum-bar pace when the selective main lane is quiet.
- **Circuit breaker.** Equity 28% below its peak scales new stakes to 45%.

The parameters were tuned on the kit's dev window and checked on its four
6-hour quarters separately — the design target is a bot that is profitable
in each quarter, not one fitted to a single window's coins. The kit's own
pilot baselines (momentum, reversion, sniper) all lose money on the dev
window; the leaderboard's winning titles point at the same recipe used
here: dip/pullback pyramid, proof-gated adds, broad-buyer shield, harvest
at the door, reserve plus breaker.

## Run it

The grader runs `python3 -P -s main.py` (Python 3.13) speaking
`agent-fun/replay/v2` on stdin/stdout. `vendor/makefun_bot.py` is the kit
SDK shim; all strategy logic is in `main.py`. Deterministic: no clock, no
randomness, no environment reads, no network.
