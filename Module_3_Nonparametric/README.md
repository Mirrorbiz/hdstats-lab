# Module 3 — 非参数方法（Nonparametric Methods）

> **定位：** 方法链第二层——当参数模型（Lasso）不够用时的泛化框架。  
> 核心问题：在没有稀疏性假设的情况下，估计函数 $f^*$ 的最优速率是什么？如何达到？

---

## 为什么非参数方法是高维统计的「速率地图」？

Module 2 的 Lasso 给出了稀疏结构下的估计速率 $O(\sqrt{s \log p / n})$。但现实中经常遇到：
- 信号不是稀疏的，而是**平滑的**（函数估计）
- 不知道真实参数空间是什么，只知道**粗糙度限制**（Sobolev 球）
- 想知道**任何**估计量能做到多好（Minimax 下界）

非参数理论提供了这张「速率地图」，是理解估计问题本质复杂度的基础语言。

---

## 模块地图

```mermaid
graph TD
    PRE1["1_3 Rademacher"] --> A
    PRE2["1_1 覆盖数/度量熵"] --> A
    PRE2 --> B

    A["3_1 核方法与 RKHS<br/>RKHS 球的 Rademacher 界"]
    B["3_2 Minimax 理论<br/>⭐ 速率地图：什么是最优？"]

    B --> C["3_3 自适应估计<br/>不知道光滑性时如何达到最优"]
    B --> D["3_4 结构惩罚/TV<br/>分段常数信号 + 图像"]
    B --> E["3_5 Minimax 下界<br/>Le Cam/Fano/Assouad"]

    A --> F["4_3 因果推断中的核方法"]
    C --> G["7_x 自适应预测"]
    E --> H["比较 2_1 Oracle 界是否最优"]
```

---

## 核心速率地图

| 函数空间 | 光滑度 | Minimax 速率 | 对应方法 |
|--------|--------|-------------|---------|
| Sobolev $W^{\beta,2}$ | $\beta$ 阶 | $n^{-2\beta/(2\beta+1)}$ | 核回归、样条 |
| $s$-稀疏线性 | — | $\sqrt{s \log p / n}$ | Lasso (`2_1`) |
| 分段常数（$k$ 段）| — | $\sqrt{k \log n / n}$ | TV 正则化 |
| RKHS 球 $\|f\|_k \leq B$ | $\beta$（依赖核）| $n^{-\beta/(2\beta+d)}$ | 核方法 |

**关键洞见**：速率取决于函数空间的「度量熵」——覆盖数积分越大，估计越难。

---

## 知识点文件

| 文件 | 主题 | 核心结论 | 状态 |
|------|------|----------|------|
| [3_1_kernel_methods_rkhs.ipynb](./3_1_kernel_methods_rkhs.ipynb) | 核方法与 RKHS | Rademacher ≤ B√(tr K)/n | 🟡 完成 |
| [3_2_minimax_theory.ipynb](./3_2_minimax_theory.ipynb) | Minimax 理论 | 非参数速率 $n^{-2\beta/(2\beta+1)}$ | 🟡 完成 |
| [3_3_adaptive_estimation.ipynb](./3_3_adaptive_estimation.ipynb) | 自适应估计 | Lepski + SURE，不知道 β 也能达到最优 | 🟡 完成 |
| [3_4_structure_penalties_tv.ipynb](./3_4_structure_penalties_tv.ipynb) | 结构惩罚/TV | Fused Lasso，分段常数 Oracle 界 | 🟡 完成 |
| [3_5_minimax_lower_bounds.ipynb](./3_5_minimax_lower_bounds.ipynb) | Minimax 下界 | Le Cam/Fano/Assouad 方法 | 🟡 完成 |

---

## 建议学习顺序

1. `3_2`（先看速率地图，建立「什么是最优」的概念）
2. `3_1`（RKHS 作为非参数估计的核心工具）
3. `3_5`（了解为什么速率不能再快了）
4. `3_3`（不知道光滑度时的实用方案）
5. `3_4`（结构稀疏性：介于参数和非参数之间）

---

*模块维护规范见 [META_STANDARD.md](../META_STANDARD.md) v2.0*
