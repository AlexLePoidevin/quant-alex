# Comomentum: Inferring Arbitrage Activity from Return Correlations

| | |
|---|---|
| **Authors** | Dong Lou, Christopher Polk (London School of Economics) |
| **Year** | 2022 (*Review of Financial Studies* 35(7), 3272–3302); first draft 2012, notes from the January 2014 working paper |
| **Type** | Paper, 54pp. US data 1964–2010, plus 19 non-US markets, hedge funds and currencies |
| **PDF** | Not hosted in this repository (no open licence) |
| **Find it** | [doi.org/10.1093/rfs/hhab117](https://doi.org/10.1093/rfs/hhab117) · or [search Google Scholar](https://scholar.google.com/scholar?q=%22Comomentum%3A+Inferring+Arbitrage+Activity+from+Return+Correlations%22) |
| **BibTeX** | `lou2022comomentum` |
| **Status** | Read: §2 (why crowding shows up as comovement), §3 (the measure), Table III (momentum returns by comomentum quintile) |

## What it is

A way to measure how crowded a strategy is from returns alone, and evidence that crowding
turns momentum from a stabilising strategy into a destabilising one.

- **The measure (§3).** Each month, sort stocks into deciles on 12-month return, skipping
  the last month. Over the ranking year:
  - take each loser-decile stock's 52 weekly returns;
  - compute its partial correlation with the rest of the decile, controlling for the
    Fama–French three factors;
  - average across the decile.

  That average is **comomentum**: excess comovement among the stocks momentum traders
  would hold. Winner and loser versions behave alike (correlation 0.52). It ranges from
  0.03 to 0.29 around a mean of 0.12, is persistent, and is distinct from the average
  stock's excess correlation.
- **Why it works (§2).** Arbitrageurs buy and sell whole portfolios at once, while
  investors trading on news trade one stock at a time. If the portfolio trades move
  prices, they leave excess comovement behind. Momentum has **no fundamental anchor**
  (Stein 2009): a past winner may be underpriced or may already have been bought by
  others, and no single trader can tell how much capital is already in the trade.
- **Main result.**
  - Low comomentum: momentum profits are positive and do not reverse, which is
    underreaction being corrected.
  - High comomentum: returns over the following two years are negative, which is
    overreaction from crowded trading.
  - Highest vs lowest comomentum quintile: 10.4% lower returns in year 1 and 14.4% lower
    in year 2. This survives three-factor adjustment and controls for past market return
    and volatility.
  - High comomentum also forecasts higher volatility and more negative skewness, so
    crashes are more likely when the trade is crowded. The effect is stronger in the
    second half of the sample, as hedge funds grew.
- **Anchored strategies behave the opposite way.** For value, the same measure
  (**covalue**) moves with the value spread and *positively* forecasts value returns,
  with no reversal. Short-term reversal behaves like value.
- **Further checks:**
  - **Stock level:** a stock's covariance with other momentum stocks forecasts its own
    returns beyond the momentum characteristic, then reverses.
  - **International:** in all 19 large non-US markets, comomentum predicts weaker
    momentum. Trading momentum only where comomentum is low earns about 8% a year
    long-short after global factors.
  - **Hedge funds:** long-short equity funds cut momentum exposure when comomentum is
    high; smaller funds time it better.
  - **Currencies:** the same pattern holds in FX momentum.

## Why it's in the library

**Factor premia vary over time partly because of who is trading them.** McLean and
Pontiff show that premia shrink once arbitrage capital arrives. This paper gives a way to
*measure* that capital from prices, and shows that crowding into an unanchored strategy
can overshoot rather than merely erode the premium. It is a model-free, return-based
crowding signal: residual correlation among the stocks a strategy would hold. It applies to
any portfolio strategy, including as a conditioning variable for when a factor is likely to
crash.

## Links

- [[mclean-pontiff-2016]] — anomaly returns decay after publication; this measures the
  arbitrage capital behind that decay
- [[ilmanen-et-al-2021-how-do-factor-premia-vary-over-time]] — a century of time-varying
  factor premia and the limits of timing them
- [[carhart-1997]] — the momentum factor whose crowding is measured here
- [[asness-et-al-2014-fact-fiction-and-momentum-investing]] — the practitioner case for
  momentum
- [[butt-virk-2020-momentum-crashes-and-variations-to-market-liquidity]] — another
  conditioning variable for momentum crashes
