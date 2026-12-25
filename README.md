# Solstice Ledger — Hourly Solana Trading Bot Challenge (Dec 23)

[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/hanifestore/hourly-solana-dec23/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/hanifestore/hourly-solana-dec23/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

A deterministic Node 22 TypeScript bot for the make.fun bounty
[Hourly Solana Trading Bot Challenge (Dec 23)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)
($2.03 pool, top five paid, free entry). The only dependency is the
official kit SDK vendored at `vendor/makefun-bars.ts`.

## Strategy

Scoring uses the 72 hourly bars after entries close. Qualifying for a
prize means beating house buy-and-hold on net PnL while making at
least eight trades and keeping drawdown within 25%. The bot therefore
rests mostly in cash and spends only on confirmed setups:

- **Defensive core, 40%:** on the first tradable bar it buys SOL
  (10%), JITOSOL (8%), WETH (7%), RAY (6%) and 3% each of FARTCOIN,
  POPCAT and WIF. That keeps some upside without full beta.
- **Oversold dip sleeve:** SOL falling at least 4.5% in 18 hours, or
  4% in 8 hours, with the latest two hours no longer dropping hard,
  buys the three weakest of FARTCOIN, POPCAT, WIF and RAY at 18% of
  equity each.
- **Trend sleeve:** SOL rising at least 3.5% in 12 hours while six or
  more of the seven symbols are also up over 12 hours buys the three
  strongest symbols at 24% of equity each.
- **Exits:** dip profit-taking at a 3.5% equity gain; a 4.5% equity
  stop on either sleeve; a 5% six-hour SOL bounce ends the dip; SOL's
  12-hour return turning negative ends the trend; a trailing exit
  after a 2% peak gain gives back 1.5%; or a 48-bar time stop. Every
  exit is followed by ten quiet bars.
- **Trade-count probe:** if fewer than eight orders have gone out by
  bar 36, the bot buys 4% of every symbol and sells at bar 52.

This is a down/chop-regime design: it aims to qualify by losing less
than buy-and-hold when the final window falls or chops, accepting
that a strongly rising window leaves it positive but behind a fully
invested baseline. No clock, randomness, network, or environment is
read, so repeated runs produce identical action logs.

## Dev window (official kit, grade-local)

| Bot | Net PnL (USDC) | Max drawdown | Trades |
| --- | ---: | ---: | ---: |
| Solstice Ledger | -176.61 | 6.16% | 17 |
| House buy-and-hold | -869.34 | 10.92% | 7 |

That is a +692.73 USDC margin over buy-and-hold on the dev window
(-194.77 at double fees), with zero rejected orders and all
guardrails met. The dev window checks margin and guardrails in a
falling regime; it does not promise the forward final result.

## Reproduce

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
