# Event-Driven FX & Gold Macro Strategy Backtest: CPI, NFP, GDP & Unemployment (2015–2025)

## Overview
This repository evaluates a systematic **event-driven macroeconomic trading framework** around high-impact releases across four FX pairs and spot gold (`XAU/USD`). The core hypothesis tests whether positioning **1 minute prior to release (`T-1`)** based on consensus expectations (`Forecast vs. Previous`) produces positive net expectancy after realistic news-time execution costs (spread widening and slippage).

Across **5 research phases (2015–2025)**, the project covers **5 macro indicators** (`US CPI`, `UK CPI`, `US NFP`, `US Advance GDP`, `US Unemployment Rate`), comparing short-term intraday exits (`1m`, `3m`, `5m`, `60m`), end-of-day drift (`EOD`), post-news confirmation controls (`08:35 NY`), out-of-sample splits (`2015–2021` vs. `2022–2025`), regime exclusions (`ex-2020`, `2021 H2–2024 H1`), and TP/SL robustness grids.

## Repository Structure
* `usdjpy_us_cpi_backtest.ipynb` — **Phase 1:** US CPI & Core CPI YoY on `USD/JPY` (2022–2025)
* `gbpjpy_uk_cpi_backtest.ipynb` — **Phase 2:** UK CPI YoY on `GBP/JPY` (2023–2025, ex-2022 outlier regime)
* `nzdusd_us_nfp_backtest.ipynb` — **Phase 3:** US Non-Farm Payrolls (NFP) on `NZD/USD` (2023–2025)
* `usdcad_us_gdp_backtest.ipynb` — **Phase 4:** US Advance GDP q/q on `USD/CAD` (2015–2025, 16-strategy comparison + robustness matrix)
* `xauusd_us_unemployment_backtest.ipynb` — **Phase 5:** US Unemployment Rate on `XAU/USD` (2015–2025, full vs. regime-filtered tests)
* `README.md` — Consolidated methodology, results, diagnostics, and research caveats

## Methodology
* **Pre-News Entry (`T-1`):** Enter at the 1-minute bar close immediately before the scheduled release (skipped when `Forecast == Previous`):
  * **USD/JPY (US CPI / Core CPI, `08:30 AM NY`):** **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **GBP/JPY (UK CPI, `07:00 AM LDN`):** **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **NZD/USD (US NFP, `08:30 AM NY`):** **SHORT** if `Forecast > Previous` (stronger USD), **LONG** if `Forecast < Previous`.
  * **USD/CAD (US Advance GDP, `08:30 AM NY`):** **LONG** if `Forecast > Previous`, **SHORT** if `Forecast < Previous`.
  * **XAU/USD (US Unemployment Rate, `08:30 AM NY`):** **LONG** if `Forecast > Previous` (higher unemployment = weaker USD), **SHORT** if `Forecast < Previous`.
* **Execution Realism:**
  * Timezone-aware M1 bar alignment (`Etc/GMT+5` HistData source converted to `America/New_York` or `Europe/London` with DST handling).
  * Conservative intra-bar **Stop-Loss-first** priority whenever SL and TP occur within the same M1 candle.
  * Fixed round-trip execution cost deductions (spread + slippage): **`2.5 pips`** baseline on `USD/JPY`, `NZD/USD`, `USD/CAD` (`4.0p` stress tests); **`3.5 pips`** on `GBP/JPY` (`5.0p` stress test); **`5.0 pips` (`$0.50`)** on `XAU/USD` (`1 pip = $0.10`).
  * `EOD Close` exits at the `16:59 NY` M1 bar close (prior to the `17:00 NY` rollover).

---

## Executive Summary Across All 5 Phases

| Phase | Pair & Indicator | Period | Best Tested Variant | Trades | Net PnL (pips) | PF | Max DD | Cost / Trade | Research Verdict |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `USD/JPY` — US Core CPI YoY | 2022–2025 | V5: 10p SL, No TP, 1m exit | 32 | **+204.2** | 2.47 | -105.0p | -2.5p | Strong headline PF, but concentrated in two late-2022 outliers. |
| **2** | `GBP/JPY` — UK CPI YoY | 2023–2025 | High R/R: 10.8p SL / 44.4p TP (60m) | 31 | **~ +126.5** | — | — | -3.5p | **Top R-efficiency** (`~ +3.9R/yr`); Balanced (`10p/30p`): `+94.4p`, PF `1.53`, DD `-40.5p`. |
| **3** | `NZD/USD` — US NFP | 2023–2025 | Balanced: 10p SL / 30p TP (60m) | 31 | **-30.8** | 0.84 | -116.8p | -2.5p | **Rejected:** Multi-factor whipsaw breaks consensus positioning (all variants negative). |
| **4** | `USD/CAD` — US Advance GDP | 2015–2025 | EOD: 25p SL / 75p TP (No BE) | 38 | **+346.1** | **1.69** | **-192.5p** | -2.5p | **Gold Standard (stability):** Consistent OOS/IS PF (`1.70` vs. `1.67`), ex-2020 PF `1.76`, 28/28 grid cells positive. |
| **5** | `XAU/USD` — US Unemployment | 2015–2025 | 60m: 100p SL / 300p TP | 58 | **+107.2** | 1.09 | -567.4p | -5.0p | **Weak unfiltered / outlier-driven:** Only `60m 100p/300p` survives regime filtering (`+519.7p`, PF `2.04` ex-`2021 H2–2024 H1`). |

