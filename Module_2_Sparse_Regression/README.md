# Module 2 — 稀疏回归（Sparse Regression）

> **定位：** 高维统计的「核心方法层」，Module 0-1 的工具在这里第一次大规模落地。  
> 核心问题：当 $p \gg n$ 时，如何在可证明的意义下恢复稀疏信号？

---

## 为什么稀疏回归是高维统计的中心？

高维数据的三重困境：
1. **欠定系统**：$p > n$ 时，$X\beta = y$ 有无穷多解
2. **过拟合**：无约束最小二乘在训练集完美，测试集随机
3. **估计不稳定**：$(X^TX)^{-1}$ 条件数极大

稀疏性假设（$s \ll p$）+ L1 正则化 = Lasso，给出三重保证。

---

## 核心公式链

$$\underbrace{\|\hat{\beta} - \beta^*\|_2}_{\text{估计误差}} \leq C \cdot \underbrace{\sqrt{\frac{s \log p}{n}}}_{\text{Oracle 速率}}$$

---

## 知识点文件

| 文件 | 主题 | 核心结论 | 状态 |
|------|------|----------|------|
| [2_1_lasso_oracle_inequality.ipynb](./2_1_lasso_oracle_inequality.ipynb) | Lasso Oracle 不等式 | 预测误差 $O(\sqrt{s\log p/n})$ | 🟡 完成 |
| [2_2_high_dimensional_inference_debiasing.ipynb](./2_2_high_dimensional_inference_debiasing.ipynb) | 高维推断与去偏 | 去偏 Lasso 渐近正态 | 🟡 完成 |
| [2_3_group_lasso.ipynb](./2_3_group_lasso.ipynb) | Group Lasso | 组结构稀疏 | 🟡 完成 |
| [2_4_penalized_glm.ipynb](./2_4_penalized_glm.ipynb) | 惩罚 GLM | 高维逻辑/泊松回归 | 🟡 完成 |
| [2_5_cross_validation_theory.ipynb](./2_5_cross_validation_theory.ipynb) | 交叉验证理论 | $\lambda$ 选择的理论保证 | 🟡 完成 |
| [2_6_random_matrices_rip.ipynb](./2_6_random_matrices_rip.ipynb) | 随机矩阵与 RIP | RIP 性质的概率保证 | 🟡 完成 |

---

*模块维护规范见 [META_STANDARD.md](../META_STANDARD.md)*
