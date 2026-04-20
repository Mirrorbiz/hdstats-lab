# Module 1 — 经验过程理论（Empirical Process Theory）

> **定位：** 本模块是 Module 0 工具层与 Module 2 稀疏回归方法层之间的「桥梁」。  
> 核心问题：**训练集上的平均行为，能代表总体行为吗？代表到什么程度？**

---

## 为什么需要经验过程理论？

Lasso / 非参数估计 / 交叉验证——这些方法都依赖「经验风险最小化」。  
它们的理论保证，本质上都在回答同一个问题：

$$\sup_{f \in \mathcal{F}} \left| \frac{1}{n}\sum_i f(X_i) - \mathbb{E}[f(X)] \right| \text{ 有多大？}$$

这就是经验过程理论的核心对象。

---

## 模块地图

```mermaid
graph TD
    PRE1["0_3 浓度不等式<br/>（单个函数的偏差）"] --> A
    PRE2["0_2 概率论基础<br/>（期望、独立性）"] --> A

    A["1_1 VC维与覆盖数<br/>函数类的「大小」如何度量？"] --> B
    A --> C

    B["1_2 经验过程界<br/>sup偏差怎么控制？"] --> D
    B --> E

    C["1_3 Rademacher复杂度<br/>数据依赖的复杂度"] --> E

    D["2_1 Lasso Oracle不等式<br/>（直接调用经验过程界）"]
    E["2_5 交叉验证理论<br/>（Rademacher给出泛化界）"]
    F["3_5 Minimax下界<br/>（覆盖数给出下界）"]
    A --> F
```

---

## 知识点文件

| 文件 | 主题 | 核心概念 | 状态 |
|------|------|----------|------|
| [1_1_vc_dimension_covering_numbers.ipynb](./1_1_vc_dimension_covering_numbers.ipynb) | VC维与覆盖数 | VC维、ε-覆盖、度量熵 | 🟡 完成 |
| [1_2_empirical_process_bound.ipynb](./1_2_empirical_process_bound.ipynb) | 经验过程界 | 一致收敛、Dudley积分、链式论证 | 🟡 完成 |
| [1_3_rademacher_complexity.ipynb](./1_3_rademacher_complexity.ipynb) | Rademacher复杂度 | 数据依赖复杂度、对称化引理 | 🟡 完成 |

---

## 本模块学完后，你能做到什么

- 看到「经验风险最小化」能立即问：这个函数类的复杂度是多少？
- 能用覆盖数计算函数类的度量熵，进而得到经验过程的上界
- 理解 Lasso 理论证明的核心步骤（调用 `1_2` 的结论）
- 能解释 Rademacher 复杂度与交叉验证误差之间的关系

---

## 核心公式预览

**经验过程的 Dudley 积分界（`1_2` 的核心结论）：**

$$\mathbb{E}\left[\sup_{f \in \mathcal{F}} \left|\frac{1}{n}\sum_i \varepsilon_i f(X_i)\right|\right] \leq \frac{12}{\sqrt{n}} \int_0^{\infty} \sqrt{\log \mathcal{N}(\varepsilon, \mathcal{F}, \|\cdot\|_2)} \, d\varepsilon$$

这个公式把「函数类的大小」（左边的 sup）与「函数类的几何结构」（右边的积分，通过覆盖数度量）联系起来。

---

## 建议学习时间

| 文件 | 建议时间 |
|------|----------|
| 1_1 | 4-5 小时 |
| **1_2** | **6-8 小时（最核心，实践层务必动手做）** |
| 1_3 | 3-4 小时 |

---

*模块维护规范见 [META_STANDARD.md](../META_STANDARD.md)*
