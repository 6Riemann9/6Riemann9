<div align="center">

<picture>
  <img src="./assets/p5r-banner.png" alt="Persona 5 Royal Style Anime Banner" width="100%" />
</picture>

<picture>
  <img src="./assets/p5r-calling-card.svg" alt="6Riemann9 Calling Card" width="100%" />
</picture>

<br />

[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5524--7050-E60012?style=for-the-badge&logo=orcid&logoColor=FFD100&labelColor=0B0B0F)](https://orcid.org/0009-0007-5524-7050)
[![Zenodo Preprint](https://img.shields.io/badge/PREPRINT-10.5281%2Fzenodo.24563692-0B0B0F?style=for-the-badge&logo=zenodo&logoColor=FFFFFF&labelColor=E60012)](https://doi.org/10.5281/zenodo.24563692)
[![Zenodo Code](https://img.shields.io/badge/CODE_DOI-10.5281%2Fzenodo.24563479-E60012?style=for-the-badge&logo=zenodo&logoColor=FFFFFF&labelColor=0B0B0F)](https://doi.org/10.5281/zenodo.24563479)
[![WHU](https://img.shields.io/badge/WUHAN_UNIV-B.ENG._2021--2025-0B0B0F?style=for-the-badge&labelColor=E60012)](https://github.com/6Riemann9)
[![Contact](https://img.shields.io/badge/EMAIL-3203235490%40qq.com-E60012?style=for-the-badge&logo=maildotru&logoColor=FFD100&labelColor=0B0B0F)](mailto:3203235490@qq.com)

</div>

<div align="center">
  <picture>
    <img src="./assets/p5r-divider.svg" alt="" width="100%" />
  </picture>
</div>

## 🎭 METAVERSE TELEMETRY

<div align="center">

<picture>
  <img src="./metrics.p5r.overview.svg" alt="6Riemann9 P5R GitHub Overview & 3D Isocalendar" width="100%" />
</picture>

<picture>
  <img src="./metrics.p5r.activity.svg" alt="6Riemann9 P5R Notable Contributions, PR Follow-up & Achievements" width="100%" />
</picture>

</div>

<div align="center">
  <picture>
    <img src="./assets/p5r-divider.svg" alt="" width="100%" />
  </picture>
</div>

## 🃏 PALACE ARCHIVES // FEATURED RESEARCH & INTERESTS

<div align="center">
  <picture>
    <img src="./assets/p5r-takemi-cutin.png" alt="Tae Takemi — Death Arcana · Empirical Trials & Research" width="100%" />
  </picture>
</div>

<br />

- **Test-Time Scaling & Inference-Time Alignment**: Best-of-N (BoN) scaling limits, verifier overoptimization, and reward hacking phase transitions.
- **Statistical Learning & Minimax Theory**: Finite-sample calibration–compute tradeoffs, quantile spacings, and cross-prompt heterogeneity (Simpson confounding & sample standardization boundaries).
- **Multi-Verifier Ensembles**: Correlation asymmetry, spectral safety paths, and extreme-value copula tail dependence.

### ✦ [**Joint Calibration–Compute Limits of Best-of-N Scaling: Minimax Theory, Prompt Heterogeneity, and an Empirical Audit**](https://github.com/6Riemann9/test-time-scaling-theory)

Establishes tight finite-sample minimax bounds for Best-of-N calibration–compute allocation, exact online Z-score standardization limits under prompt heterogeneity, and a **1,034,491-trajectory** empirical audit across five verifier–benchmark suites.

<details>
<summary>🃏 Expand Key Theorems & 1,034,491-Trajectory Empirical Audit</summary>

- **Joint $(M, N)$ Minimax Limits & All-$\beta$ Spacings**: Establishes the decoupled minimax excess regret $\Theta\big((\frac{\ln M}{M})^{\frac{\beta}{2\beta+1}} + N^{-\beta}\big)$ and balance threshold $N_{\mathrm{balance}}(M) \asymp (M/\ln M)^{\frac{1}{2\beta+1}}$ on uniformly $\beta$-smooth classes, extended to unknown marginals via sample-split Pyke spacings for every $\beta > 0$.
- **Prompt Heterogeneity & General-$(\pi_0,\pi_1)$ Sample $Z$-Scores**: Derives grid-free Simpson slope masking, tight $N=2$ rank ceilings, and an exact two-sided tail limit $\frac{\pi_1}{\pi_0+\pi_1}$ for online sample Z-standardization (identifying both a right-half zero-loss condition at $\pi_0=0,\pi_1>0$ and an unconstrained left-tail overtake trap, alongside strict ceiling losses whenever $\pi_0>0$).
- **Large-Scale Empirical Audit (1,034,491 Trajectories, 80 Offline Tests)**: Evaluates five benchmark–verifier settings (`AceMath-RewardBench`, `Strategic-TTC`, `OlympiadBench`, `RewardBench-2`) plus `RewardBench-1`, showing why minimal holdout gating (`Hybrid-Fixed`) preserves `Raw-BoN` on clean benchmarks (`0.00 pp` net clean gain) as pure risk control, and why low-prior interior prompts sustain Z-score downturns under counterfactual $\hat{\pi}_0 = 0$ filtering.

</details>

<div align="center">
  <picture>
    <img src="./assets/p5r-divider.svg" alt="" width="100%" />
  </picture>
</div>

## 🗡️ CONFIDANTS // OPEN-SOURCE AI INFRA CONTRIBUTIONS & PROJECTS

<div align="center">
  <picture>
    <img src="./assets/p5r-makoto-cutin.png" alt="Makoto Niijima (Queen) — Priestess Arcana · AI Infra & Systems" width="100%" />
  </picture>
</div>

<br />

| Ecosystem | Repository | Focus Area | Status |
| :--- | :--- | :--- | :--- |
| **vLLM / AIBrix** | [`vllm-project/aibrix`](https://github.com/vllm-project/aibrix) | LLM Inference Infrastructure & Routing | **Merged PRs** |
| **Google ADK** | [`google/adk-go`](https://github.com/google/adk-go) | Agent Development Kit for Go | **Merged PRs** |
| **eBPF Observability** | [`eunomia-bpf/agentsight`](https://github.com/eunomia-bpf/agentsight) | eBPF AI Agent Runtime Observability | **Merged PRs** |
| **GPU Cluster** | [`gpustack/gpustack`](https://github.com/gpustack/gpustack) | GPU Cluster Management for LLMs | **Merged PRs** |

**Personal Repositories:** [`test-time-scaling-theory`](https://github.com/6Riemann9/test-time-scaling-theory) · [`equaxis-agent`](https://github.com/6Riemann9/equaxis-agent) · [`mizurisu-agent`](https://github.com/6Riemann9/mizurisu-agent) · [`bitplane-paged-attn`](https://github.com/6Riemann9/bitplane-paged-attn)

<div align="center">
  <picture>
    <img src="./assets/p5r-divider.svg" alt="" width="100%" />
  </picture>
  <sub>★ <b>SHOW ME YOUR TRUE FORM — TAKE YOUR COMPUTE</b> ★</sub>
</div>
