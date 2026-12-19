# Pre-News FX Macro Strategy Backtest: CPI, NFP & Advance GDP (2015–2025)

## Overview
This repository evaluates a systematic **event-driven FX macro trading framework** around high-impact economic releases across four major currency pairs. The core hypothesis tests whether positioning **1 minute prior to release (`T-1`)** based on consensus expectations (`Forecast vs. Previous`) produces positive net expectancy after realistic news-time execution costs (spread widening and slippage).

Across four phases, the research expands from short-horizon single-pair tests (`USD/JPY`, `GBP/JPY`, `NZD/USD`) to an **11-year backtest including a 7-year out-of-sample window (`2015–2021` vs. `2022–2025`)** on `USD/CAD` (`US Advance GDP q/q`), comparing pre-news intraday drift (`EOD`), tight short-term exits, post-news 5-minute confirmation entries (`08:35 NY`), an ex-COVID control (`ex-2020`), and a `4×7` TP/SL robustness grid.

## Repository Structure
* `usdjpy_us_cpi_backtest.ipynb` — Phase 1: US CPI & Core CPI YoY on `USD/JPY` (2022–2025)
* `gbpjpy_uk_cpi_backtest.ipynb` — Phase 2: UK CPI YoY on `GBP/JPY` (2023–2025, ex-2022 outlier regime)
* `nzdusd_us_nfp_backtest.ipynb` — Phase 3: US Non-Farm Payrolls (NFP) on `NZD/USD` (2023–2025)
* `usdcad_us_gdp_backtest.ipynb` — Phase 4: US Advance GDP q/q on `USD/CAD` (2015–2025, 16-strategy comparison + robustness matrix)
* `README.md` — Consolidated methodology, results, diagnostics, and research caveats

## Methodology
* **Pre-News Entry (`T-1`):** Enter at the 1-minute bar close immediately before the scheduled release (skipped when `Forecast == Previous`):
  * **USD/JPY (US CPI, `08:30 AM America/New_York`):** **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **GBP/JPY (UK CPI, `07:00 AM Europe/London`):** **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **NZD/USD (US NFP, `08:30 AM America/New_York`):** **SHORT** if `Forecast > Previous` (stronger USD), **LONG** if `Forecast < Previous`.
  * **USD/CAD (US Advance GDP, `08:30 AM America/New_York`):** **LONG** if `Forecast > Previous` (stronger USD), **SHORT** if `Forecast < Previous`.
* **Post-News Confirmation Control (`USD/CAD`, `08:35 AM America/New_York`):** Wait for the first 5-minute bar (`08:30–08:34`) to close; enter at close when `Surprise (Actual - Forecast)` and the 5m candle direction align (with single-factor controls tested separately), placing SL at the 5m candle extreme.
* **Execution Realism:**
  * Timezone-aware M1 bar alignment (`Etc/GMT+5` HistData source converted to `America/New_York` or `Europe/London` with DST handling).
  * Conservative intra-bar **Stop-Loss-first** priority whenever SL and TP occur within the same M1 candle.
  * Fixed round-trip execution cost deductions (spread + slippage): **`2.5 pips`** baseline on `USD/JPY`, `NZD/USD`, and `USD/CAD` (`4.0 pips` stress tests on `NZD/USD` and `USD/CAD`); **`3.5 pips`** baseline on `GBP/JPY` (`5.0 pips` stress test).
  * `EOD Close` on `USD/CAD` exits at the `16:59 NY` M1 bar close (prior to the `17:00 NY` rollover).

---

## Executive Summary Across All 4 Phases

| Phase | Pair & Indicator | Period | Best Tested Variant | Trades | Net PnL (pips) | PF | Max DD | Cost / Trade | Research Verdict |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `USD/JPY` — US Core CPI YoY | 2022–2025 | V5: 10p SL, No TP, 1m exit | 32 | **+204.2** | 2.47 | -105.0p | -2.5p | Strong headline PF, but concentrated in two late-2022 outliers. |
| **2** | `GBP/JPY` — UK CPI YoY | 2023–2025 | High R/R: 10.8p SL / 44.4p TP (60m) | 31 | **~ +126.5** | — | — | -3.5p | Highest annualized R-return (`~ +3.9R/yr`); Balanced (`10p/30p`): `+94.4p`, PF `1.53`, DD `-40.5p`; positive at `-5.0p` stress cost. |
| **3** | `NZD/USD` — US NFP | 2023–2025 | Balanced: 10p SL / 30p TP (60m) | 31 | **-30.8** | 0.84 | -116.8p | -2.5p | Unsuitable for simple consensus positioning (all variants negative, two-way and short-only). |
| **4** | `USD/CAD` — US Advance GDP | 2015–2025 | EOD: 25p SL / 75p TP (No BE) | 38 | **+346.1** | **1.69** | **-192.5p** | -2.5p | Consistent OOS/IS PF (`1.70` vs. `1.67`), ex-2020 PF `1.76`, all 28/28 grid cells positive; `t = 1.41` (not yet `< 5%` sig.). |

