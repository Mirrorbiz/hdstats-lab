# Refactoring High-Dimensional Statistics: Roaming the Digital Space with Python (hdstats-lab Project)

[中文版 (Chinese Version)](./README.md)

> **G**raph | **W**orkshop | **T**heory | **J**ourney  
> This project is the official open-source code and manuscript repository for the *Refactoring High-Dimensional Statistics*.
> Every topic file = an executable micro-textbook.
> Covering High-Dimensional Statistics, Causal Inference, Time Series, and Financial Applications.

---

## How to Use This Project

| Your Goal | Recommended Path |
|----------|----------|
| Step-by-step System Learning | Module 0 → Module 1 → Module 2 → Module 3 → Module 4/5 → 6/7 |
| Only learn Lasso & Theory | `0_3` → `1_2` → `2_1` → `2_2` |
| Only learn Causal Inference (DML/DR) | `0_3` → `2_1` → `3_3` → `4_1` → `4_2` → `4_3` |
| Only learn Causal Discovery (Graphs) | `0_1` → `5_1` → `5_2` → `5_3` → `5_4` |
| Direct to Financial Applications | Read Module 6-7 READMEs first, backtrack as needed |

**Core Methodology Architecture**: Based on the closed-source Five-Layer Pedagogical Framework.

---

## Global Knowledge Graph

### Tools → Methods → Applications

```mermaid
graph TD
    subgraph M0["Module 0: Mathematical Tools"]
        M0_1["0_1 Linear Algebra"]
        M0_2["0_2 Probability Theory"]
        M0_3["0_3 Concentration Inequalities "]
        M0_4["0_4 Asymptotic Theory"]
    end

    subgraph M1["Module 1: Empirical Processes"]
        M1_1["1_1 VC Dimension & Covering Numbers"]
        M1_2["1_2 Empirical Process Bounds"]
        M1_3["1_3 Rademacher Complexity"]
    end

    subgraph M2["Module 2: Sparse Regression"]
        M2_1["2_1 Lasso Oracle Inequality"]
        M2_2["2_2 De-biased Inference"]
        M2_3["2_3 Group Lasso"]
        M2_4["2_4 Penalized GLM"]
        M2_5["2_5 Cross-Validation Theory"]
        M2_6["2_6 Random Matrices & RIP"]
    end

    subgraph M3["Module 3: Nonparametric Methods"]
        M3_1["3_1 Kernel Methods & RKHS"]
        M3_2["3_2 Super Learner"]
        M3_3["3_3 BART & Gaussian Processes"]
        M3_4["3_4 Local Polynomial Regression"]
        M3_5["3_5 Minimax Lower Bounds"]
        M3_6["3_6 Adaptive Estimation"]
    end

    subgraph M4["Module 4: Causal Inference"]
        M4_1["4_1 Propensity Score & DR"]
        M4_2["4_2 Double Machine Learning (DML)"]
        M4_3["4_3 TMLE"]
        M4_4["4_4 CATE Heterogeneous Effects"]
    end

    subgraph M5["Module 5: Causal Discovery"]
        M5_1["5_1 PC Algorithm"]
        M5_2["5_2 GES Algorithm"]
        M5_3["5_3 FCI Latent Variables"]
        M5_4["5_4 NOTEARS Continuous Optimization"]
    end

    subgraph M6["Module 6: Time Series"]
        M6_1["6_1 PCMCI"]
        M6_2["6_2 State-Space Models"]
        M6_3["6_3 High-Dimensional VAR"]
    end

    subgraph M7["Module 7: Financial Applications"]
        M7_1["7_1 Volatility Networks"]
        M7_2["7_2 High-Dimensional Covariance"]
        M7_3["7_3 Factor Models & Portfolios"]
        M7_4["7_4 Financial Causal Inference"]
    end

    %% Tools dependencies
    M0_1 --> M2_6
    M0_2 --> M0_3
    M0_3 --> M1_2
    M0_3 --> M2_1
    M0_4 --> M3_5
    M0_4 --> M2_2

    %% Module 1 → Module 2
    M1_2 --> M2_1
    M1_3 --> M2_5

    %% Module 2 → Module 4
    M2_1 --> M4_2
    M2_4 --> M4_1
    M2_5 --> M4_3

    %% Module 3 → Module 4
    M3_2 --> M4_2
    M3_2 --> M4_3
    M3_3 --> M4_4

    %% Module 4 → Module 7
    M4_1 --> M7_4
    M4_2 --> M7_4

    %% Module 5 → Module 7
    M5_2 --> M7_1
    M5_4 --> M7_1

    %% Module 0 → Module 6/7
    M0_3 --> M6_3
    M2_6 --> M7_2

    %% Module 6 → Module 7
    M6_1 --> M7_4
    M6_3 --> M7_3
```

---

## File Quality Standard (Proprietary Architecture)

All micro-textbooks within this project strictly adhere to the original author's proprietary **"Five-Layer Cognitive Architecture"**. This represents not only the format of the open-source codebase but also the closed-source foundational skeleton of the upcoming published textbook:

```
Layer 0: Hook             — Real-world Scenario Intro
Layer 1: Positioning      — Pre-requisite / Core / Post-requisite
Layer 2: Evolution        — Logical Necessity + Counterfactuals
Layer 3: Theory           — Equations + Intuition Dual-track
Layer 4: Relationships    — Horizontal Comparisons + Contracts
Layer 5: Practice         — Verification/Diagnostic Experiments
```

---

*Project Initiated: 2026-04-15 | Author/Maintainer: Founder of hdstats-lab Project*

---

> ⚠️ **Commercial IP Reservation (English)**
> 
> All source code in this project is open-sourced under the **Apache License 2.0**, while text and tutorial contents are shared under **CC BY-NC-SA 4.0**.
> 
> **Special Declaration**: The commercial publication rights, derivatives production, and distribution rights regarding the book title "*Refactoring High-Dimensional Statistics: Roaming the Digital Space with Python*", the original chapter architecture, and all the core theoretical contents are exclusively reserved by the original author. No unauthorized institution or individual may package the main content of this project for paid columns, commercial training, or profitable physical/electronic publications. Any external substantial contribution (PR) submitted to this project will be subject to the [CLA (Contributor License Agreement)](./CONTRIBUTING_EN.md) to ensure unhindered future publication.
