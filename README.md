# Reproducible Experiments

## Paper

**Discrete Symplectic Cosmology: A Phenomenological Framework for Time-dependent Vacuum Energy from Planck-Lattice Spectral Statistics**

Liang Wang, School of Artificial Intelligence and Automation, Huazhong University of Science and Technology, China

We propose a phenomenological framework — *Discrete Symplectic Cosmology* (DSC) — in which cosmic evolution is modeled as a non-autonomous discrete dynamical system on a Planck-scale lattice Z³ × N, equipped with a symplectic structure. From three assumptions (discrete spacetime, symplectic evolution, and a Berry–Keating spectral correspondence), we derive:

- **Adiabatic cooling law**: μ(n) = μ_c + k_opt / ln²(n + c₀), where the 1/ln² form follows from the asymptotic density of Riemann zeros
- **Dynamical cosmological term**: Λ(t) = Λ∞ + γ / ln²(t/t_P), from residual vacuum fluctuations
- **Hubble relaxation**: H(t) ≈ H_bg(t) + γ / (6·H_bg·ln²(t/t_P)), via the standard Friedmann equation

The framework is validated against 293 real quasar absorbers (King et al. 2012), atomic-clock bounds, CAMB Fisher matrix analysis, and late-time stability checks.

---

## Notebooks

All 10 Jupyter notebooks are self-contained and can be run independently on a standard laptop (no GPU required). They cover the full derivation chain and data analysis presented in the paper.

### Core Theory (Notebooks 1–6)

| # | Notebook | Paper Section | Description |
|---|----------|---------------|-------------|
| 1 | `01_cooling_law_p2_marginality.ipynb` | §II.C | Berry–Keating spectral density → p=2 marginality of the cooling exponent |
| 2 | `02_k_opt_feigenbaum_conjecture.ipynb` | App. I | Verification of the k_opt ≈ α_F/2 conjecture via superstable bifurcation points |
| 3 | `03_symplectic_to_hubble.ipynb` | §II.D, §III | Λ(t) → Friedmann equation → H(t) derivation chain |
| 4 | `04_regge_einstein_equation.ipynb` | App. E | Regge action phenomenological mapping to Einstein equations |
| 5 | `05_henon_simulation_60decades.ipynb` | §VI | Area-preserving Hénon map (b = −1) epoch snapshots over 60 decades |
| 6 | `06_entropy_correlation_decoherence.ipynb` | App. C–D | Entropy production, correlation length, and decoherence timescale |

### Data Analysis & Predictions (Notebooks 7–10)

| # | Notebook | Paper Section | Description |
|---|----------|---------------|-------------|
| 7 | `07_real_quasar_fit.ipynb` | §V.A | 293 King+2012 quasar absorbers + Rosenband atomic-clock joint fit |
| 8 | `08_camb_fisher_analysis.ipynb` | §V.B | CAMB Fisher matrix constraint on γ_eff |
| 9 | `09_perturbation_stability.ipynb` | §VII | Late-time stability: H² > 0, Ḣ < 0, growth factor D(a), w_eff |
| 10 | `10_falsifiable_predictions.ipynb` | §V.C, §VIII | Six prediction channels across γ_eff parameter space + No-Go theorem for EDE |

---

## Key Parameters

```
Map form:     x_{n+1} = 1 - μ x_n²  (symmetric, domain [-1,1])
μ_c   = 1.5437           1D critical baseline (Paper 2)
a_c   = 1.02             2D topological death line (Paper 3, Hénon b = −1)
k_opt = 1.248 ≈ α_F/2    optimal cooling coefficient
c₀    = 10               regularization offset
α_F   = 2.502907875      Feigenbaum spatial scaling constant
δ_F   = 4.669201609      Feigenbaum temporal scaling constant
d_H   = ln2/ln(α_F) ≈ 0.756   Hausdorff dimension of the critical attractor
```

---

## Requirements

```
Python >= 3.10
numpy, scipy, matplotlib
camb          (Notebook 8)
emcee         (optional, Notebook 8 MCMC)
```

Notebook 8 (CAMB Fisher analysis) takes ~1 minute; all others complete in seconds.

---

## Citation

If you use this code, please cite:

> Wang, L. (2026). *Discrete Symplectic Cosmology: A Phenomenological Framework for Time-dependent Vacuum Energy from Planck-Lattice Spectral Statistics* (v2.0). Zenodo. [https://doi.org/10.5281/zenodo.19429778](https://doi.org/10.5281/zenodo.19429778)

### Prior Work

1. Wang, L. (2026). Logistic map → prime distribution. [doi:10.5281/zenodo.18439638](https://doi.org/10.5281/zenodo.18439638)
2. Wang, L. (2026). Logistic map → Riemann zero spectral isomorphism. [doi:10.5281/zenodo.19045440](https://doi.org/10.5281/zenodo.19045440)
3. Wang, L. (2026). Hénon 2D → Riemann zero topology. [doi:10.5281/zenodo.19084735](https://doi.org/10.5281/zenodo.19084735)
4. Wang, L. (2026). Quantum computer verification. [doi:10.5281/zenodo.19135531](https://doi.org/10.5281/zenodo.19135531)
5. Wang, L. (2026). Cosmological constant drift. [doi:10.5281/zenodo.19218674](https://doi.org/10.5281/zenodo.19218674)
6. Wang, L. (2026). 3x+1 problem. [doi:10.5281/zenodo.18957726](https://doi.org/10.5281/zenodo.18957726)
7. Wang, L. (2026). Chaotic circuit implementation. [doi:10.5281/zenodo.19380314](https://doi.org/10.5281/zenodo.19380314)
