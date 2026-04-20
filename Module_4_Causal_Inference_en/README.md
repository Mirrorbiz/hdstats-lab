# Module 4 — Causal Inference

> **Positioning:** The third layer of the method chain—applying high-dimensional statistical tools (from Module 2 Lasso) to the core problems in economics, medicine, and policy research: estimating causal effects.  
> **Core Problem:** Under high-dimensional control variables, how can we guarantee the validity of causal effect estimation and the reliability of inference?

---

## Why does Causal Inference need High-Dimensional Statistics?

Traditional causal inference (RCTs, matching, regression) relies on "sufficient control for confounding." In high-dimensional settings:
- Genomics: $p=20,000$ potential confounders (SNPs), $n=1,000$ patients.
- Economics: Complex macro controls ($p > n$), where OLS is inapplicable.
- ML-assisted Inference: Using Lasso to estimate nuisance parameters before performing inference.

The core question of this module: **Even when using Lasso to estimate nuisance parameters, can we maintain $\sqrt{n}$ estimation (parametric rate) for causal effects? How?**

---

## Module Map

```mermaid
graph TD
    PRE1["2_1 Lasso Oracle Bounds"] --> A
    PRE1 --> B
    PRE1 --> C
    PRE2["2_2 De-biased Lasso"] --> B

    A["4_1 High-Dimensional Propensity Score<br/>IPW + Lasso for e(x)"]
    B["4_2 Double Machine Learning (DML)<br/>⭐ Neyman Orthogonality + Double Rate Condition"]
    C["4_3 Double Selection<br/>Variable Selection + Inference Guarantees"]
    D["4_4 High-Dimensional IV<br/>Weak / Many Instrumental Variables"]

    A --> B
    B --> D
    C --> B
```

---

## Core Problem Comparison

| Problem | Traditional Method | High-D Method | Key Theorem |
|------|---------|---------|---------|
| Estimating ATE with $p$ confounders | Matching/Propensity Score (when $p < n$) | **4_1** High-D Propensity Score | Lasso estimates $e(x)$, requiring rate $o_p(n^{-1/4})$ |
| Inference for $\theta$ in partially linear models | Stepwise Regression (has \"regularization bias\") | **4_2** Double Machine Learning | Neyman Orthogonality → $\sqrt{n}$ Inference |
| Sparse control + Inference (High-D OLS) | Post-Lasso OLS (Biased!) | **4_3** Double Selection | Double Selection → Valid Inference |
| IV with $p$ candidate instruments | 2SLS (few), JIVE (many) | **4_4** High-D IV | Lasso instrument selection + Post-Lasso IV |

---

## The Core Thread: DML's $\sqrt{n}$ Inference Machine

The most central result of this module:

$$\sqrt{n}(\hat{\theta}_{\text{DML}} - \theta_0) \xrightarrow{d} N(0, V)$$

Even if nuisance functions $e(x)$ and $m(x)$ are estimated via Lasso or nonparametric methods, we can guarantee a **parametric rate inference** for the causal effect $\theta$, provided that:

$$\|\hat{e} - e_0\|_2 \cdot \|\hat{m} - m_0\|_2 = o_p(n^{-1/2})$$

**This is the "Double Rate Condition"**: The product of the two nuisance rates must be faster than $n^{-1/2}$.

---

## Topic Files

| File | Theme | Core Conclusion | Status |
|------|------|----------|------|
| [4_1_high_dimensional_propensity_score.ipynb](./4_1_high_dimensional_propensity_score.ipynb) | High-D Propensity Score | IPW requires $e(x)$ rate $o_p(n^{-1/4})$ | 🟡 Complete |
| [4_2_double_machine_learning.ipynb](./4_2_double_machine_learning.ipynb) | Double Machine Learning | Neyman Orthogonality + Double Rate → $\sqrt{n}$ Inference | 🟡 Complete |
| [4_3_double_selection.ipynb](./4_3_double_selection.ipynb) | Double Selection | Double Selection ensures valid inference | 🟡 Complete |
| [4_4_instrumental_variables_iv.ipynb](./4_4_instrumental_variables_iv.ipynb) | High-D IV | Lasso Selection + Post-Lasso 2SLS | 🟡 Complete |

---

## Recommended Learning Order

1. `4_1` (Propensity Score: Understanding impact of nuisance estimation on inference)
2. `4_3` (Double Selection: Correct method for High-D variable selection + OLS inference)
3. `4_2` (DML: Unified framework, understanding Neyman Orthogonality)
4. `4_4` (High-D IV: Instrumental variables + High-D instrument selection)

---

*Module maintenance standards follow [META_STANDARD.md](../META_STANDARD.md) v2.0*
