# Module 5 — Causal Discovery

> **Positioning:** The fourth layer of the methodology chain—a framework for causal inference without prior knowledge.  
> **Core Question:** How do we reverse-engineer the causal network structure from purely observational data, without knowing which variables are "treatments" or "outcomes" in advance?

---

## Why Causal Discovery?

Module 4 (Causal Inference) focus: **Given a causal graph**, estimate the effect size $\theta$.  
However, in fields like gene regulation or macroeconomics, we often don't even know the network structure. Causal Discovery's mission is to **draw the map from the data.**

In high-dimensional and big data contexts:
- Gene expression networks ($p=5000$): How do we quickly find correct conditional independence sets?
- Hidden Confounders: Can we still reconstruct the structure if unobserved variables exist?
- Computational Complexity: Can NP-Hard discrete graph searches be converted into gradient-descendable continuous optimization problems?

---

## Module Map

```mermaid
graph TD
    M0_2["0_2 Partial Correlation"] --> M5_1
    
    M5_1["5_1 PC Algorithm<br/>Constraint-based (CI tests)"]
    M5_2["5_2 GES Algorithm<br/>Score-based (BIC Greedy Search)"]
    M5_3["5_3 FCI Algorithm<br/>Latent variable extensions"]
    M5_4["5_4 NOTEARS<br/>Continuous Optimization"]

    M5_1 --> M5_3
    M5_1 -->|"Discrete to Continuous"| M5_4
    M5_2 -->|"Matrix Constraint"| M5_4
```

---

## Core Algorithm Comparison

| Algorithm | Method Family | Latent Confounders | High-D ($p>n$) | Core Principle |
|------|--------|----------------|---------------------|---------------|
| **5_1 PC** | Constraint | ❌ No | ✅ Efficient CI tests | Skeleton + V-structures + Orientation |
| **5_2 GES** | Score | ❌ No | ⚠️ Search space explodes | Greedy insertion/deletion on MEC |
| **5_3 FCI** | Constraint | ✅ Yes | ❌ Complexity debt | PAG (Ancestral Graph) + Confounder flags |
| **5_4 NOTEARS**| Optimization | ❌ (Standard) | ✅ L1 Regularization | Acyclicity constraint $tr(e^{W\circ W})-p=0$ |

---

## The Golden Rule: MEC & V-Structures

The fundamental limit of causal discovery is that observational data can only recover the **Markov Equivalence Class (MEC)**.

If we observe $X \perp Y \mid Z$, it could correspond to:
1. $X \rightarrow Z \rightarrow Y$ (Chain)
2. $X \leftarrow Z \leftarrow Y$ (Chain)
3. $X \leftarrow Z \rightarrow Y$ (Fork)

Only the **V-structure** ($X \rightarrow Z \leftarrow Y$ where $X, Y$ are not adjacent) is uniquely identifiable in terms of causal direction from independence tests alone.

---

## Learning Resource Catalog

| File | Topic | Key Insight | Status |
|------|------|----------|------|
| [5_1_pc_algorithm.ipynb](./5_1_pc_algorithm.ipynb) | PC Algorithm | Pruning edges via $X \perp Y \mid S$ | ✅ Finished |
| [5_2_ges_algorithm.ipynb](./5_2_ges_algorithm.ipynb) | GES Algorithm | Searching for the global optimum in the space of MECs | ✅ Finished |
| [5_3_fci_algorithm.ipynb](./5_3_fci_algorithm.ipynb) | FCI Algorithm | Identifying hidden confounders via $X \leftrightarrow Y$ | ✅ Finished |
| [5_4_notears_algorithm.ipynb](./5_4_notears_algorithm.ipynb) | NOTEARS | Turning search into a smooth Lagrangian problem | ✅ Finished |

---

## Suggested Path

1. `5_1` (PC: The cornerstone, intuitive edge pruning logic)
2. `5_2` (GES: A different perspective, treating independence as model selection)
3. `5_4` (NOTEARS: The modern breakthrough, favored by Deep Learning practitioners)
4. `5_3` (FCI: Rigorous defense against unobserved confounders)

---

*Maintenance: See [META_STANDARD.md](../META_STANDARD.md) v2.0*