*Note: Raw pip totals are not directly comparable across different stop sizes and frequencies. Normalized by initial SL (`1R`), `GBP/JPY` Balanced returned `+9.44R` over 3 years (`~+3.15R/yr`, Return/Max DD `2.33`), while `USD/CAD` EOD `25p/75p` returned **`+13.84R`** over 11 years (`~+1.26R/yr`, Max DD **`-7.70R`**, Return/Max DD **`1.80`**; stress `-4.0p`: **`+11.56R`**, Return/Max DD **`1.42`**).*

---

## Phase 1: USD/JPY – US CPI & Core CPI YoY (2022–2025)

| Strategy Variant | Macro Indicator | Filter & Rules | Trades | Net PnL (pips) | Key Observation |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V1 (Baseline)** | Headline CPI YoY | Any diff, 10p SL / 30p TP, 15m exit | 36 | -32.0 | Gross positive, but costs erode edge; tight SL hit by noise. |
| **V2 (Filtered)** | Headline CPI YoY | `\|Diff\| > 0.1%`, 25p SL / 50p TP, 60m exit | 27 | -18.0 | Strong in 2022–2023 high-inflation regime, steady decay in 2024–2025. |
| **V5 (Convex 1m)** | Core CPI YoY | Any diff, 10p SL, No TP, 1m auto-close | 32 | **+204.2** | **PF: 2.47**, **WR: 18.8%**, **Max DD: -105.0p**. Driven by two late-2022 outliers. |

---

## Phase 2: GBP/JPY – UK CPI YoY (2023–2025, Ex-2022 Outlier Regime)

To test robustness in a post-shock macro regime, 2022 was excluded and multiple parameter sets—including a high-cost stress test—were evaluated across 31 trades:

| Strategy Variant | Rules & Cost Assumption | Trades | Gross PnL | Net PnL | Net WR | Profit Factor | Max DD |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **High R/R (4.1:1)** | 10.8p SL / 44.4p TP, 60m exit (-3.5p) | 31 | ~ +235.0 | **~ +126.5** | — | — | — |
| **Balanced (3:1)** | 10p SL / 30p TP, 60m exit (-3.5p) | 31 | +202.9 | **+94.4** | 54.8% | **1.53** | **-40.5p** |
| **Stress Test (3:1)** | 15p SL / 45p TP, 60m exit (**-5.0p**) | 31 | +224.6 | **+69.6** | 48.4% | **1.31** | -60.0p |
| **Short-Term Exit** | 15p SL / No TP, 5m auto-close (-3.5p) | 31 | +88.8 | **-19.7** | 32.3% | 0.90 | -93.4p |

*Exit breakdown on High R/R (`10.8p/44.4p`): `Time (60m)`: 14, `SL`: 13, `TP`: 4. Figures marked `~` reflect chart-endpoint readings.*

---

## Phase 3: NZD/USD – US Non-Farm Payrolls (2023–2025)

Unlike single-number CPI or headline GDP releases, US NFP is a multi-factor event (headline jobs, unemployment rate, average hourly earnings, and prior-month revisions). Across 35 evaluable releases, directional consensus alignment occurred only **42.9%** of the time.

