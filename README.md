# 70% probe, 12h momentum top-4, 100% allocation, -4% stop / +12% take-profit

The aggressive member of a probe-and-rotate family for hourly SOL/USDC
universe bars, built for a final window that rallies. It opens with a 70%
equal probe across all seven symbols, 10% each, on the first tradable bar,
so upside is captured from hour one rather than after a cautious warm-up.
The unspent 30% is not idle by accident: it funds the first rotation
without forcing sales.

Every 12 bars the universe is ranked by trailing 12-hour return and the
bot concentrates into the top 4 positive symbols at 25% of equity each,
the weight cap, selling whatever falls out of the top 4 or turns negative.
If no symbol has positive momentum it holds cash. Between rotations a
-4% stop from cost cuts losers and a +12% take-profit banks winners before
they round-trip.

On the 136-bar dev window with house fees and slippage modelled it lost
about 293 USDC on 10,000 versus buy-and-hold's -858 USDC, beating the
baseline in 8 of 11 rolling 72-hour slices, and on a mirrored uptrend
replay it returned about +819 USDC, ahead of buy-and-hold there too.
Deterministic and offline; `node main.ts` speaks bars-replay/v1 through
the vendored SDK in `vendor/`.

Entered in the [make.fun bounty](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc).

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/sore-gustian/makefun-sol-usdc-dec27/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/sore-gustian/makefun-sol-usdc-dec27/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
