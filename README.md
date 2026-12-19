# Pre-News FX Macro Strategy Backtest: CPI & NFP Consensus Positioning

## Overview
This project evaluates a systematic **pre-news macro trading strategy** on major FX pairs around high-impact economic releases. The core hypothesis tests whether positioning 1 minute prior to the official release based on the directional expectation (`Forecast vs. Previous`) generates positive net expectancy after accounting for realistic news-time execution costs (spread widening and slippage).

## Methodology
* **Entry Rule:** Enter at `T-1` minute close prior to the scheduled release.
  * **USD/JPY (US CPI, 08:30 AM `America/New_York`):** Go **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **GBP/JPY (UK CPI, 07:00 AM `Europe/London`):** Go **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
* **Execution Realism:** Conservative intra-bar SL-first priority and fixed per-trade cost/slippage deductions (**2.5 pips** on USD/JPY; **3.5–5.0 pips** on GBP/JPY).

---

## Phase 1: USD/JPY – US CPI & Core CPI YoY (2022–2025)

| Strategy Variant | Macro Indicator | Filter & Rules | Trades | Net PnL (pips) | Key Observation |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V1 (Baseline)** | Headline CPI YoY | Any diff, 10p SL / 30p TP, 15m exit | 36 | -32.0 | Gross positive, but costs erode edge; tight SL hit by noise. |
| **V2 (Filtered)** | Headline CPI YoY | `\|Diff\| > 0.1%`, 25p SL / 50p TP, 60m exit | 27 | -18.0 | Strong in 2022–2023 high-inflation regime, steady decay in 2024–2025. |
| **V5 (Convex 1m)** | Core CPI YoY | Any diff, 10p SL, No TP, 1m auto-close | 32 | **+204.2** | **PF: 2.47**, **WR: 18.8%**, **Max DD: -105.0p**. Driven by two late-2022 outliers. |

---

## Phase 2: GBP/JPY – UK CPI YoY (2023–2025, Ex-2022 Outlier Regime)

To test robustness in a normal post-shock macro regime, 2022 was excluded and multiple parameter sets—including a high-cost stress test—were evaluated across 31 trades:

| Strategy Variant | Rules & Cost Assumption | Trades | Gross PnL | Net PnL | Net WR | Profit Factor | Max DD |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **High R/R (4.1:1)** | 10.8p SL / 44.4p TP, 60m exit (-3.5p) | 31 | ~ +235.0 | **~ +127.0** | — | — | — |
| **Balanced (3:1)** | 10p SL / 30p TP, 60m exit (-3.5p) | 31 | +202.9 | **+94.4** | 54.8% | **1.53** | **-40.5p** |
| **Stress Test (3:1)** | 15p SL / 45p TP, 60m exit (**-5.0p**) | 31 | +224.6 | **+69.6** | 48.4% | **1.31** | -60.0p |
| **Short-Term Exit** | 15p SL / No TP, 5m auto-close (-3.5p) | 31 | +88.8 | **-19.7** | 32.3% | 0.90 | -93.4p |

---

## Critical Takeaways
1. **Outlier Risk vs. Regime Stability:** On `USD/JPY`, the 1-minute Core CPI variant produced a 2.47 Profit Factor, but returns were heavily concentrated in two late-2022 macro shocks. Evaluating `GBP/JPY` strictly on 2023–2025 eliminated this distortion.
2. **Post-Announcement Drift (5m vs. 60m):** On `GBP/JPY`, exiting after 5 minutes resulted in negative net expectancy (-19.7 pips) due to initial spread/noise, whereas holding up to 60 minutes with a 1:3 R/R remained profitable across every tested year—even under a conservative 5-pip cost stress test.
3. **Execution Caveat:** Tight stops (10–15 pips) during UK CPI releases are exposed to real-world gap and slippage risk beyond what M1 OHLC bars capture; live deployment requires tick-level validation.

## Roadmap
- [x] **Phase 1:** US CPI & Core CPI YoY on `USD/JPY` (`usdjpy_us_cpi_backtest.ipynb`)
- [x] **Phase 2:** UK CPI YoY on `GBP/JPY` (`gbpjpy_uk_cpi_backtest.ipynb`)
- [ ] **Phase 3:** US Non-Farm Payrolls (NFP) on `NZD/USD` (in progress)
      
