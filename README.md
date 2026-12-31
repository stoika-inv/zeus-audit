# Zeus — Public Audit Trail

US/EU large-cap quality rotation strategy · **forward paper test from 2026-04-16** · review **2026-10-16** (6 months min).

**0 client capital deployed.** All snapshots below are forward paper test on real-time market data with frozen parameters. No broker capital is at risk.

## What this proves

- **SHA-256 integrity hashes** verify the strategy engine files have not changed since genesis.
- **Drift reports** show forward-paper performance vs backtest expected range, calibrated by Harvey-Liu 2015 non-linear haircut.
- **Daily snapshots** are append-only commits — every line in the table below is a separate cron run.

## What this never publishes

- Strategy parameters (slot count, hold weeks, pacing, RSI thresholds, EMA lengths, sector caps)
- BUY/SELL signal names or types
- Scoring formula thresholds (V11.2 score gates, conviction flags)
- Frozen universe list (the 68 stocks)
- Anything that would let someone replicate the strategy from this repo

## Reference claims (source: claims_sheet.md authoritative)

- Backtest 19y CORE 2007-2026 : CAGR **+27.47%** · Sharpe **1.51** · Calmar 1.24 · MaxDD -22.21% · 495 trades
- Backtest 11y MODERN 2015-2026 : CAGR +24.85% · Sharpe 1.41 (proxy for live regime)
- Backtest 31y FULL 1995-2026 : CAGR +20.99% · Sharpe 1.20 (long-term stress, includes survivorship bias caveat pre-2005)
- Live expected (Harvey-Liu 2015 haircut, discount 0.90) : CAGR **22-23%** · Sharpe 1.30-1.40
- α FF5+MOM : +19.08%, t=+5.23, p<0.0001 (Newey-West HAC)
- DSR Bailey-de Prado 2014 : 0.9998
- Walk-forward 24 folds : 17/24 GREEN
- MC 1000 seeds : Sharpe IC95 [1.12, 1.91]

## Review rule

`review = max(2026-10-16, n_trades_closed_live ≥ 10)` — first GO/NO-GO capital deployment decision requires 6 months calendar AND ≥10 closed trades (statistical power requirement, DSR Bailey-de Prado).

## Disclaimer

Educational analytics tool. **Not investment advice.** Past performance does not guarantee future results. Forward paper test means no client capital is deployed; the strategy tracks real market data with frozen parameters for transparency and academic rigor. Live execution introduces additional friction (slippage, taxes, behavioral factors) not fully captured in backtest. Consult a licensed financial advisor before any investment decision.

---

## Snapshots index

