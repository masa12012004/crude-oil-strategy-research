# Crude Oil → Indian Energy Equities — What a Date-String Join Costs You

A five-phase cross-asset study using crude oil (Brent/WTI) to trade Indian energy
equities on the NSE. The original hypothesis failed, a different one survived, and
the most useful number in the repository is produced by a **deliberate lookahead
control** that shows how much of an apparent edge a naive date merge invents.

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Walk-forward](https://img.shields.io/badge/walk--forward-12%20years-blue.svg)](#the-surviving-strategy)
[![Benchmark](https://img.shields.io/badge/benchmark%20checks-5%2F5%20passed-success.svg)](#is-it-a-signal-or-just-upstream-beta)
[![Holdout](https://img.shields.io/badge/holdout-SPENT-critical.svg)](#holdout-accounting)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## The lookahead control

The same signal, run through four execution variants. **V4 is not a strategy.**

| | Execution | Gross %/yr | Cost | **Net %/yr** | **Sharpe** | **t** |
|---|---|---:|---:|---:|---:|---:|
| **V1** | open[t] → open[t+1] *(the honest one)* | +15.09 | 1.97 | **+13.12** | **0.61** | **+2.08** |
| V2 | open[t] → close[t] — intraday only | +0.46 | 3.31 | −2.85 | −0.41 | −1.39 |
| V3 | close[t] → open[t+1] — overnight only | +28.15 | 23.98 | +4.17 | +0.45 | +1.53 |
| **V4** | close[t−1] → close[t] — **LOOKAHEAD** | +26.47 | 4.73 | **+21.74** | **1.97** | **+6.70** |

V4 enters at `close[t−1]`, *hours before the crude bar it trades on exists*. It is
the naive same-row join that any date-string merge produces. It returns **+21.74%/yr
at Sharpe 1.97 with t = 6.70** — numbers that would look like a discovery in any
writeup.

> **Roughly two thirds of the apparent edge, and two thirds of the apparent
> statistical significance, is unreachable.**

The reason this matters: NSE closes 15:30 IST, the MT5 crude daily bar closes at
broker-server midnight (~03:30 IST), i.e. **after** the NSE close. Matching on the
calendar date string silently trades tomorrow's information. Phases 1–3 did not make
this error — Phase 1 used `c[t] → c[t+1]`, Phase 2 open→close, Phase 3 open→open —
and V4 was built as a control precisely to price what the error is worth.

Anyone reading a cross-asset backtest across two exchanges in different timezones
should build their own V4 before believing the headline.

---

## The hypothesis that failed

**Premise:** crude is an input cost for oil-marketing companies (IOC, HPCL, BPCL) and
an output price for upstream producers (ONGC, Oil India), so the sign of the crude
beta should flip between them, and that asymmetry should be tradable.

The sign asymmetry is **real** — `outputs/phase4_direction_yf.csv`, 3,999 days:

| | Lagged beta to crude | t-stat | Up/down spread t |
|---|---:|---:|---:|
| **ONGC** (upstream) | **+0.184** | **+14.34** | +4.09 |
| **Oil India** (upstream) | **+0.159** | **+11.79** | +3.05 |
| HPCL (OMC) | **−0.107** | **−6.90** | −1.36 |
| BPCL (OMC) | −0.055 | −3.96 | −0.13 |
| IOC (OMC) | −0.033 | −2.62 | −1.09 |

**But the OMC side is not tradable.** Every clean lag IC on the OMC basket is ≈ 0,
and close-to-close execution has no edge at all. What did predict was the
**upstream-minus-OMC spread**: IC **+0.101** (2010–26) and **+0.153** (2021–26),
p < 0.001, same sign in 4 of 5 regimes, consistent across both data feeds.

And then the spread failed on cost:

> Phase 2: gross edge **+24.7%/yr**, cost bill **−25.3%/yr** at the turnover the
> signal demands. **2 of 8 checks passed.** Slowing it lifted net to +3.19%/yr at
> Sharpe 0.24 and −37% maxDD, positive in only 9 of 17 years.

A refining-margin rescue was then attempted and also failed: the 3-2-1 crack spread
built from RBOB and heating-oil futures is **genuinely independent of crude**
(corr 0.17, so a fair test) and still has no predictive power for OMCs at any horizon.

**What this leaves is a long/flat upstream strategy — the opposite side of the trade
the project was named for.** That reversal is reported rather than buried.

---

## The surviving strategy

**Long/flat ONGC + Oil India, timed by Brent momentum, entered at the open and held
to the next open, vol-targeted to 15% on asset volatility, leverage capped at 1.0.**

**+7.5%/yr, Sharpe 0.66, maxDD −24.7%**, over a 12-year walk-forward.

### Is it a signal, or just upstream beta?

`outputs/phase3b_benchmark_yf.txt`, 2015–2026:

| | Net %/yr | Vol | Sharpe | Max DD | Exposure |
|---|---:|---:|---:|---:|---:|
| **Structure B (walk-forward)** | **13.12** | 21.5 | **0.61** | −42.1 | 0.53, in market 63% |
| Buy & hold upstream (ONGC+OIL) | 8.72 | 30.5 | 0.29 | **−116.0** | 1.00 |
| Buy & hold Nifty | 9.41 | 16.3 | 0.58 | −48.5 | 1.00 |
| B, scaled to buy&hold exposure | 24.93 | 40.9 | 0.61 | −80.1 | — |

Regressed on upstream: **beta 0.526, alpha +8.54%/yr, alpha t = 2.03.**

**Random-timing control, 2,000 block-shuffled draws** keeping B's exact exposure
profile: random mean +1.85%/yr, 95th pct +9.04%. B's actual +13.12% sits at the
**99.4th percentile, one-sided p = 0.006.**

**5/5 checks passed** — beats buy&hold on return and Sharpe, positive alpha, alpha
t > 2, beats random timing. This is the only strategy in the portfolio that clears a
block-shuffled timing null, and it is why the project survived at all.

### Where the money actually comes from

Decomposing V1 is the most useful result in Phase 5:

- **V2, intraday only, is dead on costs.** Gross +0.46% against 3.31% cost. The
  intraday residual (ONGC +0.055, Oil India +0.040) is real and roughly an order of
  magnitude too small to survive a daily round trip. *Closes the "trade the intraday
  residual" idea completely.*
- **V3, overnight only, is where the money is and cannot be harvested alone.** Gross
  +28.15%/yr — more than V1's entire gross — but isolating it needs 250 round trips a
  year, costing 23.98% and leaving +4.17%.
- **V1 earns the overnight exposure cheaply by not round-tripping**: 1.97%/yr instead
  of 23.98%.

> V1 is best understood as **a cheap way to hold overnight crude-momentum exposure in
> upstream names.** It is not an intraday signal and never was. Its risk is overnight
> gap risk, and the strategy has no ability to react to it.

Phase 4 established that **70–104% of each stock's response to crude lands in the
overnight gap** that spans the crude bar's close — which is why the phantom edge
exists and why it cannot be reached.

---

## The regime filter, rejected twice

Phase 0's five named regimes are calendar slices chosen with hindsight. Phase 5 built
a causal substitute — trailing 60d Brent vol against the **expanding** 33rd/67th
percentile of its own history to date, crossed with the sign of trailing 120d Brent
return, giving six states.

Descriptively the six states are real and economically sensible. Then:

| | Net %/yr | Sharpe | Max DD | t |
|---|---:|---:|---:|---:|
| V1, no regime conditioning | **+13.12** | **0.61** | −42.1 | +2.08 |
| V5, 6-level on/off filter | +8.52 | 0.47 | −44.7 | +1.59 |
| V6, 6-level exposure scaling | +5.19 | 0.36 | −42.2 | +1.24 |

**Conditioning makes it monotonically worse**, and the monotonicity is what makes
this a confident rejection rather than a marginal one: if the regimes carried signal,
the gentler formulation should at least have helped.

**The failure mechanism is recorded**, because it generalises. Crude regimes persist
for years, so the filter sat out **two entire calendar years** — 2015 and 2016 both
fell in states training had marked as losing. It dodged 2015's −10.2% and missed
2016's **+27.5%**. With six levels and multi-year persistence the filter is not
making ~250 decisions a year; it is making a handful of multi-year bets, and 12 years
cannot judge them. The selected regime set changed **9 times in 12 years** — the
usual signature of fitting noise.

> Verdict: the regime structure is real as a description and must not be put in the
> position sizing.

### Two vol-targeting definitions, both printed

Phase 5 initially produced +12.30%/yr at Sharpe 0.80, against Phase 3c's +7.44/0.65.
That was not an improvement but a different definition, so both are published side by
side **so the headline cannot be picked afterwards**:

| Sizing rule | Net %/yr | Sharpe | Max DD |
|---|---:|---:|---:|
| Scale by trailing vol of the **asset** *(headline, more conservative)* | +7.53 | 0.66 | −24.7 |
| Scale by trailing vol of the **strategy's net PnL** | +12.30 | 0.80 | −30.1 |

The strategy-scaled version de-risks less only because the strategy is flat ~35% of
the time, which lowers its measured volatility. It is not more alpha.

---

## Holdout accounting

> **Holdout status: SPENT.** 2024–2026 was examined three times. It can no longer
> serve as a clean test for this strategy family. Phase 5 added two more looks at the
> same data.

Stated plainly because it determines what any future number from this repo is worth.
The only honest next step is forward paper trading, un-tuned.

### The feed conflict, resolved against the flattering explanation

Two crude feeds (MT5 live, 2021+; yfinance history, 2010+) selected different optimal
parameters. The benign explanation would be a feed artifact. It was not:

- Positions agree on **86.5%** of days; position correlation 0.881.
- At the MT5-selected parameters the yfinance feed gives Sharpe 1.23 vs MT5's 1.74 on
  the common window — close enough that the feed is not the story.
- **The same parameters over full history 2010–2026: net 1.56%/yr, Sharpe 0.12, maxDD
  −77.0%, t = 0.48**, positive in 10 of 17 years, with 2013 at −28.7% and 2016 at
  −16.9%.

So the strong recent numbers are a **sample-period effect, not a feed effect** —
which removed the last benign explanation for them.

---

## Interactive figures

`outputs/` carries two self-contained interactive HTML figures (open locally in any
browser, no server needed):

- **`crude_direction.html`** — per-stock crude beta, lagged beta, up/down asymmetry
  and sign agreement across the five energy names plus Nifty
- **`crude_vol_surface.html`** — the crude volatility surface the regime definition
  was built on

---

## Reproduce

```bash
git clone https://github.com/masa12012004/crude-oil-strategy-research.git
cd crude-oil-strategy-research
pip install -r requirements.txt       # requirements-mt5.txt for the live feed

python -I src/fetch_nse.py            # NSE OMC / upstream / macro daily
python -I src/fetch_crude_yf.py       # BZ=F / CL=F, history feed, 2010+
python -I src/fetch_crude.py          # MT5 UKOIL / USOIL, live feed, 2021+
python -I src/validate_crude.py       # are the two feeds interchangeable?
python -I src/build_panel.py yf       # LOOKAHEAD-SAFE panel  <-- the whole game
python -I src/phase1_ic.py yf         # Phase 1 gate
python -I src/phase1c_crack.py yf     # 3-2-1 crack spread test
python -I src/phase2_backtest.py yf   # Phase 2 cost wall
python -I src/phase3_walkforward.py yf
python -I src/phase3b_benchmark.py yf # 5/5 benchmark + random-timing control
python -I src/phase4_direction.py yf  # direction and volatility asymmetry
python -I src/phase5_rebuild.py yf    # V1-V6 execution variants and regime test
```

`src/build_panel.py` is the file to read first: it holds the alignment rule
(trade NSE day `t+1` from crude bar `t`, verified by **timestamp, not date string**;
forward-fill crude across the NSE calendar, never backfill) whose absence V4 prices.

Market data is not redistributed.

---

## Limitations

1. **V1's t is +2.08 across 12 walk-forward years and 4 of those years lost money**,
   worst −27.2%. Phase 5 explained that number; it did not strengthen it.
2. **Costs are modelled at 10 bps one-way, not measured.** V3's verdict is especially
   cost-sensitive — at 2 bps the overnight-only leg would look very different, and
   nobody here has priced real NSE open-auction fills.
3. **Single-feed strategy results.** MT5 crude history starts 2021-10, so a 12-year
   walk-forward cannot run on it. Phase 4's direction signs were confirmed on both
   feeds; the strategy numbers were not.
4. **Three tradables on daily bars.** Breadth is tiny, the three OMCs are ~0.8
   correlated with each other, and the parameter count was kept small for exactly
   that reason.
5. **Policy risk dominates and is unforecastable from OHLCV** — excise duty changes,
   LPG/kerosene subsidies, and government requests to hold pump prices move these
   names more than crude does.
6. **The regime definition is one of many.** Vol terciles and a 120-day trend sign
   were fixed before running and not tuned, which is right, but other causal regime
   definitions have not been excluded.
7. **The holdout is spent**, as above.

### What I would check first, as a reviewer

**(a)** Run your own V4 against `build_panel.py` — if the alignment rule is wrong
anywhere, the lookahead control is where it shows up, and it is the one result here
that transfers to any cross-timezone study. **(b)** The 10 bps cost assumption, since
the entire Phase 2 verdict and the V2/V3 decomposition hinge on it. **(c)** Whether
alpha t = 2.03 survives a longer sample — it is the thinnest of the 5/5 checks, and
the random-timing p = 0.006 is doing more work than the OLS alpha.

---

## Layout

```
.
├── src/
│   ├── build_panel.py          lookahead-safe alignment  <-- read first
│   ├── phase1_ic.py            lead/lag IC gate
│   ├── phase1c_crack.py        3-2-1 crack spread test
│   ├── phase2*_*.py            backtest, lookback sweep, feed conflict
│   ├── phase3*_*.py            walk-forward, benchmark, vol targeting
│   ├── phase4_direction.py     direction and volatility asymmetry
│   └── phase5_rebuild.py       V1-V6 execution variants, 6-level regime test
├── research/                   phase findings and gate decisions
└── outputs/                    phase reports, direction tables, interactive HTML
```

## License

MIT — see [LICENSE](LICENSE).

**Not investment advice.** The headline strategy is long/flat upstream equity at
+7.5%/yr and Sharpe 0.66 with a −24.7% drawdown, on a spent holdout, with modelled
rather than measured costs. The repository's value is the method, not the number.