### Two-Way Positioning (`Forecast != Previous`)
| Strategy Variant | Rules & Cost Assumption | Trades | Gross PnL | Net PnL | Net WR | Profit Factor | Max DD |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Balanced (3:1)** | 10p SL / 30p TP, 60m exit (-2.5p) | 31 | +46.7 | **-30.8** | 38.7% | 0.84 | -116.8p |
| **High R/R (4.1:1)** | 10.8p SL / 44.4p TP, 60m exit (-2.5p) | 30 | +36.0 | **-39.0** | 36.7% | 0.81 | -129.0p |
| **1m Exit** | 15p SL / No TP, 1m auto-close (-2.5p) | — | — | **-91.3** | — | — | — |
| **5m Exit** | 15p SL / No TP, 5m auto-close (-2.5p) | 32 | -12.3 | **-92.3** | 25.0% | 0.56 | -162.9p |
| **Stress Test (3:1)** | 15p SL / 45p TP, 60m exit (**-4.0p**) | 30 | +8.7 | **-111.3** | 30.0% | 0.57 | -187.8p |

### Directional Filter (`SHORT-Only`, `Forecast > Previous`)
Even when isolating the `Forecast > Previous` subset (where headline NFP surprised upward 66.7% of the time), all 5 variants remained net negative across 11 trades (Balanced: **-41.2p**; High R/R: **-41.7p**, PF: **0.53**, Max DD: -59.1p; 1m Exit: **-43.5p**; 5m Exit: **-51.3p**; Stress Test: **-63.7p**, PF: **0.40**, Max DD: -76.6p), with zero Take Profit hits on the two visible `High R/R` and `Stress Test` rows (`SL` or `60m Time` closed every trade).

---

## Phase 4: USD/CAD – US Advance GDP q/q (2015–2025, 11-Year Backtest)

Initial exploration on `2022–2025` (12 executed trades) showed promising intraday drift on `25p SL / 75p TP / EOD` (`+97.0p` net; `PF: 1.67`), while tightening stops (`15p/25p`: `-10.0p`) or adding a `+25p` breakeven rule (`-7.3p`) degraded returns. Expanding the dataset backward to **2015–2025** (`43` pasted releases; the Oct 2025 release was omitted from the source list) allowed strict out-of-sample testing of **`2015–2021` against `2022–2025`**.

### 1. Macro Consensus Pre-Screen (`Forecast vs. Previous` Overshoot Rate)
*Excluded `Forecast == Previous` dates: `2019-04-26`, `2020-01-30`, `2024-10-30` (and `2026-07-30` in the extended reference row). Zero exact `Actual == Forecast` hits occurred.*