| Date | Git SHA | Files hashed | Drift file | Portfolio state |
|------|---------|-------------|------------|----------------|
| 2026-04-18 | `4299e4ca` | 4/4 frozen | [drift](2026-04-18_drift_report.json) | [state](2026-04-18_portfolio_state.json) |
| 2026-04-20 | `08eb86b4` | 4/4 frozen | [drift](2026-04-20_drift_report.json) | [state](2026-04-20_portfolio_state.json) |
| 2026-04-21 | `9eba0319` | 4/4 frozen | [drift](2026-04-21_drift_report.json) | [state](2026-04-21_portfolio_state.json) |
| 2026-04-22 | `2cf2c42f` | 4/4 frozen | [drift](2026-04-22_drift_report.json) | [state](2026-04-22_portfolio_state.json) |
| 2026-04-24 | `909f22de` | 4/4 frozen | [drift](2026-04-24_drift_report.json) | [state](2026-04-24_portfolio_state.json) |
| 2026-04-26 | `393af8b3` | 4/4 frozen | [drift](2026-04-26_drift_report.json) | [state](2026-04-26_portfolio_state.json) |
| 2026-04-27 | `eddd9638` | 4/4 frozen | [drift](2026-04-27_drift_report.json) | [state](2026-04-27_portfolio_state.json) |
| 2026-04-28 | `ab91fa24` | 4/4 frozen | [drift](2026-04-28_drift_report.json) | [state](2026-04-28_portfolio_state.json) |
| 2026-04-30 | `2ce27ea9` | 4/4 frozen | [drift](2026-04-30_drift_report.json) | [state](2026-04-30_portfolio_state.json) |
| 2026-05-02 | `06793a63` | 4/4 frozen | [drift](2026-05-02_drift_report.json) | [state](2026-05-02_portfolio_state.json) |
| 2026-05-03 | `e5a10c70` | 4/4 frozen | [drift](2026-05-03_drift_report.json) | [state](2026-05-03_portfolio_state.json) |
| 2026-05-04 | `c10663c3` | 4/4 frozen | [drift](2026-05-04_drift_report.json) | [state](2026-05-04_portfolio_state.json) |
| 2026-05-05 | `bf643a57` | 4/4 frozen | [drift](2026-05-05_drift_report.json) | [state](2026-05-05_portfolio_state.json) |
| 2026-05-07 | `57191ed4` | 4/4 frozen | [drift](2026-05-07_drift_report.json) | [state](2026-05-07_portfolio_state.json) |
| 2026-05-09 | `a6de4eac` | 4/4 frozen | [drift](2026-05-09_drift_report.json) | [state](2026-05-09_portfolio_state.json) |
| 2026-05-11 | `1b239c45` | 4/4 frozen | [drift](2026-05-11_drift_report.json) | [state](2026-05-11_portfolio_state.json) |
| 2026-05-12 | `2f83e954` | 4/4 frozen | [drift](2026-05-12_drift_report.json) | [state](2026-05-12_portfolio_state.json) |
| 2026-05-13 | `ec67f2e1` | 4/4 frozen | [drift](2026-05-13_drift_report.json) | [state](2026-05-13_portfolio_state.json) |
| 2026-05-14 | `3fe926ee` | 4/4 frozen | [drift](2026-05-14_drift_report.json) | [state](2026-05-14_portfolio_state.json) |
| 2026-05-16 | `3fe926ee` | 4/4 frozen | [drift](2026-05-16_drift_report.json) | [state](2026-05-16_portfolio_state.json) |
| 2026-05-17 | `3fe926ee` | 4/4 frozen | [drift](2026-05-17_drift_report.json) | [state](2026-05-17_portfolio_state.json) |
| 2026-05-18 | `f2889d90` | 4/4 frozen | [drift](2026-05-18_drift_report.json) | [state](2026-05-18_portfolio_state.json) |
| 2026-05-19 | `0e1443de` | 4/4 frozen | [drift](2026-05-19_drift_report.json) | [state](2026-05-19_portfolio_state.json) |
| 2026-05-20 | `68b373d2` | 4/4 frozen | [drift](2026-05-20_drift_report.json) | [state](2026-05-20_portfolio_state.json) |
| 2026-05-21 | `cb3440d4` | 4/4 frozen | [drift](2026-05-21_drift_report.json) | [state](2026-05-21_portfolio_state.json) |
| 2026-05-22 | `aedd0c5c` | 4/4 frozen | [drift](2026-05-22_drift_report.json) | [state](2026-05-22_portfolio_state.json) |
| 2026-05-24 | `aedd0c5c` | 4/4 frozen | [drift](2026-05-24_drift_report.json) | [state](2026-05-24_portfolio_state.json) |
| 2026-05-25 | `b9d5f843` | 4/4 frozen | [drift](2026-05-25_drift_report.json) | [state](2026-05-25_portfolio_state.json) |
| 2026-05-26 | `9cac989b` | 4/4 frozen | [drift](2026-05-26_drift_report.json) | [state](2026-05-26_portfolio_state.json) |
| 2026-05-27 | `c8a13ac2` | 4/4 frozen | [drift](2026-05-27_drift_report.json) | [state](2026-05-27_portfolio_state.json) |
| 2026-05-28 | `7beed562` | 4/4 frozen | [drift](2026-05-28_drift_report.json) | [state](2026-05-28_portfolio_state.json) |
| 2026-05-30 | `7beed562` | 4/4 frozen | [drift](2026-05-30_drift_report.json) | [state](2026-05-30_portfolio_state.json) |
| 2026-05-31 | `5c4b7948` | 4/4 frozen | [drift](2026-05-31_drift_report.json) | [state](2026-05-31_portfolio_state.json) |
| 2026-06-01 | `e82a043a` | 4/4 frozen | [drift](2026-06-01_drift_report.json) | [state](2026-06-01_portfolio_state.json) |
| 2026-06-02 | `3ecedd45` | 4/4 frozen | [drift](2026-06-02_drift_report.json) | [state](2026-06-02_portfolio_state.json) |
| 2026-06-03 | `a075f7b6` | 4/4 frozen | [drift](2026-06-03_drift_report.json) | [state](2026-06-03_portfolio_state.json) |
| 2026-06-04 | `a075f7b6` | 4/4 frozen | [drift](2026-06-04_drift_report.json) | [state](2026-06-04_portfolio_state.json) |
| 2026-06-05 | `c3b95971` | 4/4 frozen | [drift](2026-06-05_drift_report.json) | [state](2026-06-05_portfolio_state.json) |
| 2026-06-08 | `887e92b7` | 4/4 frozen | [drift](2026-06-08_drift_report.json) | [state](2026-06-08_portfolio_state.json) |
| 2026-06-10 | `fed8eb3d` | 4/4 frozen | [drift](2026-06-10_drift_report.json) | [state](2026-06-10_portfolio_state.json) |
| 2026-06-11 | `9ff0ba38` | 4/4 frozen | [drift](2026-06-11_drift_report.json) | [state](2026-06-11_portfolio_state.json) |
| 2026-06-12 | `d74f415e` | 4/4 frozen | [drift](2026-06-12_drift_report.json) | [state](2026-06-12_portfolio_state.json) |
| 2026-06-15 | `dd0ddbfe` | 4/4 frozen | [drift](2026-06-15_drift_report.json) | [state](2026-06-15_portfolio_state.json) |
| 2026-06-17 | `cf864984` | 4/4 frozen | [drift](2026-06-17_drift_report.json) | [state](2026-06-17_portfolio_state.json) |
| 2026-06-18 | `5d56be1c` | 4/4 frozen | [drift](2026-06-18_drift_report.json) | [state](2026-06-18_portfolio_state.json) |
| 2026-06-20 | `ac53105c` | 4/4 frozen | [drift](2026-06-20_drift_report.json) | [state](2026-06-20_portfolio_state.json) |
| 2026-06-22 | `ac53105c` | 4/4 frozen | [drift](2026-06-22_drift_report.json) | [state](2026-06-22_portfolio_state.json) |
| 2026-06-23 | `a1f315e1` | 4/4 frozen | [drift](2026-06-23_drift_report.json) | [state](2026-06-23_portfolio_state.json) |
| 2026-06-24 | `4e822e98` | 4/4 frozen | [drift](2026-06-24_drift_report.json) | [state](2026-06-24_portfolio_state.json) |
| 2026-06-25 | `ce388a03` | 4/4 frozen | [drift](2026-06-25_drift_report.json) | [state](2026-06-25_portfolio_state.json) |
| 2026-06-27 | `0660064b` | 4/4 frozen | [drift](2026-06-27_drift_report.json) | [state](2026-06-27_portfolio_state.json) |
| 2026-06-29 | `6d30f88f` | 4/4 frozen | [drift](2026-06-29_drift_report.json) | [state](2026-06-29_portfolio_state.json) |
| 2026-06-30 | `b69bdf11` | 4/4 frozen | [drift](2026-06-30_drift_report.json) | [state](2026-06-30_portfolio_state.json) |
| 2026-07-01 | `7749a6d8` | 4/4 frozen | [drift](2026-07-01_drift_report.json) | [state](2026-07-01_portfolio_state.json) |
| 2026-07-02 | `da9c75a9` | 4/4 frozen | [drift](2026-07-02_drift_report.json) | [state](2026-07-02_portfolio_state.json) |
| 2026-07-04 | `2601825f` | 4/4 frozen | [drift](2026-07-04_drift_report.json) | [state](2026-07-04_portfolio_state.json) |
| 2026-07-06 | `63270e96` | 4/4 frozen | [drift](2026-07-06_drift_report.json) | [state](2026-07-06_portfolio_state.json) |
| 2026-07-07 | `63270e96` | 4/4 frozen | [drift](2026-07-07_drift_report.json) | [state](2026-07-07_portfolio_state.json) |
| 2026-07-08 | `ff55ff35` | 4/4 frozen | [drift](2026-07-08_drift_report.json) | [state](2026-07-08_portfolio_state.json) |
| 2026-07-10 | `5e142d79` | 4/4 frozen | [drift](2026-07-10_drift_report.json) | [state](2026-07-10_portfolio_state.json) |
| 2026-07-13 | `a57bd3ca` | 4/4 frozen | [drift](2026-07-13_drift_report.json) | [state](2026-07-13_portfolio_state.json) |
| 2026-07-15 | `d6fdbab7` | 4/4 frozen | [drift](2026-07-15_drift_report.json) | [state](2026-07-15_portfolio_state.json) |
| 2026-07-16 | `68403123` | 4/4 frozen | [drift](2026-07-16_drift_report.json) | [state](2026-07-16_portfolio_state.json) |
| 2026-07-17 | `211841ad` | 4/4 frozen | [drift](2026-07-17_drift_report.json) | [state](2026-07-17_portfolio_state.json) |
| 2026-07-19 | `8c96b1ea` | 4/4 frozen | [drift](2026-07-19_drift_report.json) | [state](2026-07-19_portfolio_state.json) |
| 2026-07-20 | `8a8273a2` | 4/4 frozen | [drift](2026-07-20_drift_report.json) | [state](2026-07-20_portfolio_state.json) |
| 2026-07-21 | `5ea8abd5` | 4/4 frozen | [drift](2026-07-21_drift_report.json) | [state](2026-07-21_portfolio_state.json) |
| 2026-07-22 | `f920b8e9` | 4/4 frozen | [drift](2026-07-22_drift_report.json) | [state](2026-07-22_portfolio_state.json) |
| 2026-07-24 | `3c833788` | 4/4 frozen | [drift](2026-07-24_drift_report.json) | [state](2026-07-24_portfolio_state.json) |
| 2026-07-25 | `50a2b9ef` | 4/4 frozen | [drift](2026-07-25_drift_report.json) | [state](2026-07-25_portfolio_state.json) |
| 2026-07-27 | `132891e7` | 4/4 frozen | [drift](2026-07-27_drift_report.json) | [state](2026-07-27_portfolio_state.json) |
| 2026-07-28 | `6e2c58ce` | 4/4 frozen | [drift](2026-07-28_drift_report.json) | [state](2026-07-28_portfolio_state.json) |
| 2026-07-29 | `1f5e2932` | 4/4 frozen | [drift](2026-07-29_drift_report.json) | [state](2026-07-29_portfolio_state.json) |
| 2026-07-30 | `9e87f543` | 4/4 frozen | [drift](2026-07-30_drift_report.json) | [state](2026-07-30_portfolio_state.json) |
| 2026-07-31 | `c444182d` | 4/4 frozen | [drift](2026-07-31_drift_report.json) | [state](2026-07-31_portfolio_state.json) |
| 2026-08-04 | `3920e1be` | 4/4 frozen | [drift](2026-08-04_drift_report.json) | [state](2026-08-04_portfolio_state.json) |
| 2026-08-05 | `4305e0da` | 4/4 frozen | [drift](2026-08-05_drift_report.json) | [state](2026-08-05_portfolio_state.json) |
| 2026-08-06 | `c732b1a6` | 4/4 frozen | [drift](2026-08-06_drift_report.json) | [state](2026-08-06_portfolio_state.json) |
| 2026-08-07 | `e2d2c5ac` | 4/4 frozen | [drift](2026-08-07_drift_report.json) | [state](2026-08-07_portfolio_state.json) |
| 2026-08-10 | `c03eaeb6` | 4/4 frozen | [drift](2026-08-10_drift_report.json) | [state](2026-08-10_portfolio_state.json) |
| 2026-08-11 | `5f82921e` | 4/4 frozen | [drift](2026-08-11_drift_report.json) | [state](2026-08-11_portfolio_state.json) |
| 2026-08-13 | `c7b512fb` | 4/4 frozen | [drift](2026-08-13_drift_report.json) | [state](2026-08-13_portfolio_state.json) |
| 2026-08-14 | `6e3516ce` | 4/4 frozen | [drift](2026-08-14_drift_report.json) | [state](2026-08-14_portfolio_state.json) |
| 2026-08-17 | `79f00226` | 4/4 frozen | [drift](2026-08-17_drift_report.json) | [state](2026-08-17_portfolio_state.json) |
| 2026-08-18 | `5786195b` | 4/4 frozen | [drift](2026-08-18_drift_report.json) | [state](2026-08-18_portfolio_state.json) |
| 2026-08-19 | `869ca46b` | 4/4 frozen | [drift](2026-08-19_drift_report.json) | [state](2026-08-19_portfolio_state.json) |
| 2026-08-20 | `3e10818c` | 4/4 frozen | [drift](2026-08-20_drift_report.json) | [state](2026-08-20_portfolio_state.json) |
| 2026-08-21 | `3e10818c` | 4/4 frozen | [drift](2026-08-21_drift_report.json) | [state](2026-08-21_portfolio_state.json) |
| 2026-08-24 | `41490444` | 4/4 frozen | [drift](2026-08-24_drift_report.json) | [state](2026-08-24_portfolio_state.json) |
| 2026-08-25 | `bb723ad5` | 4/4 frozen | [drift](2026-08-25_drift_report.json) | [state](2026-08-25_portfolio_state.json) |
| 2026-08-26 | `4508db4d` | 4/4 frozen | [drift](2026-08-26_drift_report.json) | [state](2026-08-26_portfolio_state.json) |
| 2026-08-27 | `9d656156` | 4/4 frozen | [drift](2026-08-27_drift_report.json) | [state](2026-08-27_portfolio_state.json) |
| 2026-08-28 | `c536df5c` | 4/4 frozen | [drift](2026-08-28_drift_report.json) | [state](2026-08-28_portfolio_state.json) |
| 2026-08-31 | `58842de6` | 4/4 frozen | [drift](2026-08-31_drift_report.json) | [state](2026-08-31_portfolio_state.json) |
| 2026-09-01 | `2cc9f80d` | 4/4 frozen | [drift](2026-09-01_drift_report.json) | [state](2026-09-01_portfolio_state.json) |
| 2026-09-02 | `6f4c8e50` | 4/4 frozen | [drift](2026-09-02_drift_report.json) | [state](2026-09-02_portfolio_state.json) |
| 2026-09-03 | `53e6052b` | 4/4 frozen | [drift](2026-09-03_drift_report.json) | [state](2026-09-03_portfolio_state.json) |
| 2026-09-04 | `f9cd0640` | 4/4 frozen | [drift](2026-09-04_drift_report.json) | [state](2026-09-04_portfolio_state.json) |
| 2026-09-06 | `51c7119f` | 4/4 frozen | [drift](2026-09-06_drift_report.json) | [state](2026-09-06_portfolio_state.json) |
| 2026-09-07 | `a1760a4a` | 4/4 frozen | [drift](2026-09-07_drift_report.json) | [state](2026-09-07_portfolio_state.json) |
| 2026-09-08 | `0d9152d4` | 4/4 frozen | [drift](2026-09-08_drift_report.json) | [state](2026-09-08_portfolio_state.json) |
| 2026-09-09 | `05635660` | 4/4 frozen | [drift](2026-09-09_drift_report.json) | [state](2026-09-09_portfolio_state.json) |
| 2026-09-10 | `47226392` | 4/4 frozen | [drift](2026-09-10_drift_report.json) | [state](2026-09-10_portfolio_state.json) |
| 2026-09-14 | `7e4a02ed` | 4/4 frozen | [drift](2026-09-14_drift_report.json) | [state](2026-09-14_portfolio_state.json) |
| 2026-09-16 | `0d8977ba` | 4/4 frozen | [drift](2026-09-16_drift_report.json) | [state](2026-09-16_portfolio_state.json) |
| 2026-09-17 | `ade5ab2a` | 4/4 frozen | [drift](2026-09-17_drift_report.json) | [state](2026-09-17_portfolio_state.json) |
| 2026-09-18 | `f8c192c6` | 4/4 frozen | [drift](2026-09-18_drift_report.json) | [state](2026-09-18_portfolio_state.json) |
| 2026-09-19 | `2f19d708` | 4/4 frozen | [drift](2026-09-19_drift_report.json) | [state](2026-09-19_portfolio_state.json) |
| 2026-09-22 | `c7aac554` | 4/4 frozen | [drift](2026-09-22_drift_report.json) | [state](2026-09-22_portfolio_state.json) |
| 2026-09-23 | `f6431949` | 4/4 frozen | [drift](2026-09-23_drift_report.json) | [state](2026-09-23_portfolio_state.json) |
| 2026-09-24 | `f6431949` | 4/4 frozen | [drift](2026-09-24_drift_report.json) | [state](2026-09-24_portfolio_state.json) |
| 2026-09-25 | `6f13cf2e` | 4/4 frozen | [drift](2026-09-25_drift_report.json) | [state](2026-09-25_portfolio_state.json) |
| 2026-09-26 | `b82dbe0d` | 4/4 frozen | [drift](2026-09-26_drift_report.json) | [state](2026-09-26_portfolio_state.json) |
| 2026-09-27 | `aaad80da` | 4/4 frozen | [drift](2026-09-27_drift_report.json) | [state](2026-09-27_portfolio_state.json) |
| 2026-09-29 | `ce4ba0aa` | 4/4 frozen | [drift](2026-09-29_drift_report.json) | [state](2026-09-29_portfolio_state.json) |
| 2026-09-30 | `517b18c7` | 4/4 frozen | [drift](2026-09-30_drift_report.json) | [state](2026-09-30_portfolio_state.json) |
| 2026-10-01 | `5be57dd5` | 4/4 frozen | [drift](2026-10-01_drift_report.json) | [state](2026-10-01_portfolio_state.json) |
| 2026-10-02 | `5787af06` | 4/4 frozen | [drift](2026-10-02_drift_report.json) | [state](2026-10-02_portfolio_state.json) |
| 2026-10-03 | `65b7f6ee` | 4/4 frozen | [drift](2026-10-03_drift_report.json) | [state](2026-10-03_portfolio_state.json) |
| 2026-10-06 | `72e2e155` | 4/4 frozen | [drift](2026-10-06_drift_report.json) | [state](2026-10-06_portfolio_state.json) |
| 2026-10-07 | `d23efdfb` | 4/4 frozen | [drift](2026-10-07_drift_report.json) | [state](2026-10-07_portfolio_state.json) |
| 2026-10-08 | `514f26cc` | 4/4 frozen | [drift](2026-10-08_drift_report.json) | [state](2026-10-08_portfolio_state.json) |
| 2026-10-09 | `4590244e` | 4/4 frozen | [drift](2026-10-09_drift_report.json) | [state](2026-10-09_portfolio_state.json) |
| 2026-10-10 | `37aecee5` | 4/4 frozen | [drift](2026-10-10_drift_report.json) | [state](2026-10-10_portfolio_state.json) |
| 2026-10-13 | `539fc574` | 4/4 frozen | [drift](2026-10-13_drift_report.json) | [state](2026-10-13_portfolio_state.json) |
| 2026-10-14 | `4e8819e7` | 4/4 frozen | [drift](2026-10-14_drift_report.json) | [state](2026-10-14_portfolio_state.json) |
| 2026-10-15 | `5cfdcf43` | 4/4 frozen | [drift](2026-10-15_drift_report.json) | [state](2026-10-15_portfolio_state.json) |
| 2026-10-17 | `e24bf0f7` | 4/4 frozen | [drift](2026-10-17_drift_report.json) | [state](2026-10-17_portfolio_state.json) |
| 2026-10-20 | `661f5fc2` | 4/4 frozen | [drift](2026-10-20_drift_report.json) | [state](2026-10-20_portfolio_state.json) |
| 2026-10-21 | `f2ac265b` | 4/4 frozen | [drift](2026-10-21_drift_report.json) | [state](2026-10-21_portfolio_state.json) |
| 2026-10-22 | `94ea8ec8` | 4/4 frozen | [drift](2026-10-22_drift_report.json) | [state](2026-10-22_portfolio_state.json) |
| 2026-10-23 | `bcb788a0` | 4/4 frozen | [drift](2026-10-23_drift_report.json) | [state](2026-10-23_portfolio_state.json) |
| 2026-10-25 | `17827800` | 4/4 frozen | [drift](2026-10-25_drift_report.json) | [state](2026-10-25_portfolio_state.json) |
| 2026-10-26 | `3c76aedf` | 4/4 frozen | [drift](2026-10-26_drift_report.json) | [state](2026-10-26_portfolio_state.json) |
| 2026-10-27 | `6b590541` | 4/4 frozen | [drift](2026-10-27_drift_report.json) | [state](2026-10-27_portfolio_state.json) |
| 2026-10-28 | `884f3b79` | 4/4 frozen | [drift](2026-10-28_drift_report.json) | [state](2026-10-28_portfolio_state.json) |
| 2026-10-29 | `fdf62c32` | 4/4 frozen | [drift](2026-10-29_drift_report.json) | [state](2026-10-29_portfolio_state.json) |
| 2026-10-30 | `0b5768fd` | 4/4 frozen | [drift](2026-10-30_drift_report.json) | [state](2026-10-30_portfolio_state.json) |
| 2026-11-01 | `e87ddf09` | 4/4 frozen | [drift](2026-11-01_drift_report.json) | [state](2026-11-01_portfolio_state.json) |
| 2026-11-02 | `a698511b` | 4/4 frozen | [drift](2026-11-02_drift_report.json) | [state](2026-11-02_portfolio_state.json) |
| 2026-11-03 | `76e97bf6` | 4/4 frozen | [drift](2026-11-03_drift_report.json) | [state](2026-11-03_portfolio_state.json) |
| 2026-11-04 | `aea40707` | 4/4 frozen | [drift](2026-11-04_drift_report.json) | [state](2026-11-04_portfolio_state.json) |
| 2026-11-05 | `043582e3` | 4/4 frozen | [drift](2026-11-05_drift_report.json) | [state](2026-11-05_portfolio_state.json) |
| 2026-11-06 | `12100e20` | 4/4 frozen | [drift](2026-11-06_drift_report.json) | [state](2026-11-06_portfolio_state.json) |
| 2026-11-08 | `3a81dcf9` | 4/4 frozen | [drift](2026-11-08_drift_report.json) | [state](2026-11-08_portfolio_state.json) |
| 2026-11-09 | `1b6d9ccc` | 4/4 frozen | [drift](2026-11-09_drift_report.json) | [state](2026-11-09_portfolio_state.json) |
| 2026-11-10 | `8943e148` | 4/4 frozen | [drift](2026-11-10_drift_report.json) | [state](2026-11-10_portfolio_state.json) |
| 2026-11-11 | `d023df78` | 4/4 frozen | [drift](2026-11-11_drift_report.json) | [state](2026-11-11_portfolio_state.json) |
| 2026-11-12 | `b1096d1c` | 4/4 frozen | [drift](2026-11-12_drift_report.json) | [state](2026-11-12_portfolio_state.json) |
| 2026-11-13 | `a1eebc29` | 4/4 frozen | [drift](2026-11-13_drift_report.json) | [state](2026-11-13_portfolio_state.json) |
| 2026-11-15 | `da5963b5` | 4/4 frozen | [drift](2026-11-15_drift_report.json) | [state](2026-11-15_portfolio_state.json) |
| 2026-11-16 | `5d6bc480` | 4/4 frozen | [drift](2026-11-16_drift_report.json) | [state](2026-11-16_portfolio_state.json) |
| 2026-11-17 | `a171b061` | 4/4 frozen | [drift](2026-11-17_drift_report.json) | [state](2026-11-17_portfolio_state.json) |
| 2026-11-18 | `d80ca953` | 4/4 frozen | [drift](2026-11-18_drift_report.json) | [state](2026-11-18_portfolio_state.json) |
| 2026-11-19 | `dbeebdf6` | 4/4 frozen | [drift](2026-11-19_drift_report.json) | [state](2026-11-19_portfolio_state.json) |
| 2026-11-20 | `35be0b05` | 4/4 frozen | [drift](2026-11-20_drift_report.json) | [state](2026-11-20_portfolio_state.json) |
| 2026-11-22 | `ad36e8eb` | 4/4 frozen | [drift](2026-11-22_drift_report.json) | [state](2026-11-22_portfolio_state.json) |
| 2026-11-23 | `c021affd` | 4/4 frozen | [drift](2026-11-23_drift_report.json) | [state](2026-11-23_portfolio_state.json) |
| 2026-11-24 | `05b1cfd6` | 4/4 frozen | [drift](2026-11-24_drift_report.json) | [state](2026-11-24_portfolio_state.json) |
| 2026-11-25 | `83908b1b` | 4/4 frozen | [drift](2026-11-25_drift_report.json) | [state](2026-11-25_portfolio_state.json) |
| 2026-11-26 | `c53eade7` | 4/4 frozen | [drift](2026-11-26_drift_report.json) | [state](2026-11-26_portfolio_state.json) |
| 2026-11-27 | `61f012f4` | 4/4 frozen | [drift](2026-11-27_drift_report.json) | [state](2026-11-27_portfolio_state.json) |
| 2026-11-29 | `56cacd17` | 4/4 frozen | [drift](2026-11-29_drift_report.json) | [state](2026-11-29_portfolio_state.json) |
| 2026-11-30 | `545773bf` | 4/4 frozen | [drift](2026-11-30_drift_report.json) | [state](2026-11-30_portfolio_state.json) |
| 2026-12-01 | `ce911cd2` | 4/4 frozen | [drift](2026-12-01_drift_report.json) | [state](2026-12-01_portfolio_state.json) |
| 2026-12-02 | `b8eb1e9d` | 4/4 frozen | [drift](2026-12-02_drift_report.json) | [state](2026-12-02_portfolio_state.json) |
| 2026-12-03 | `9b8969f1` | 4/4 frozen | [drift](2026-12-03_drift_report.json) | [state](2026-12-03_portfolio_state.json) |
| 2026-12-04 | `20434653` | 4/4 frozen | [drift](2026-12-04_drift_report.json) | [state](2026-12-04_portfolio_state.json) |
| 2026-12-06 | `1b0f516a` | 4/4 frozen | [drift](2026-12-06_drift_report.json) | [state](2026-12-06_portfolio_state.json) |
| 2026-12-07 | `7bc53cdd` | 4/4 frozen | [drift](2026-12-07_drift_report.json) | [state](2026-12-07_portfolio_state.json) |
| 2026-12-08 | `1b4452ac` | 4/4 frozen | [drift](2026-12-08_drift_report.json) | [state](2026-12-08_portfolio_state.json) |
| 2026-12-09 | `3cfe1d12` | 4/4 frozen | [drift](2026-12-09_drift_report.json) | [state](2026-12-09_portfolio_state.json) |
| 2026-12-10 | `6ee52717` | 4/4 frozen | [drift](2026-12-10_drift_report.json) | [state](2026-12-10_portfolio_state.json) |
| 2026-12-11 | `4098f7f4` | 4/4 frozen | [drift](2026-12-11_drift_report.json) | [state](2026-12-11_portfolio_state.json) |
| 2026-12-13 | `81b8327d` | 4/4 frozen | [drift](2026-12-13_drift_report.json) | [state](2026-12-13_portfolio_state.json) |
| 2026-12-14 | `805940fb` | 4/4 frozen | [drift](2026-12-14_drift_report.json) | [state](2026-12-14_portfolio_state.json) |
| 2026-12-15 | `48edf38c` | 4/4 frozen | [drift](2026-12-15_drift_report.json) | [state](2026-12-15_portfolio_state.json) |
| 2026-12-16 | `233b581f` | 4/4 frozen | [drift](2026-12-16_drift_report.json) | [state](2026-12-16_portfolio_state.json) |
| 2026-12-17 | `7c574057` | 4/4 frozen | [drift](2026-12-17_drift_report.json) | [state](2026-12-17_portfolio_state.json) |
| 2026-12-18 | `7cdba7c8` | 4/4 frozen | [drift](2026-12-18_drift_report.json) | [state](2026-12-18_portfolio_state.json) |
| 2026-12-20 | `97c8b8eb` | 4/4 frozen | [drift](2026-12-20_drift_report.json) | [state](2026-12-20_portfolio_state.json) |
| 2026-12-21 | `9c27d1be` | 4/4 frozen | [drift](2026-12-21_drift_report.json) | [state](2026-12-21_portfolio_state.json) |
| 2026-12-22 | `9c27d1be` | 4/4 frozen | [drift](2026-12-22_drift_report.json) | [state](2026-12-22_portfolio_state.json) |
| 2026-12-23 | `3f1802b1` | 4/4 frozen | [drift](2026-12-23_drift_report.json) | [state](2026-12-23_portfolio_state.json) |
| 2026-12-24 | `12dd9c00` | 4/4 frozen | [drift](2026-12-24_drift_report.json) | [state](2026-12-24_portfolio_state.json) |
| 2026-12-25 | `a97edec7` | 4/4 frozen | [drift](2026-12-25_drift_report.json) | [state](2026-12-25_portfolio_state.json) |
| 2026-12-27 | `5e966712` | 4/4 frozen | [drift](2026-12-27_drift_report.json) | [state](2026-12-27_portfolio_state.json) |
| 2026-12-28 | `dac8a1a0` | 4/4 frozen | [drift](2026-12-28_drift_report.json) | [state](2026-12-28_portfolio_state.json) |
| 2026-12-29 | `fca24cab` | 4/4 frozen | [drift](2026-12-29_drift_report.json) | [state](2026-12-29_portfolio_state.json) |
| 2026-12-31 | `a16aa637` | 4/4 frozen | [drift](2026-12-31_drift_report.json) | [state](2026-12-31_portfolio_state.json) |
| 2027-01-01 | `a16aa637` | 4/4 frozen | [drift](2027-01-01_drift_report.json) | [state](2027-01-01_portfolio_state.json) |
