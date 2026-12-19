# Pre-News FX Macro Strategy Backtest: CPI Forecast vs. Previous

## Overview
This project evaluates a systematic **pre-news macro trading strategy** on major FX pairs around Consumer Price Index (CPI) releases. The core hypothesis tests whether positioning 1 minute prior to the official release based on the directional expectation (`Forecast vs. Previous`) generates positive net expectancy after accounting for realistic news-time execution costs (spread widening and slippage).

## Methodology
* **Asset (Phase 1):** USD/JPY (1-minute historical OHLC data, 2022–2025, aligned to `America/New_York` 08:30 AM releases).
* **Macro Events:** US Headline CPI (YoY) and US Core CPI (YoY).
* **Entry Rule:** Enter at 08:29 AM NY close (1 minute pre-release). Go **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
* **Execution Realism:** Conservative intra-bar SL-first priority and a fixed **2.5 pips** cost/slippage deduction per trade.

## Key Results (USD/JPY – US CPI)

| Strategy Variant | Macro Indicator | Filter & Rules | Trades | Net PnL (pips) | Key Observation |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V1 (Baseline)** | Headline CPI YoY | Any diff, 10p SL / 30p TP, 15m exit | 36 | ~ -32.0 | Gross positive, but costs erode edge; tight SL hit by noise. |
| **V2 (Filtered)** | Headline CPI YoY | `\|Diff\| > 0.1%`, 25p SL / 50p TP, 60m exit | 27 | ~ -18.0 | Strong in 2022–2023 high-inflation regime, steady decay in 2024–2025. |
| **V5 (Convex 1m)** | Core CPI YoY | Any diff, 10p SL, No TP, 1m auto-close | 32 | **+204.2** | **Profit Factor: 2.47**, **Win Rate: 18.8%**, **Max DD: -105.0p**. |

## Critical Takeaways
1. **Market Efficiency & Regime Dependency:** Pre-release consensus (`Forecast vs. Previous`) is largely priced in ahead of the 08:30 release during low-volatility regimes (2024–2025), leading to gradual bleed from transaction costs.
2. **Convexity & Outlier Risk:** The Core CPI 1-minute auto-close variant (V5) exhibits a classic *fat-tail* payoff profile. Despite a high Profit Factor (2.47), returns are heavily concentrated in two late-2022 macro shock events, underscoring why headline metrics must be evaluated alongside equity-curve stability and drawdown duration.

## Roadmap
- [x] **Phase 1:** US CPI & Core CPI YoY on `USD/JPY` (`usdjpy_us_cpi_backtest.ipynb`)
- [ ] **Phase 2:** Canadian CPI on `USD/CAD` (in progress)