---

## Core Strategy Selection (Actionable vs. Rejected)

### Recommended for Forward Demo / Live Evaluation
1. **`USD/CAD` — US Advance GDP q/q (Most Robust Long-Term)**
   * **Entry:** `08:29 NY` close (`T-1`). Direction: `Forecast > Previous` → LONG; `Forecast < Previous` → SHORT (`F == P` skipped).
   * **Risk & Exit:** **25p SL / 75p TP** (`1:3 R/R`, no breakeven), exit at **`16:59 NY` (`EOD Close`)**.
   * **Performance (`2015–2025`, `n = 38`, `-2.5p` cost):** **`+346.1p`** (`+13.84R`, `~+1.26R/yr`), **PF `1.69`**, WR `47.4%`, Max DD **`-192.5p`** (`-7.70R`), `t = 1.41`. Stress test (`-4.0p`): **`+289.1p`** (PF `1.54`).
2. **`GBP/JPY` — UK CPI YoY (Highest Capital Efficiency)**
   * **Entry:** `06:59 LDN` close (`T-1`). Direction: `Forecast > Previous` → LONG; `Forecast < Previous` → SHORT (`F == P` skipped).
   * **Risk & Exit:** **10.8p SL / 44.4p TP** (`High R/R`) or **10p SL / 30p TP** (`Balanced`), exit at **`60m` (`08:00 LDN`)**.
   * **Performance (`2023–2025`, `n = 31`, `-3.5p` cost):** High R/R **`~+126.5p`**; Balanced **`+94.4p`** (`+9.44R`, `~+3.15R/yr`), **PF `1.53`**, WR `54.8%`, Max DD **`-40.5p`** (`-4.05R`). Stress test (`15p/45p`, `-5.0p`): **`+69.6p`** (PF `1.31`).

### Explicitly Excluded (Rejected by Data)
* **`USD/JPY` — US Core CPI (`1m` exit, `10p` SL):** `+204.2p` (`PF 2.47`) is heavily concentrated in two late-2022 shocks (`18.8%` WR).
* **`NZD/USD` — US NFP (`60m/5m/1m`):** All variants negative (`-30.8p` to `-111.3p`), including `SHORT`-only (`-41.2p` to `-63.7p`).
* **`XAU/USD` — US Unemployment Rate (`EOD` & `3m` Exit):** Unfiltered `EOD` models suffer extreme drawdowns (`-1132.0p` on `100p/300p`) and depend on single late-2025 outliers; `3m Exit` is flat after costs.

---

## Phase-by-Phase Summary

### Phase 1: USD/JPY – US CPI & Core CPI YoY (2022–2025)
| Strategy Variant | Macro Indicator | Filter & Rules | Trades | Net PnL (pips) | Key Observation |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V1 (Baseline)** | Headline CPI YoY | Any diff, 10p SL / 30p TP, 15m exit | 36 | -32.0 | Gross positive, costs erode edge; tight SL hit by noise. |
| **V2 (Filtered)** | Headline CPI YoY | `\|Diff\| > 0.1%`, 25p SL / 50p TP, 60m exit | 27 | -18.0 | Strong in 2022–2023, decayed in 2024–2025. |
| **V5 (Convex 1m)** | Core CPI YoY | Any diff, 10p SL, No TP, 1m auto-close | 32 | **+204.2** | **PF: 2.47**, **WR: 18.8%**, **Max DD: -105.0p**. Outlier-driven. |

### Phase 2: GBP/JPY – UK CPI YoY (2023–2025)
| Strategy Variant | Rules & Cost Assumption | Trades | Gross PnL | Net PnL | Net WR | PF | Max DD |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **High R/R (4.1:1)** | 10.8p SL / 44.4p TP, 60m exit (-3.5p) | 31 | ~ +235.0 | **~ +126.5** | — | — | — |
| **Balanced (3:1)** | 10p SL / 30p TP, 60m exit (-3.5p) | 31 | +202.9 | **+94.4** | 54.8% | **1.53** | **-40.5p** |
| **Stress Test (3:1)** | 15p SL / 45p TP, 60m exit (**-5.0p**) | 31 | +224.6 | **+69.6** | 48.4% | **1.31** | -60.0p |
| **Short-Term Exit** | 15p SL / No TP, 5m auto-close (-3.5p) | 31 | +88.8 | **-19.7** | 32.3% | 0.90 | -93.4p |

