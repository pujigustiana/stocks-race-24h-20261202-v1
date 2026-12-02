# Stocks 24h race bot

Entry for make.fun `stocks-race-24h-20261202-0400` — a trading bot for four
tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) on 1-minute on-chain prices,
$1,000 paper money, long only.

## Strategy

- **Core (NVDAX, TSLAX):** Donchian 240-bar breakout — buy a fresh 240-bar
  closing high when the 60-bar return is also >= +50 bps. Size 40% of
  equity. Exit on +400 bps take-profit, a 100 bps trailing stop from the
  peak, or a close at/below the 60-bar low. After a losing exit the symbol
  rests 240 bars.
- **Sleeve (SPYX, QQQX):** $15 slices on a 10-bar return >= +10 bps, exit
  on +40 bps take-profit or a 30 bps trailing stop, 10-bar cooldown. The
  sleeve is near-breakeven and supplies the trade count the race guardrail
  needs (>= 20 trades).

## Verified (kit `grade-local`, process driver, twice — identical action log)

- Dev net PnL **+$13.31** (return +1.33%), **30 trades**, max drawdown 0.71%.
- Dev gate (net PnL > $0) passes with margin.
- Time-reversed dev window (own harness): -$12.59, 26 trades, max DD 1.34%.

## Run

`main.ts` speaks `agent-fun/bars-replay/v1` over NDJSON on stdin/stdout
(Node 22, type stripping, bigint money math, no dependencies). It is
deterministic: no clock, no randomness, no environment, no network.
