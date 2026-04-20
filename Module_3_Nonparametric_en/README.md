# Module 3 — Nonparametric Methods

> **Positioning:** The second layer of the method chain—a generalization framework for when parametric models (like Lasso) are insufficient.  
> **Core Problem:** Without sparsity assumptions, what is the optimal rate for estimating a function $f^*$? How can it be achieved?

---

## Why are Nonparametric Methods the "Rate Map" of High-Dimensional Statistics?

Module 2's Lasso provided an estimation rate of $O(\sqrt{s \log p / n})$ under sparse structures. But in reality, we often encounter:
- Signals that are not sparse but **smooth** (function estimation).
- Situations where the true parameter space is unknown, but **roughness constraints** are known (Sobolev balls).
- The desire to know how well **any** estimator can perform (Minimax lower bounds).

Nonparametric theory provides this "Rate Map," serving as the foundational language for understanding the intrinsic complexity of estimation problems.

---

## Module Map

```mermaid
graph TD
    PRE1["1_3 Rademacher"] --> A
    PRE2["1_1 Covering No. / Metric Entropy"] --> A
    PRE2 --> B

    A["3_1 Kernel Methods & RKHS<br/>Rademacher Bounds for RKHS Balls"]
    B["3_2 Minimax Theory<br/>⭐ Rate Map: What is Optimal?"]

    B --> C["3_3 Adaptive Estimation<br/>Optimal rates without knowing smoothness"]
    B --> D["3_4 Structural Penalties/TV<br/>Piecewise Constant Signals + Images"]
    B --> E["3_5 Minimax Lower Bounds<br/>Le Cam/Fano/Assouad"]

    A --> F["4_3 Kernel Methods in Causal Inference"]
    C --> G["7_x Adaptive Prediction"]
    E --> H["Comparing 2_1 Oracle Bounds for Optimality"]
```

---

## Core Rate Map

| Function Space | Smoothness | Minimax Rate | Corresponding Method |
|--------|--------|-------------|---------|
| Sobolev $W^{\beta,2}$ | Order $\beta$ | $n^{-2\beta/(2\beta+1)}$ | Kernel Regression, Splines |
| $s$-Sparse Linear | — | $\sqrt{s \log p / n}$ | Lasso (`2_1`) |
| Piecewise Constant ($k$ segments)| — | $\sqrt{k \log n / n}$ | TV Regularization |
| RKHS Ball $\|f\|_k \leq B$ | $\beta$ (kernel dep.)| $n^{-\beta/(2\beta+d)}$ | Kernel Methods |

**Key Insight**: The rate depends on the "Metric Entropy" of the function space—the larger the integral of covering numbers, the harder the estimation.

---

## Topic Files

| File | Theme | Core Conclusion | Status |
|------|------|----------|------|
| [3_1_kernel_methods_rkhs.ipynb](./3_1_kernel_methods_rkhs.ipynb) | Kernel Methods & RKHS | Rademacher ≤ B√(tr K)/n | 🟡 Complete |
| [3_2_minimax_theory.ipynb](./3_2_minimax_theory.ipynb) | Minimax Theory | Nonparametric rate $n^{-2\beta/(2\beta+1)}$ | 🟡 Complete |
| [3_3_adaptive_estimation.ipynb](./3_3_adaptive_estimation.ipynb) | Adaptive Estimation | Lepski + SURE: Optimal even without knowing β | 🟡 Complete |
| [3_4_structure_penalties_tv.ipynb](./3_4_structure_penalties_tv.ipynb) | Structural Penalties/TV | Fused Lasso, Piecewise Constant Oracle Bounds | 🟡 Complete |
| [3_5_minimax_lower_bounds.ipynb](./3_5_minimax_lower_bounds.ipynb) | Minimax Lower Bounds | Le Cam/Fano/Assouad Methods | 🟡 Complete |

---

## Recommended Learning Order

1. `3_2` (Start with the Rate Map to establish the concept of "What is Optimal")
2. `3_1` (RKHS as a core tool for nonparametric estimation)
3. `3_5` (Understand why rates cannot be faster)
4. `3_3` (Practical solutions when smoothness is unknown)
5. `3_4` (Structural sparsity: between parametric and nonparametric)

---

*Module maintenance standards follow [META_STANDARD.md](../META_STANDARD.md) v2.0*
