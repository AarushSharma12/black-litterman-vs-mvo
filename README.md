# Black–Litterman vs. mean–variance optimization

**ETF portfolio comparison in Python** — an end-to-end notebook that implements **Black–Litterman (Idzorek confidence)** and **sample-mean Markowitz (MVO)**, then evaluates them with **rolling out-of-sample backtests**, **input-stability checks**, **view-confidence sweeps**, and **turnover**.

---

## Why this exists

Mean–variance optimizers **react strongly** to estimated expected returns. This project isolates that issue on a **real multi-asset price panel**: same covariance and optimizer, different return inputs (sample mean vs BL posterior). The emphasis is on **robustness, interpretability, and honest OOS evaluation**—not on claiming a universal “best” model.

---

## Research question

> *For a fixed ETF universe and a transparent set of views, does Black–Litterman produce more stable weights and competitive or better risk-adjusted out-of-sample performance than naive sample-mean MVO, and how sensitive are the results to view confidence and small perturbations to $\hat{\mu}$?*

Answers are **numerical and period-specific**; the notebook reports them explicitly and states assumptions up front.

---

## Methods (summary)

| Piece | Details |
|--------|---------|
| **Returns** | Daily log returns; annualized $\hat{\mu}$, $\hat{\Sigma}$ (full sample for static plots; **rolling 252-day** window for the backtest) |
| **MVO** | Same quadratic mean–variance problem solved with `scipy.optimize.minimize` |
| **Black–Litterman** | Reverse optimization $\Pi = \lambda \Sigma w_{mkt}$; **equal-weight $w_{mkt}$** as cap-weight proxy; views on QQQ vs SPY and GLD; **Idzorek** mapping to $\Omega$; posterior mean $\mu_{BL}$ fed to the MVO solver |
| **Evaluation** | Static weight bars; cumulative wealth & summary stats; **noise-on-$\hat{\mu}$** stability boxplots; **confidence grid**; **turnover** time series |

---

## Repository layout

```text
├── README.md
├── LICENSE
├── requirements.txt
├── black_litterman_vs_mvo.ipynb   # full analysis
└── data/
    └── prices.csv                 # daily prices, wide format
```

---

## Setup

**Python 3.9+** recommended.

```bash
cd /path/to/this-repo
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook black_litterman_vs_mvo.ipynb
```

**Run:** *Kernel → Restart & Run All* from the **repository root** (so `data/prices.csv` resolves). The notebook also accepts a legacy `prices.csv` in the repo root if present.

---

## Results snapshot (qualitative)

Exact numbers are **in the notebook** and depend on the sample window and parameters.

| Dimension | Typical pattern on this data |
|-----------|------------------------------|
| **Static weights** | MVO more concentrated; BL smoother, closer to equilibrium with controlled tilts |
| **Rolling OOS** | BL **Sharpe** and drawdown profile often favorable vs MVO in the reported run |
| **Stability** | BL weight distributions under $\hat{\mu}$ noise **tighter** than MVO |
| **Turnover** | BL path often **lower** turnover than MVO between rebalances |
| **View confidence** | Low $c$ → near equilibrium; high $c$ → stronger view tilt |

These are **demonstrations under stated assumptions**, not guarantees for other universes or horizons.

---

## Tools & skills signaled

Python, NumPy, Pandas, SciPy optimization, Matplotlib, Jupyter; portfolio mathematics (mean–variance, Black–Litterman); **out-of-sample workflow**; **sensitivity analysis**; clear communication of assumptions and limitations.

---

## Limitations

- **Market proxy:** equal weights, not float-adjusted caps.  
- **Views:** illustrative, not a live forecasting stack.  
- **No transaction costs** in the wealth simulation (turnover reported separately).  
- **Single history** — no multi-period cross-validation or bootstrap CIs.  
- **Implementation risk** — numerical optimizer and constraints matter in production; this is a research-style baseline.

---

## Possible extensions

Capitalization-based $w_{mkt}$; costs and shorting constraints; factor priors; hierarchical shrinkage; walk-forward or combinatorial purged CV; export of figures for CI/docs.

---

## Disclaimer

Educational code for methodology demonstration. **Not investment advice.** Past backtested performance does not imply future results.
