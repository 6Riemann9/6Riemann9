# Xinkang Zhang (张馨康)

[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5524--7050-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0007-5524-7050)
[![Preprint DOI](https://img.shields.io/badge/Zenodo_Preprint-10.5281%2Fzenodo.24563692-007ec6.svg)](https://doi.org/10.5281/zenodo.24563692)
[![Code DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24563479.svg)](https://doi.org/10.5281/zenodo.24563479)

Independent Researcher  
**B.Eng. in Communication Engineering**, Wuhan University (2021–2025)  
Contact: `3203235490@qq.com`

---

### Research Interests

- **Test-Time Scaling & Inference-Time Alignment**: Best-of-$N$ ($BoN$) scaling limits, verifier overoptimization, and reward hacking phase transitions.
- **Statistical Learning & Minimax Theory**: Finite-sample calibration–compute tradeoffs, quantile spacings, and cross-prompt heterogeneity (Simpson confounding & sample standardization boundaries).
- **Multi-Verifier Ensembles**: Correlation asymmetry, spectral safety paths, and extreme-value copula tail dependence.

---

### Featured Research

#### [**Joint Calibration–Compute Limits of Best-of-$N$ Scaling: Minimax Theory, Prompt Heterogeneity, and an Empirical Audit**](https://github.com/6Riemann9/test-time-scaling-theory)

- **Joint $(M, N)$ Minimax Limits & All-$\beta$ Spacings**: Establishes the decoupled minimax excess regret $\Theta\big((\frac{\ln M}{M})^{\frac{\beta}{2\beta+1}} + N^{-\beta}\big)$ and balance threshold $N_{\mathrm{balance}}(M) \asymp (M/\ln M)^{\frac{1}{2\beta+1}}$ on uniformly $\beta$-smooth classes, extended to unknown marginals via sample-split Pyke spacings for every $\beta > 0$.
- **Prompt Heterogeneity & General-$(\pi_0,\pi_1)$ Sample $Z$-Scores**: Derives grid-free Simpson slope masking, tight $N=2$ rank ceilings, and an exact two-sided tail limit $\frac{\pi_1}{\pi_0+\pi_1}$ for online sample Z-standardization (identifying both a right-half zero-loss condition at $\pi_0=0,\pi_1>0$ and an unconstrained left-tail overtake trap, alongside strict ceiling losses whenever $\pi_0>0$).
- **Large-Scale Empirical Audit (1,034,491 Trajectories, 80 Offline Tests)**: Evaluates five benchmark–verifier settings (`AceMath-RewardBench`, `Strategic-TTC`, `OlympiadBench`, `RewardBench-2`) plus `RewardBench-1`, showing why minimal holdout gating (`Hybrid-Fixed`) preserves `Raw-BoN` on clean benchmarks (`0.00 pp` net clean gain) as pure risk control, and why low-prior interior prompts sustain Z-score downturns under counterfactual $\hat{\pi}_0 = 0$ filtering.

---

### Academic Identifiers

- **ORCID**: [0009-0007-5524-7050](https://orcid.org/0009-0007-5524-7050)
- **GitHub**: [@6Riemann9](https://github.com/6Riemann9)
- **Zenodo Preprint**: [`10.5281/zenodo.24563692`](https://doi.org/10.5281/zenodo.24563692)
- **Zenodo Code Archive**: [`10.5281/zenodo.24563479`](https://doi.org/10.5281/zenodo.24563479)
