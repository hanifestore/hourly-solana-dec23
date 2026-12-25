# Solstice Ledger Dec 23 — defensive core, oversold dip, strict trend

[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/hanifestore/hourly-solana-dec23/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/hanifestore/hourly-solana-dec23/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

Entry for the make.fun bounty
[Hourly Solana Trading Bot Challenge (Dec 23)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)
($2.03, top 5 paid, free entry). Node 22, `main.ts`, no dependencies beyond
the vendored `vendor/makefun-bars.ts` SDK from the official kit.

## The idea

The final window is the 72 hourly bars after entries close; only entries
beating the house buy-and-hold baseline qualify, ranked by net PnL, with at
least 8 trades and max drawdown at most 25%. Exposure is conditional:

- **40% defensive core** from the first tradable bar (SOL 10%, JITOSOL 8%,
  WETH 7%, RAY 6%, FARTCOIN/POPCAT/WIF 3% each) keeps some upside while a
  falling window bleeds less than a beta core.
- **Oversold dip:** SOL 18h ≤ −4.5% or 8h ≤ −4% with the last 2h no longer
  falling hard buys the three most oversold of FARTCOIN/POPCAT/WIF/RAY at
  18% of equity each. Exit all at +3.5% equity gain, −4.5% stop, +5% 6h SOL
  bounce, trailing giveback (+2% peak, 1.5% given back), or 48-bar time
  stop; 10-bar cooldown.
- **Strict trend:** SOL 12h ≥ +3.5% with at least 6 of 7 symbols up over 12h
  buys the top-3 12h performers at 24% each; exit when SOL 12h turns
  negative, on the stop, trailing giveback, or time stop.
- **Guardrail probe:** fewer than 8 orders by bar 36 buys 4% in each symbol
  and sells at bar 52, so the trade minimum holds in a flat window.

Parameters were chosen with a local simulator (10bps fee + 5bps slippage,
next-bar fills) over the dev window, its 72h slices, and 160 synthetic
down/chop/up/strong-up windows. Honest limit: in strongly rising synthetic
windows the bot stays net positive but below the fully invested baseline;
it is built to qualify in down/chop windows. Deterministic: no clock, no
randomness, no network.

## Dev-window result (kit grade-local, 136 hourly bars)

| | Net PnL (USDC) | Max drawdown | Trades |
|---|---|---|---|
| This bot | **−176.61** | **6.16%** | 17 |
| House buy-and-hold | −869.34 | 10.92% | 7 |

Margin over buy-and-hold on the dev window: **+692.73 USDC** (net −194.77
at 2x fees), 0 rejected orders, guardrails met, action log reproduced byte
for byte across two grade-local runs
(`2b2e4dcf0712ddc1511abdaa447889b92b052f435044ca98e703ebb06a0d6476`).
The dev window is a falling-regime guardrail/margin check, not a promise
about the forward final window.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
