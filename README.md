## Hi, I'm Hanniel Kouamé 👋

Master of Mathematical Finance student at the **University of Toronto**, with an Honours BSc in Statistics
(minor in Computer Science, magna cum laude) from the University of Ottawa.

I build quantitative models end to end. Each project has the math, a C++ or Python engine, tests against
closed-form answers, and a validation report that says what works and where it breaks.
My NSERC research on **Malliavin calculus and SPDEs with Lévy noise** led to a co-authored paper in
*Statistics & Probability Letters*.

📍 Toronto · 🇨🇦🇨🇮 English / French · [LinkedIn](https://www.linkedin.com/in/hannielkouame/)

---

### Projects

| Project | What it does | Highlights |
|---|---|---|
| **[Counterparty Credit Risk & XVA Engine](https://github.com/hannielkouame/cva-engine)** · [▶ live app](https://hanniel-cva-engine.streamlit.app) | Hull-White exposure engine (C++) for a netted swap portfolio: CVA, DVA, FVA, KVA, collateral, wrong-way risk, SA-CCR | Exposure validated against Jamshidian swaption prices (< 0.35%); CVA Greeks and an 8-instrument hedge removing 90–99% of single-factor risk |
| **[Malliavin Greeks for Jump Models](https://github.com/hannielkouame/malliavin-greeks)** | Monte Carlo Greeks for digital options under Merton jump-diffusion: bump vs Malliavin weights; C++ engine; S&P 500 calibration; neural pricer | 78× fewer paths for 1% Delta accuracy; proof that the weights stay valid with jumps; calibrated to 743 SPX options |
| **[Segregated Fund Guarantee Validation](https://github.com/hannielkouame/segfund-validation)** | Independent validation of a Monte Carlo GMMB/GMDB model: closed-form benchmark, convergence, Greeks, stress tests, RSLN2 regime-switching challenger, Excel/VBA reconciliation | Matches the benchmark within 1.2 standard errors; challenger shows tail risk 2.5× higher (CTE95), leading to a High-rated finding |
| **[Stress-Test Output Checker](https://github.com/hannielkouame/stress-test-output-checker)** | Layered checker (Python + SQL) for credit stress-test outputs (EL, CET1, commentary): independent recalculation, reconciliation, anomaly detection, LLM reviewer | Catches 100% of 750 planted errors; reconciliation rules also written as 15 SQL queries |

### Tools

**Languages:** Python · C++ · R · SQL · Excel/VBA
**Quant:** Monte Carlo · stochastic calculus · interest-rate & credit models · XVA · model validation
**Libraries:** NumPy · pandas · SciPy · PyTorch · pybind11 · Streamlit · pytest