| Sample Window | Evaluable (`F != P`) | Same-Direction Overshoot | Opposite Surprise | LONG (`F > P`) Hit | SHORT (`F < P`) Hit | Binomial `p` (1-sided) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2015–2021` (Out-of-Sample)** | 26 *(2 excl.)* | 14 (**53.8%**) | 12 (46.2%) | 3/8 (37.5%) | 11/18 (61.1%) | 0.423 |
| **`2022–2025` (Initial Window)** | 14 *(1 excl.)* | 10 (**71.4%**) | 4 (28.6%) | 5/6 (83.3%) | 5/8 (62.5%) | 0.090 |
| **`2015–2025` (Full Backtest)** | **40** *(3 excl.)* | **24 (60.0%)** | 16 (40.0%) | 8/14 (57.1%) | 16/26 (61.5%) | 0.134 |
| **`2015–2025` (Ex-2020 COVID)** | 37 *(2 excl.)* | 22 (**59.5%**) | 15 (40.5%) | 7/13 (53.8%) | 15/24 (62.5%) | 0.162 |
| `2015–2026` *(Ref., no 2026 FX test)* | 43 *(4 excl.)* | 26 (60.5%) | 17 (39.5%) | 9/16 (56.2%) | 17/27 (63.0%) | 0.111 |

### 2. Full 16-Strategy Results (`2015–2025`, `USD/CAD` M1)
All **6 Pre-News EOD** strategies finished net positive (`6/6`), whereas all **6 short-horizon / `5m 2x SL`** strategies (`0/6`) and all **4 Post-News `08:35 NY`** confirmation strategies (`0/4`) finished net negative.

| # | Strategy Variant | Group | Trades | Avg SL | Gross (p) | Net (p) | Net WR | Avg / Trade | PF | Max DD | `t`-stat | Exits |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | **EOD `25p/75p` (No BE, -2.5p)** | EOD | 38 | 25.0 | **441.1** | **346.1** | 47.4% | **+9.11** | **1.69** | -192.5 | **+1.41** | SL: 17, EOD: 16, TP: 5 |
| 2 | **EOD Stress `25p/75p` (-4.0p)** | EOD | 38 | 25.0 | **441.1** | **289.1** | 47.4% | **+7.61** | **1.54** | -203.0 | +1.18 | SL: 17, EOD: 16, TP: 5 |
| 3 | EOD `25p / No TP` (-2.5p) | EOD | 38 | 25.0 | 214.8 | 119.8 | 44.7% | +3.15 | 1.23 | -192.5 | +0.57 | EOD: 20, SL: 18 |
| 4 | EOD `25p + BE(+25p)` (-2.5p) | EOD | 38 | 25.0 | 193.6 | 98.6 | 34.2% | +2.59 | 1.25 | **-130.0** | +0.55 | EOD: 14, SL: 13, BE: 11 |
| 5 | EOD Wide `35p / No TP` (-2.5p) | EOD | 38 | 35.0 | 161.8 | 66.8 | 47.4% | +1.76 | 1.10 | -153.1 | +0.28 | EOD: 22, SL: 16 |
| 6 | EOD `15p/25p` (-2.5p) | EOD | 38 | 15.0 | 110.0 | 15.0 | 44.7% | +0.39 | 1.04 | -187.5 | +0.12 | SL: 21, TP: 17 |
| 7 | Post-News Price Only (`5m`, 1h) | Post | 40 | 7.6 | 94.2 | -5.8 | 20.0% | -0.15 | 0.97 | -138.0 | -0.05 | SL: 30, 1h: 9, TP: 1 |
| 8 | Post-News Data + `5m` (1h) | Post | 21 | 6.7 | 20.9 | -31.6 | 19.0% | -1.50 | 0.75 | -101.1 | -0.46 | SL: 16, 1h: 5 |
| 9 | Stress `15p/45p` (60m, -4.0p) | Short | 38 | 15.0 | 119.1 | -32.9 | 36.8% | -0.87 | 0.87 | -133.0 | -0.32 | 60m: 26, SL: 9, TP: 3 |
| 10 | High R/R `10.8p/44.4p` (60m) | Short | 38 | 10.8 | 30.1 | -64.9 | 26.3% | -1.71 | 0.76 | -142.2 | -0.64 | SL: 18, 60m: 17, TP: 3 |
| 11 | Post-News Data + `5m` (EOD) | Post | 21 | 6.7 | -17.6 | -70.1 | 9.5% | -3.34 | 0.57 | -108.6 | -0.78 | SL: 19, TP: 1, EOD: 1 |
| 12 | Balanced `10p/30p` (60m) | Short | 38 | 10.0 | 13.0 | -82.0 | 26.3% | -2.16 | 0.68 | -137.4 | -0.97 | SL: 18, 60m: 15, TP: 5 |
| 13 | Post-News Data Only (1h) | Post | 38 | 4.8 | 9.6 | -85.4 | 15.8% | -2.25 | 0.58 | -162.1 | -1.15 | SL: 31, 1h: 7 |
| 14 | `5m 2x SL / 20p TP` (EOD) | Short | 38 | 11.5 | -16.6 | -111.6 | 31.6% | -2.94 | 0.65 | -182.0 | -1.21 | SL: 26, TP: 12 |
| 15 | `5m` Exit `15p / No TP` | Short | 38 | 15.0 | -21.5 | -116.5 | 21.1% | -3.07 | 0.31 | -116.5 | -2.54 | 5m: 35, SL: 3 |
| 16 | `1m` Exit `15p / No TP` | Short | 38 | 15.0 | -39.2 | -134.2 | 15.8% | -3.53 | 0.12 | -134.2 | -3.96 | 1m: 35, SL: 3 |

*Cost drag on `#1` (`25p/75p`, `-2.5p`) is **`21.5%`** of gross profit (`95.0 / 441.1`); under `-4.0p` stress cost it is **`34.5%`** (`152.0 / 441.1`). The two shortest exits (`5m` and `1m`) are statistically significantly negative after costs (`t = -2.54`, `p = 0.015` and `t = -3.96`, `p = 0.0003`, two-sided).*

### 3. Out-of-Sample (`2015–2021`) vs. In-Sample (`2022–2025`) & Ex-2020 Control

