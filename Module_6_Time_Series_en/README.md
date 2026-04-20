# Module 6 — Time Series & Dynamic Inference

> **Positioning:** The fifth layer of the methodology chain—breaking away from Independent and Identically Distributed (IID) assumptions to handle high-dimensional temporal dynamics.  
> **Core Question:** How do we establish robust statistical and causal inference when data exhibits autocorrelation, lagged effects, and dimensions far exceeding sample size?

---

## Why Treat Time Series Separately?

In our previous modules (Tools, Sparse Regression, Causal Inference), we almost always relied on the Independent and Identically Distributed (IID) assumption.  
However, in reality—be it macroeconomics, high-frequency stock prices, or neuronal firing—today’s value is highly dependent on yesterday’s.

When the $t$ dimension is introduced:
- Variables are connected not only instantaneously but also via **Lagged Causality** (delayed effects over time).
- Vector Autoregression (VAR) models suffer from a parameter count of $O(k^2 p)$, leading to a massive dimensionality curse.
- Relationships between $X$ and $Y$ are often dynamic, changing as the system transitions between states.

---

## Module Map

```mermaid
graph TD
    M5["Module 5 Causal Discovery"] --> M6_1
    M2["Module 2 Lasso Regression"] --> M6_3
    
    M6_1["6_1 PCMCI Algorithm<br/>(Non-linear Lagged Discovery)"]
    M6_2["6_2 State-Space Models<br/>(HMM / Kalman Filters)"]
    M6_3["6_3 High-Dim VAR Models<br/>(Group Lasso AR Networks)"]

    M6_1 -->|"Identify true lags"| M6_3
    M6_2 -->|"Extract hidden dynamics"| M6_3
```

---

## Core Component Comparison

| Framework | Core Problem Solved | High-D ($p>n$) | Latent Variables | Algorithm Base |
|------|--------|----------------|---------------------|---------------|
| **6_1 PCMCI** | Capture lagged causal edges (e.g., $X_{t-2} \to Y_t$) | ❌ Medium | ⚠️ Sensitive to non-stationarity | CI Tests + Dynamic condition sets |
| **6_2 State-Space** | Dynamic latent factors (e.g., regime shifts) | ❌ Medium | ✅ Fully latent internal states | Bayesian Filters (Kalman etc.) |
| **6_3 High-Dim VAR**| Forecasting 100+ indicators with limited $n$ | ✅ Strong | ❌ Assumes observability | Group Sparse Regression (Lasso) |

---

## The Autocorrelation Penalty: Effective Sample Size

The fundamental mathematical obstacle in time series is this: even if you have 10 million data points, if they are highly autocorrelated, you don't have 10 million bits of *independent information*. This leads to underestimated $p$-values and \"spurious significance.\" Defending against this inflation is the first priority in time series experimentation.

---

## Learning Resource Catalog

| File | Topic | Key Insight | Status |
|------|------|----------|------|
| [6_1_pcmci_algorithm.ipynb](./6_1_pcmci_algorithm.ipynb) | PCMCI Discovery | We must control for the history of all parents to avoid false causality. | ✅ Finished |
| [6_2_state_space_models.ipynb](./6_2_state_space_models.ipynb) | State-Space | Breaking the assumption of perfect information via belief updates. | ✅ Finished |
| [6_3_high_dimensional_var.ipynb](./6_3_high_dimensional_var.ipynb) | High-Dim VAR | Without Lasso, the system collapses at the $np$ boundary. | ✅ Finished |

---

*Maintenance: See [META_STANDARD.md](../META_STANDARD.md) v2.0*