### Phase 3: NZD/USD – US NFP (2023–2025)
Across 35 evaluable releases, directional consensus alignment occurred only **42.9%** of the time. Every two-way variant finished negative (`Balanced 10/30 60m`: **-30.8p**, PF `0.84`; `High R/R 10.8/44.4`: **-39.0p**; `1m`: **-91.3p**; `5m`: **-92.3p**; `Stress 15/45 -4.0p`: **-111.3p**), as did every `SHORT`-only filtered variant (`-41.2p` to `-63.7p`).

### Phase 4: USD/CAD – US Advance GDP q/q (2015–2025)
* **Macro Pre-Screen (`40` evaluable, `3` excl.):** `24/40` (`60.0%`) same-direction overshoot (`p = 0.134`, 1-sided).
* **Full 16-Strategy Test:** All `6/6` Pre-News `EOD` variants finished net positive; all `6/6` short-horizon (`<=60m`) and `4/4` Post-News `08:35 NY` confirmation variants finished negative.
* **Out-of-Sample & Robustness (`25p SL / 75p TP / EOD`, `n = 38`):**
  * **Full `2015–2025`:** `+441.1p` gross, **`+346.1p`** net (`-2.5p` cost, **`21.5%` drag**), PF **`1.69`**, WR `47.4%`, Max DD `-192.5p`, `t = 1.41` (`SL: 17, EOD: 16, TP: 5`).
  * **OOS (`2015–2021`, `n = 26`):** **`+249.1p`**, PF **`1.70`** vs. **IS (`2022–2025`, `n = 12`):** **`+97.0p`**, PF **`1.67`**.
  * **Ex-2020 COVID (`n = 35`):** **`+340.4p`**, PF **`1.76`**, WR `48.6%`, `t = 1.45`.
  * **TP/SL Matrix (`20–35p SL × 50–120p / No TP`):** **28/28 cells net positive**, peaking along the `60–75p TP` ridge (`+228.7p` to `+346.1p`). *(Note: 4 of 5 TP hits occurred in 2015–2016.)*

### Phase 5: XAU/USD – US Unemployment Rate (2015–2025)
* **Macro Pre-Screen (`131` releases, `70` excl. `F == P`, `61` evaluable):** `27/47` (`57.4%`) overshoot ex-`A == F` (`SHORT XAU`: `66.7%`, `LONG XAU`: `35.7%`), dropping to `52.6%` ex-2020 and `42.9%` in `2022–2025`.
* **Unfiltered `2015–2025` (`1 pip = $0.10`, `-5.0p` cost, `n = 58`):** All variants suffered high drawdown and depended on late-2025 outliers (`60m 100p/300p`: **`+107.2p`**, PF `1.09`, DD `-567.4p`, `t = 0.22`; `EOD 100p/300p`: **`+73.5p`**, PF `1.02`, DD `-1132.0p`, `t = 0.07`; `EOD 50p/150p`: **`-966.4p`**; `EOD 25p/75p`: **`-440.0p`**).
* **Regime-Filtered Top 3 (`2021 H2 – 2024 H1` excluded, `n = 41`):**

| Strategy Variant | Trades | Gross (p) | Net (p) | Net R | WR (%) | PF | Max DD (p) | `t`-stat | Exits |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`60m: 100p / 300p`** | 41 | **+724.7** | **+519.7** | **+5.17** | **46.3%** | **2.04** | **-257.9** | **1.32** | Time (60m): 41 |
| `EOD: 100p / 300p` | 41 | +625.5 | +420.5 | +4.20 | 39.0% | 1.22 | -785.0 | 0.49 | EOD: 23, SL: 13, TP: 5 |
| `EOD: 150p / 450p` | 41 | +462.1 | +257.1 | +1.76 | 39.0% | 1.12 | -945.8 | 0.26 | EOD: 30, SL: 9, TP: 2 |

*Caveat: While `60m: 100p/300p` remained steadily positive before the late-2025 spike (zero SL hits in 60 minutes), excluding `2021 H2–2024 H1` is an in-sample filter and must be validated forward out-of-sample.*

---

## Roadmap
- [x] **Phase 1:** US CPI & Core CPI YoY on `USD/JPY` (`usdjpy_us_cpi_backtest.ipynb`)
- [x] **Phase 2:** UK CPI YoY on `GBP/JPY` (`gbpjpy_uk_cpi_backtest.ipynb`)
- [x] **Phase 3:** US Non-Farm Payrolls (NFP) on `NZD/USD` (`nzdusd_us_nfp_backtest.ipynb`)
- [x] **Phase 4:** US Advance GDP q/q on `USD/CAD`, 2015–2025 (`usdcad_us_gdp_backtest.ipynb`)
- [x] **Phase 5:** US Unemployment Rate on `XAU/USD`, 2015–2025 (`xauusd_us_unemployment_backtest.ipynb`)
- [ ] **Next Step:** Extend `GBP/JPY` UK CPI back to `2015–2025` for full OOS parity with `USD/CAD` GDP, and begin forward demo tracking on both core strategies.