| Strategy Variant | `2015–2021` `n` | OOS Net (p) | OOS PF | `2022–2025` `n` | IS Net (p) | IS PF | Ex-2020 `n` | Ex-2020 Net (p) | Ex-2020 PF |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **EOD `25p/75p` (No BE, -2.5p)** | 26 | **+249.1** | **1.70** | 12 | **+97.0** | **1.67** | 35 | **+340.4** | **1.76** |
| **EOD Stress `25p/75p` (-4.0p)** | 26 | **+210.1** | **1.55** | 12 | **+79.0** | **1.51** | 35 | **+287.9** | **1.60** |
| EOD `25p / No TP` (-2.5p) | 26 | +22.8 | 1.06 | 12 | +97.0 | 1.67 | 35 | +114.1 | 1.24 |
| EOD Wide `35p / No TP` (-2.5p) | 26 | +19.8 | 1.04 | 12 | +47.0 | 1.24 | 35 | +81.1 | 1.14 |
| EOD `25p + BE(+25p)` (-2.5p) | 26 | +105.9 | 1.39 | 12 | -7.3 | 0.94 | 35 | +92.9 | 1.27 |
| EOD `15p/25p` (-2.5p) | 26 | +25.0 | 1.10 | 12 | -10.0 | 0.92 | 35 | +67.5 | 1.21 |
| Post-News Price Only (`5m`, 1h) | 28 | +56.7 | 1.37 | 12 | -62.5 | 0.12 | 36 | +26.0 | 1.14 |
| Stress `15p/45p` (60m, -4.0p) | 26 | -16.3 | 0.91 | 12 | -16.6 | 0.76 | 35 | +4.9 | 1.02 |
| Post-News Data + `5m` (1h) | 14 | +18.0 | 1.23 | 7 | -49.6 | 0.00 | 19 | -17.9 | 0.84 |
| High R/R `10.8p/44.4p` (60m) | 26 | -51.3 | 0.75 | 12 | -13.6 | 0.80 | 35 | -25.0 | 0.89 |
| Balanced `10p/30p` (60m) | 26 | -58.0 | 0.70 | 12 | -24.0 | 0.63 | 35 | -44.5 | 0.80 |
| Post-News Data + `5m` (EOD) | 14 | -20.5 | 0.82 | 7 | -49.6 | 0.00 | 19 | -56.4 | 0.63 |
| Post-News Data Only (1h) | 25 | -12.0 | 0.91 | 13 | -73.4 | 0.00 | 35 | -68.0 | 0.63 |
| `5m 2x SL / 20p TP` (EOD) | 26 | -55.6 | 0.74 | 12 | -56.0 | 0.48 | 35 | -77.1 | 0.73 |
| `5m` Exit `15p / No TP` | 26 | -69.9 | 0.40 | 12 | -46.6 | 0.10 | 35 | -103.4 | 0.33 |
| `1m` Exit `15p / No TP` | 26 | -79.7 | 0.19 | 12 | -54.5 | 0.00 | 35 | -130.8 | 0.12 |

*Removing 2020 (COVID-19) slightly **improved** `EOD 25p/75p` (`PF: 1.69 → 1.76`, `WR: 47.4% → 48.6%`, `t-stat: 1.41 → 1.45`; 2020 contributed only `+5.7p` net across 3 trades).*

### 4. TP/SL Robustness Matrix (`2015–2025`, Pre-News EOD, No BE, `-2.5p` Cost, Net Pips)
All **28 / 28** tested parameter combinations finished net positive, with a clear performance ridge across **`60p–75p` TP** at every SL level:

| SL \ TP | `50p` | `60p` | `75p` | `90p` | `100p` | `120p` | `No TP` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`20p`** | +131.3 | +228.7 | **+277.1** | +113.5 | +123.5 | +55.8 | +55.8 |
| **`25p`** | +200.7 | +318.1 | **+346.1** | +177.5 | +187.5 | +119.8 | +119.8 |
| **`30p`** | +115.7 | +233.1 | **+261.1** | +87.5 | +97.5 | +29.8 | +29.8 |
| **`35p`** | +150.1 | +277.5 | **+303.1** | +124.5 | +134.5 | +66.8 | +66.8 |

**Where `75p TP` diverged from `No TP` (`25p SL`, total diff `+226.3p`):**

| Date | `75p TP` Exit | `75p TP` Net (p) | `No TP` Exit | `No TP` Net (p) | Diff (p) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `2015-04-29` | TP | +72.5 | EOD Close | +29.8 | +42.7 |
| `2015-10-29` | TP | +72.5 | EOD Close | +48.7 | +23.8 |
| `2016-01-29` | TP | +72.5 | SL | -27.5 | +100.0 |
| `2016-04-28` | TP | +72.5 | EOD Close | +52.3 | +20.2 |
| `2021-01-28` | TP | +72.5 | EOD Close | +32.9 | +39.6 |

