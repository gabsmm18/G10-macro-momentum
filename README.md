# G10 Macro Momentum: Trading Bonds, Equities and Currencies on Trends in Fundamentals

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabsmm18/g10-macro-momentum/blob/main/notebooks/macro_momentum.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Data](https://img.shields.io/badge/data-FRED%20%7C%20OECD%20%7C%20BIS-lightgrey)

A systematic global macro strategy that positions in **10 government bond markets, 10 equity markets and 9 currencies** according to how the economy has been changing over the past year:

- **Growth** accelerating or slowing.
- **Inflation** rising or falling.
- **Competitiveness** (the currency's recent depreciation).
- **Monetary policy** tightening or easing.
- **Risk sentiment** (the local equity market's trend).

It follows the framework of Brooks (2017), *A Half Century of Macro Momentum* (AQR), rebuilt entirely on free public data and evaluated **net of transaction costs and without look-ahead**.

The idea is simple: markets absorb macroeconomic news gradually. After a year of accelerating growth, equities tend to keep rising and bonds to keep falling. A strategy that follows the *fundamental* trend, rather than the price trend, can capture that slow adjustment.

---

## Key results (Jan 1990 – Dec 2026, monthly, net of costs, 10% volatility target)

| | Ann. return | Ann. vol | Sharpe | t-stat (NW) | Sortino | Max DD | Skew | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Macro momentum (all)** | **5.6%** | 8.4% | **0.66** | **3.68** | 1.09 | −22.4% | +0.11 | 61% |
| Bonds | 3.2% | 10.2% | 0.32 | 1.50 | 0.47 | −41.3% | −0.12 | 55% |
| Equities | 4.5% | 10.4% | 0.43 | 2.51 | 0.67 | −24.4% | −0.03 | 57% |
| Currencies | 5.1% | 10.3% | 0.49 | 2.92 | 0.83 | −28.3% | +0.61 | 55% |
| Long-short books | 4.2% | 8.7% | 0.48 | 2.86 | 0.75 | −22.7% | −0.05 | 56% |
| Directional books | 6.0% | 10.1% | 0.60 | 3.36 | 0.95 | −35.8% | −0.23 | 60% |

**What the numbers say**

- **The strategy works, and the result is statistically robust.** It has a Sharpe ratio of 0.66 with a Newey–West t-statistic of 3.7 over 37 years. All 12 asset-class × theme blocks have a positive Sharpe, and no single block drives the result.
- **It pays when equities crash.** In the 10 worst quarters for US equities (average −17.3%), the strategy gained on average **+4.6%** a quarter. In the 10 best quarters it was roughly flat (−0.7%). This "crisis smile" is the most valuable property of global macro inside a portfolio.
- **It is uncorrelated with traditional assets and with FX carry.** Monthly correlations are −0.09 with US equities, −0.09 with US 10-year bonds and −0.13 with a G10 FX carry portfolio.
- **Diversification does the work.** The asset-class books have Sharpe ratios of 0.32–0.49 and are almost uncorrelated with each other (0.01–0.09). Combined, they reach 0.66.
- **Robust to design choices.** Sharpe ranges from 0.45 to 0.66 across the variants tested (lookback, long-short vs directional only, removing the price-based theme, doubling costs, starting in 2000 or 2010).

![Cumulative returns by asset class](figures/cumulative_returns.png)

---

## 1. Motivation

Global macro funds make money by forming a view on the economy (growth, inflation, central banks) and expressing it across bonds, equities and currencies. Brooks (2017) shows that a large part of this can be **systematised**: take long positions in assets whose fundamentals are improving and short positions in those whose fundamentals are deteriorating. The original study reports a Sharpe ratio of about 1.2 over 1970–2016, gross of costs, with negative correlation to equities.

This project asks whether the effect survives in a fully replicable, out-of-the-box version:
- free data only (no Bloomberg, no analyst forecasts);
- realistic transaction costs;
- a conservative treatment of data timing.

---

## 2. Data

| Variable | Source | Used for |
|---|---|---|
| 10-year government bond yields | OECD (`DF_FINMARK`), FRED (`IRLTLT01…`, `GS10`) | Bond returns |
| 3-month interbank rates | OECD (`DF_FINMARK`), FRED; extended with €STR, SONIA and Fed funds | Cash rates, carry, monetary-policy signal |
| Share price indices | OECD (`DF_FINMARK`), FRED (`SPASTT01…`) | Equity returns, risk-sentiment signal |
| Composite leading indicators | OECD (`DF_CLI`), FRED | Growth signal |
| Consumer price indices | FRED, OECD (`DF_PRICES_ALL`), BIS | Inflation signal |
| Spot exchange rates | FRED (Fed H.10 daily fixings) | Currency returns, trade signal |

**Markets:** US, euro area (Germany for bonds and equities), UK, Japan, Switzerland, Australia, New Zealand, Canada, Norway and Sweden.

For every series the pipeline uses the **freshest available source** and splices older sources backwards, matching levels at the first common date. Two OECD requests download all countries at once, and every download is cached.

---

## 3. Methodology

### 3.1 Asset returns (monthly, in excess of local cash)

**10-year government bonds**, with $`y`$ the yield, $`i`$ the 3-month rate (both in %) and $`D = 7.5`$ the modified duration:

```math
r^{B}_{k,t} = \frac{y_{k,t-1}}{1200} - D\,\frac{y_{k,t} - y_{k,t-1}}{100} - \frac{i_{k,t-1}}{1200}
```

**Equity indices**, with $`P`$ the share price index:

```math
r^{E}_{k,t} = \ln P_{k,t} - \ln P_{k,t-1} - \frac{i_{k,t-1}}{1200}
```

**Currencies** (long the foreign currency against USD; $`S`$ in USD per unit of foreign currency):

```math
r^{FX}_{k,t} = \ln S_{k,t} - \ln S_{k,t-1} + \frac{i_{k,t-1} - i_{US,t-1}}{1200}
```

### 3.2 Macro signals (12-month changes)

| Theme | Signal | Equities | Currencies | Bonds |
|---|---|:-:|:-:|:-:|
| Growth | $`\Delta_{12}\,\text{CLI}_{k,t}`$ | + | + | − |
| Inflation | $`\Delta_{12}\,\pi_{k,t}`$, with $`\pi`$ = y/y CPI inflation | − | + | − |
| Trade | depreciation vs an equal-weighted G10 basket over 12 months | + | − | − |
| Monetary policy | $`\Delta_{12}\, i_{k,t}`$ (3-month rate) | − | + | − |
| Risk sentiment | 12-month local equity excess return | + | + | − |

`+` means a rising measure is a buy signal for that asset, `−` a sell signal. The economics behind each sign:

- **Growth up:** profits rise (equities +), rate hikes ahead (bonds −), capital inflows (currency +).
- **Inflation up:** the central bank tightens (bonds −, equities −), and higher expected rates attract capital (currency +).
- **Currency depreciated:** exporters become more competitive (equities +), easier financial conditions push yields higher (bonds −), and the currency trend persists (currency −).
- **Tightening:** higher discount rates (equities −, bonds −) and a higher carry (currency +).
- **Equities rallying:** risk-on is good for equities and the local currency and bad for safe-haven bonds.

As in Brooks (2017), growth and inflation are averaged into a single **business-cycle** theme, so there are 4 themes.

### 3.3 Two ways to trade each signal

**Long-short (relative value).** For asset class $`a`$ and theme $`j`$, markets are ranked by the signed signal $`s_{k,t}`$:

```math
w_{k,t} = \frac{\operatorname{rank}(s_{k,t}) - \overline{\operatorname{rank}}_t}{\tfrac12\sum_k \left|\operatorname{rank}(s_{k,t}) - \overline{\operatorname{rank}}_t\right|}
```

The weights sum to zero: these books are neutral to the global bond, equity or dollar market.

**Directional.** Each market is long or short according to the sign of its own trend, sized to equal risk:

```math
w_{k,t} = \frac{1}{N_t}\,\frac{\operatorname{sign}(s_{k,t})}{\hat\sigma_{k,t}}
```

where $`\hat\sigma_{k,t}`$ is the trailing 36-month volatility of market $`k`$. Two adjustments are made:
- for currencies the signal is measured **relative to the US**, since every FX trade is against the dollar;
- for equity risk sentiment the trend is compared with its long-run average, since equities rise on average.

### 3.4 Volatility targeting and aggregation

Each of the **24 portfolios** (3 asset classes × 4 themes × 2 types) is scaled to 10% volatility **ex ante**:

```math
L_t = \frac{10\%}{\hat\sigma^{p}_{t}}, \qquad \hat\sigma^{p}_{t} = \sqrt{12}\cdot \operatorname{std}\left(r^{p}_{t-35},\dots,r^{p}_{t}\right)
```

The final strategy is the equal-weighted average of the 24, rescaled to 10% with the same rule.

**Transaction costs** are 1 bp (bonds), 2 bp (equities) and 3 bp (currencies) per unit of notional traded, including the turnover caused by changes in leverage.

### 3.5 No look-ahead

- **Release lags:** CPI is used one month after the reference month (one quarter after for Australia and New Zealand), and the leading indicator one month after.
- **Monthly averages:** the OECD yield and share-price data are monthly averages. The return from the average of month $`t`$ to the average of month $`t+1`$ starts in the middle of month $`t`$, before a signal dated end-$`t`$ is known. Positions in bonds and equities therefore earn the return of month $`t+2`$. Currencies use month-end fixings and earn month $`t+1`$. This is conservative and costs some performance, but it removes a well-known source of spurious predictability.
- **Placebo test:** on synthetic random data the full pipeline produces a Sharpe ratio close to zero.

---

## 4. Results

### 4.1 Every building block contributes

| Sharpe ratio | Business cycle | Trade | Monetary policy | Risk sentiment |
|---|---:|---:|---:|---:|
| Bonds | 0.18 | 0.21 | 0.13 | 0.22 |
| Equities | 0.13 | 0.29 | 0.37 | 0.25 |
| Currencies | 0.24 | 0.12 | 0.31 | 0.27 |

![Sharpe by asset class and theme](figures/sharpe_grid.png)

No block is spectacular on its own (Sharpe 0.12–0.37), but all are positive and they are weakly correlated. Monetary policy works best for equities and currencies: central-bank cycles are persistent, and markets underreact to them.

### 4.2 Crisis behaviour: the "smile"

| Average quarterly return | Macro momentum | US equities |
|---|---:|---:|
| 10 worst quarters for US equities | **+4.64%** | −17.31% |
| 10 best quarters for US equities | −0.65% | +12.65% |
| All quarters | +1.40% | +0.90% |

![Quarterly returns vs equities](figures/smile.png)

When the economy turns, growth and risk-sentiment signals turn negative within months. The strategy then shorts equities and buys bonds just as the sell-off deepens. In good times it is mostly neutral, so its overall correlation with equities is slightly negative (−0.09).

### 4.3 Correlations

| Monthly return correlation with | Macro momentum |
|---|---:|
| US equities | −0.09 |
| US 10y Treasuries | −0.09 |
| G10 FX carry | −0.13 |

### 4.4 Stability over time

![Rolling 36-month Sharpe](figures/rolling_sharpe.png)

Calendar-year returns, %:

| 1990 | 1991 | 1992 | 1993 | 1994 | 1995 | 1996 | 1997 | 1998 | 1999 | 2000 | 2001 | 2002 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 9.2 | −0.8 | 11.2 | 10.2 | 11.5 | −5.8 | 9.2 | 23.9 | 9.4 | −2.8 | −0.9 | 8.2 | 17.8 |

| 2003 | 2004 | 2005 | 2006 | 2007 | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 | 2014 | 2015 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 5.5 | 1.2 | 12.0 | −0.6 | 1.5 | **22.6** | 3.0 | 1.9 | −4.4 | 2.2 | 6.3 | 1.3 | 10.8 |

| 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| −0.5 | 7.6 | 18.0 | −10.3 | −6.5 | 1.1 | **20.9** | 5.6 | 2.5 | −0.7 | 5.6 |

- **Best years:** 2008 (+22.6%), the global financial crisis, and 2022 (+20.9%), the global inflation and tightening shock. Both were macro-driven regimes in which fundamentals trended strongly.
- **Worst stretch:** 2019–2021 (max drawdown −22%). The V-shaped COVID reversal is the classic difficulty for any trend-based strategy, because the signals were still bearish when markets rebounded.
- **Recent decade:** performance is weaker after 2010 (Sharpe 0.45). Zero rates and quantitative easing compressed macro dispersion across countries.

### 4.5 Robustness

| Variant | Sharpe | t-stat | Max DD |
|---|---:|---:|---:|
| Baseline (12m changes, all themes, LS + directional) | 0.66 | 3.68 | −22.4% |
| 6-month changes | 0.58 | 3.37 | −23.7% |
| Long-short only | 0.48 | 2.86 | −22.7% |
| Directional only | 0.60 | 3.36 | −35.8% |
| Without risk sentiment (no price-based theme) | 0.59 | 3.36 | −21.8% |
| Business cycle + monetary policy only | 0.49 | 2.74 | −30.9% |
| Transaction costs × 2 | 0.57 | 3.17 | −25.1% |
| Start in 2000 | 0.55 | 2.61 | −22.4% |
| Start in 2010 | 0.45 | 1.90 | −22.4% |

Removing the equity-trend theme leaves a Sharpe of 0.59. The strategy is therefore **not price momentum in disguise**: the purely fundamental signals carry most of the result.

---

## 5. Current view (signals at December 2026, positions for January 2027)

![Fundamentals now](figures/signals_now.png)

![Target positions](figures/positions_now.png)

| Market | 10y bond | Equities | Currency vs USD |
|---|---:|---:|---:|
| US | −0.03 | −0.11 | – |
| Euro area | −0.81 | −0.06 | −0.07 |
| UK | +0.07 | +0.02 | −0.15 |
| Japan | +0.04 | −0.05 | +0.07 |
| Switzerland | −0.84 | +0.20 | −0.06 |
| Australia | **+0.95** | **−0.39** | −0.18 |
| New Zealand | −0.03 | +0.04 | −0.13 |
| Canada | −0.46 | +0.08 | +0.16 |
| Norway | −0.07 | −0.06 | **+0.29** |
| Sweden | −0.75 | +0.16 | −0.19 |

*Notional weights as a fraction of capital at the 10% volatility target. Bond positions are larger because 10-year bonds are less volatile than equities and currencies.*

**Reading the table**

- **Australia** is the clearest macro story: the leading indicator is falling and inflation is decelerating. That gives long Australian bonds and short Australian equities.
- **European duration is short** (euro area, Switzerland, Sweden). Euro-area inflation has picked up over the year, and European currencies have weakened against the G10 basket.
- **Long NOK:** strong risk sentiment in Norway, with the equity market up more than 20% over the year.

---

## 6. Limitations

- **Leading indicators:** the OECD no longer publishes composite leading indicators for Switzerland, New Zealand, Norway and Sweden. After their last release these countries drop out of the growth signal, which is then based on 6 markets.
- **Revised data:** CLI and CPI are taken as currently published, not as first released (real-time vintages). This slightly flatters the growth and inflation signals.
- **Proxies:** bond returns use a constant-duration approximation, and equity returns exclude dividends. Cash returns are funded at the local 3-month rate rather than with futures.
- **History:** the euro starts in 1999, so the euro currency enters the FX book only from then.
- **Not included:** the paper's fourth asset class (short-term interest-rate futures) and analyst forecasts.

---

## 7. How to run

1. Open the notebook in Colab with the badge at the top.
2. Get a free API key from [FRED](https://fred.stlouisfed.org/docs/api/api_key.html) and add it in **Colab Secrets** as `FRED_API_KEY`. Never paste it into the notebook.
3. Run all cells. Downloads are cached in `data_cache/`.

```
├── notebooks/macro_momentum.ipynb   # full analysis with outputs
├── src/macro_momentum.py            # data pipeline, signals, portfolios, statistics
├── figures/                         # charts used in this README
└── requirements.txt
```

---

## References

- Brooks, J. (2017). *A Half Century of Macro Momentum*. AQR Capital Management.
- Brooks, J., Feilbogen, N., Ooi, Y. H. and Akant, A. (2024). *Economic Trend*. AQR / SSRN.
- Moskowitz, T., Ooi, Y. H. and Pedersen, L. H. (2012). *Time Series Momentum*. Journal of Financial Economics.
- Asness, C., Moskowitz, T. and Pedersen, L. H. (2013). *Value and Momentum Everywhere*. Journal of Finance.
- Novy-Marx, R. (2015). *Fundamentally, Momentum is Fundamental Momentum*. NBER Working Paper.

---

*Part of my portfolio of systematic macro strategies. See also the [Macro Strategy Monitor](https://gabsmm18.github.io/Macro-Strategy-Monitor/), which tracks all strategies weekly, and [G10 FX Carry, Value & Momentum](https://github.com/gabsmm18/g10-fx-carry-value-momentum).*

Mattia Mariani · MSc Applied Economics and Finance, Copenhagen Business School · mattia.mariani02@gmail.com
