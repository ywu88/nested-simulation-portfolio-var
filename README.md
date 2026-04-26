# Nested Simulation Optimization for Portfolio Selection Based on Value-at-Risk

A Python implementation replicating the nested simulation optimization framework proposed by Lin, Zhou, and Megahed (2020) for minimizing the Value-at-Risk (VaR) of expected portfolio loss through efficient simulation budget allocation.

## Reference

This project is based on:

> **Lin, Y., Zhou, E., & Megahed, A. (2020).** A Nested Simulation Optimization Approach for Portfolio Selection. In *2020 Winter Simulation Conference (WSC)*, pp. 3093–3104. IEEE.

The paper proposes combining Optimal Computing Budget Allocation (OCBA) at the outer layer with a non-uniform sequential VaR estimator at the inner layer to efficiently identify the optimal portfolio weight under a fixed simulation budget.

Additional references used in this implementation:

- **Chen, C.-H., & Lee, L.H. (2010).** *Stochastic Simulation Optimization*. World Scientific.
- **Broadie, M., Du, Y., & Moallemi, C.C. (2011).** Efficient Risk Estimation via Nested Sequential Simulation. *Management Science*, 57(6), 1172–1194.
- **Zhu, H., Liu, T., & Zhou, E. (2020).** Risk Quantification in Stochastic Simulation under Input Uncertainty. *ACM Transactions on Modeling and Computer Simulation*, 30(1), 1–24.
- **Chen, C.-H., He, D., Fu, M., & Lee, L.H. (2008).** Efficient Simulation Budget Allocation for Selecting an Optimal Subset. *INFORMS Journal on Computing*, 20(4), 579–595.

## Overview

The portfolio selection problem minimizes VaR of the expected portfolio loss over a discrete set of portfolio weights:

$$\min_{x \in \mathcal{X}} \text{VaR}_\alpha \left( \mathbb{E}_\xi \left[ h(x, \xi) \mid \theta \right] \right)$$

where θ is a risk factor at the risk horizon and ξ represents the randomness in the asset price. The problem has a nested simulation structure:

- **Outer layer**: generates risk factor scenarios θ for each portfolio position
- **Inner layer**: simulates price paths ξ and computes portfolio losses for each scenario

The framework compares four combinations of budget allocation strategies:

| Outer Layer | Inner Layer | Description |
|---|---|---|
| Equal Allocation | Uniform | Baseline — equal budget everywhere |
| OCBA | Uniform | Smart outer, naive inner |
| OCBA | Non-uniform | Smart at both layers (proposed method) |
| OCBA | OCBA-m | Smart outer, subset selection inner |

## Parameters

The following parameters from the original paper are used as defaults:

| Parameter | Symbol | Default Value |
|---|---|---|
| Initial stock price | S₀ | 0.1 |
| Drift | μ | 8% |
| Volatility | σ | 10% |
| Risk-free rate | r | 10% |
| Risk horizon | τ | 1/52 years |
| Investment horizon | T | 0.25 years |
| Transaction cost | c | 1 |
| Initial position | x₀ | 50% |
| Initial wealth | X₀ | 3 |
| VaR risk level | α | 0.9 |
| Portfolio positions | X | {10%, 20%, ..., 90%} |

Algorithm parameters vary by experiment and are documented in the notebook.

## Running the Notebook

### Requirements

```
numpy
pandas
matplotlib
scipy
```

Install with:

```bash
pip install numpy pandas matplotlib scipy
```

### Usage

Open and run `nested_sim.ipynb` sequentially. The notebook is organized as follows:

1. **Parameter Setup** — model and algorithm parameters
2. **Functions** — simulation primitives (`sim_theta`, `sim_price`, `calc_loss`, `calc_var`, `calc_analytical`)
3. **Classes** — `Scenario` and `Position` for tracking simulation state
4. **OCBA Allocation** — outer layer budget allocation function
5. **Experiment 0** — analytical validation of the VaR curve across portfolio positions
6. **Experiment 1** — bias and standard deviation comparison of uniform, non-uniform, and OCBA-m estimators
7. **Experiment 2** — probability of correct selection (PCS) comparison across four method combinations

Note: Experiment 2 with 500 macro-replications can take over an hour to run due to the sequential nature of the non-uniform and OCBA-m estimators. Reduce `n_rep` for faster testing.

## Project Context

This project was completed as part of MIE1613H Stochastic Simulation (Winter 2026) at the University of Toronto.

## License

This repository is for educational purposes. All credit for the original methodology belongs to the authors of the referenced papers.