*Diagnostic caveat: The sharp drop from `75p` to `90p` TP across all four SL rows (`-163.6p` to `-178.6p`) occurs because four of the five TP trades peaked between `75p` and `89.9p` before fading intraday (only `2015-04-29` exceeded `100p`, and none reached `120p`). Because **4 of the 5 TP hits occurred in `2015–2016`**, future intraday exhaustion levels may shift with the prevailing volatility regime.*

---

## Critical Takeaways
1. **Outlier Risk vs. Regime Stability:** On `USD/JPY`, the 1-minute Core CPI variant produced a `2.47` Profit Factor, but returns were heavily concentrated in two late-2022 macro shocks. By contrast, `USD/CAD` `25p/75p` `EOD` maintained nearly identical Profit Factors in `2015–2021` (`1.70`) and `2022–2025` (`1.67`), and improved further when excluding 2020 (`1.76`).
2. **Horizon Matching Matters:** On `GBP/JPY` (`UK CPI`), exiting at 5m turned net negative (`-19.7p`), while 60m exits survived even a `-5.0p` stress test. On `USD/CAD` (`US Advance GDP`), *all* `<=60m` exits lost money (`0/6`, with `1m`/`5m` significantly negative), while *all* `EOD` drift models finished positive (`6/6`) and cut cost drag down to `21.5%`.
3. **Single-Factor vs. Multi-Factor Releases:** Simple consensus positioning failed on `US NFP` (`NZD/USD`) because concurrent sub-components (wages, unemployment, prior revisions) trigger immediate whipsaws that stop out tight SLs regardless of headline direction.
4. **Pre-News Drift Beat Post-News Confirmation:** Waiting for the first 5-minute bar (`08:35 NY`) with candle-extreme stops failed in every tested variant on `USD/CAD` GDP (`0/4`), largely due to delayed entries and narrow stops (`4.8–7.6p` average SL) vulnerable to intraday retests.
5. **Over-Management Hurts Drift Strategies:** Tight early targets (`15p/25p`, `5m 2x SL / 20p TP`) and a tight breakeven rule (`BE +25p`) underperformed simple `25p SL / 75p TP / EOD` across the 11-year sample (although `BE +25p` lowered Max DD from `-192.5p` to `-130.0p`).

## Data & Execution Caveats
* **M1 OHLC vs. Tick Execution:** Historical M1 bars cannot capture spread spikes, order-book thinning, liquidity gaps, or variable slippage during `07:00 LDN` / `08:30 NY` releases. Live viability requires tick-level simulation or forward demo tracking.
* **Statistical Power:** Although `USD/CAD` spans 11 years, quarterly releases yield `n = 38` trades. Neither the raw macro hit rate (`24/40`, `60.0%`, one-sided `p = 0.134`) nor the top strategy's net return (`t = 1.41`, one-sided `p = 0.083`, two-sided `p = 0.167`) crosses the conventional 5% significance threshold.
* **Data Gaps & Exclusions:** Two `2023` `USD/CAD` releases had missing M1 bars around `08:29 NY` (`40` evaluable → `38` matched trades); the Oct 2025 Advance GDP release was not present in the source list. Raw HistData `.csv` files are excluded from this repository.

## Roadmap
- [x] **Phase 1:** US CPI & Core CPI YoY on `USD/JPY` (`usdjpy_us_cpi_backtest.ipynb`)
- [x] **Phase 2:** UK CPI YoY on `GBP/JPY` (`gbpjpy_uk_cpi_backtest.ipynb`)
- [x] **Phase 3:** US Non-Farm Payrolls (NFP) on `NZD/USD` (`nzdusd_us_nfp_backtest.ipynb`)
- [x] **Phase 4:** US Advance GDP q/q on `USD/CAD`, 2015–2025 (`usdcad_us_gdp_backtest.ipynb`)
- [ ] **Optional Next Validation:** Backfill the two missing `2023` `USD/CAD` M1 timestamps, test extended-horizon drift (`2h–4h` / London close) on `GBP/JPY` UK CPI (2015–2025), and add tick-level slippage testing / forward demo tracking.
