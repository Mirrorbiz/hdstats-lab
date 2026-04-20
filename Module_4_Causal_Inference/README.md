# Module 4 — 因果推断（Causal Inference）

> **定位：** 方法链第三层——将高维统计工具（Module 2 Lasso）应用于经济学/医学/政策研究中的核心问题：估计因果效应。  
> 核心问题：在高维控制变量下，如何保证因果效应估计的有效性和推断的可靠性？

---

## 为什么因果推断需要高维统计？

传统因果推断（RCT、匹配、回归）依赖「足够控制混淆」。在高维设置：
- 基因组研究：$p=20000$ 个潜在混淆因素（SNP），$n=1000$ 个患者
- 经济学：复杂的宏观控制（$p > n$），OLS 不适用
- 机器学习辅助推断：先用 Lasso 估计 nuisance 参数，再做推断

这个模块的核心问题：**即使用 Lasso 估计 nuisance，对因果效应的推断还能保持 $\sqrt{n}$ 估计（参数速率）吗？如何实现？**

---

## 模块地图

```mermaid
graph TD
    PRE1["2_1 Lasso Oracle 界"] --> A
    PRE1 --> B
    PRE1 --> C
    PRE2["2_2 去偏 Lasso"] --> B

    A["4_1 高维倾向性评分<br/>IPW + Lasso 估计 e(x)"]
    B["4_2 双重机器学习 (DML)<br/>⭐ Neyman 正交化 + 双速率条件"]
    C["4_3 双重选择<br/>变量选择 + 推断的保证"]
    D["4_4 高维工具变量<br/>弱/多工具变量"]

    A --> B
    B --> D
    C --> B
```

---

## 核心问题对比

| 问题 | 传统方法 | 高维方法 | 关键定理 |
|------|---------|---------|---------|
| 估计 ATE，控制 $p$ 个混淆变量 | 匹配/倾向性评分（$p < n$ 时）| **4_1** 高维倾向性评分 | Lasso 估计 $e(x)$，需速率 $o_p(n^{-1/4})$ |
| 部分线性模型中 $\theta$ 的推断 | 分步回归（有「正规化偏差」）| **4_2** 双重机器学习 | Neyman 正交化 → $\sqrt{n}$ 推断 |
| 稀疏控制 + 推断（高维 OLS）| Post-Lasso OLS（有偏！）| **4_3** 双重选择 | 双重选择 → 有效推断 |
| 工具变量（$p$ 个候选工具）| 2SLS（少工具），JIVE（多工具）| **4_4** 高维 IV | Lasso 选工具 + Post-Lasso IV |

---

## 最重要的一条线：DML 的 $\sqrt{n}$ 推断机器

整个模块最核心的结果是：

$$\sqrt{n}(\hat{\theta}_{\text{DML}} - \theta_0) \xrightarrow{d} N(0, V)$$

即便 nuisance 函数 $e(x)$, $m(x)$ 用 Lasso/非参数方法估计，也能保证因果效应 $\theta$ 的**参数速率推断**，条件是：

$$\|\hat{e} - e_0\|_2 \cdot \|\hat{m} - m_0\|_2 = o_p(n^{-1/2})$$

**这就是「双速率条件」**：两个 nuisance 的速率之积必须比 $n^{-1/2}$ 快。

---

## 知识点文件

| 文件 | 主题 | 核心结论 | 状态 |
|------|------|----------|------|
| [4_1_high_dimensional_propensity_score.ipynb](./4_1_high_dimensional_propensity_score.ipynb) | 高维倾向性评分 | IPW 需要 $e(x)$ 速率 $o_p(n^{-1/4})$ | 🟡 完成 |
| [4_2_double_machine_learning.ipynb](./4_2_double_machine_learning.ipynb) | 双重机器学习 | Neyman 正交 + 双速率 → $\sqrt{n}$ 推断 | 🟡 完成 |
| [4_3_double_selection.ipynb](./4_3_double_selection.ipynb) | 双重选择 | 双重选择保证推断有效 | 🟡 完成 |
| [4_4_instrumental_variables_iv.ipynb](./4_4_instrumental_variables_iv.ipynb) | 高维工具变量 | Lasso 选工具 + Post-Lasso 2SLS | 🟡 完成 |

---

## 建议学习顺序

1. `4_1`（倾向性评分：理解 nuisance 估计对推断的影响）
2. `4_3`（双重选择：高维变量选择 + OLS 推断的正确方法）
3. `4_2`（DML：统一框架，理解 Neyman 正交性）
4. `4_4`（高维 IV：工具变量 + 高维工具选择）

---

*模块维护规范见 [META_STANDARD.md](../META_STANDARD.md) v2.0*
