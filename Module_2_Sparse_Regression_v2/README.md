# Module 2_v2 — 高维稀疏回归 (High-Dimensional Sparse Regression)

> **定位：** 方法链第二层——应对 $P \gg N$ 的降维战争。  
> 核心问题：当你要用 100 行数据去拟合出 10000 个参数时（特征数远大于样本量），为什么传统的回归都会暴毙？Lasso 为什么不仅能活下来，还能精准找出真正发力的核心变量？
> **版本注记：** 这是按照 v2.0 META_STANDARD 彻底重构增强版本。原版本见 `Module_2_Sparse_Regression`。

---

## 模块地图

```mermaid
graph TD
    M1_3["Module 1: 经验泛化界"] --> M2_1
    M0_Matrix["Module 0: 随机矩阵RIP条件"] --> M2_6
    
    M2_1["2_1 Lasso 理论与先知不等式<br/>(Oracle Inequality)"]
    M2_2["2_2 高维推断与脱偏<br/>(Debiased Lasso 找回被惩罚掉的 P-value)"]
    M2_3["2_3 Group Lasso 与结构稀疏<br/>(按特定编队进行特征团灭)"]
    M2_4["2_4 截罚 GLM<br/>(稀疏逻辑斯蒂回归与计数模型)"]
    M2_5["2_5 交叉验证与超参数<br/>(为什么惩罚项的选择决定了模型的生死？)"]
    M2_6["2_6 随机矩阵与 RIP 条件<br/>(当特征高度相关时稀疏性是否还能立得住？)"]
    
    M2_1 --> M2_2
    M2_1 --> M2_3
    M2_1 --> M2_4
    M2_1 --> M2_5
    M2_6 --> M2_1
```

---

## 核心法则：为什么要强迫系数收缩到 0？

当参数 $p$ 太大时，哪怕真实模型只有极少数（$s$ 个）变量在发生作用，另外 $p-s$ 个垃圾变量仍然会因为有限的观测样本量（随机巧合）而与目标变量产生微弱的相关性。如果不强加上 $\ell_1$ 的“锋利刀刃”，普通模型会试图把力量平摊给这 $p-s$ 个全是噪音的特征。

**本模块揭示了著名的 高维代价定律：**
如果你在未知的 $p$ 海洋里寻找 $s$ 个真金，你付出的统计难度并不是 $s$，而是 $s \log(p)$！只要你用稀疏回归，高出几万倍的候选者只需要稍微多那么一点点样本就能被完美消化掉。

---

## 知识点文件进度 (v2.0)

| 文件 | 主题 | 核心结论 | 状态 |
|------|------|----------|------|
| [2_1_lasso_oracle_inequality_v2.ipynb](./2_1_lasso_oracle_inequality_v2.ipynb) | Lasso 预言家 | 即使上帝告诉你哪几个变量有用，你跑 OLS 的误差也就只比我们在未知海里盲跑 Lasso小那么一点点 $\log p$。 | ⬜ 待迁移 |
| [2_2_high_dimensional_inference_debiasing_v2.ipynb](./2_2_high_dimensional_inference_debiasing_v2.ipynb) | 高维脱偏 | Lasso 是个缩水机器，为了找到方向牺牲了大小。必须用投影反转来还原无偏估计才能发研报。 | ⬜ 待迁移 |
| [2_3_group_lasso_v2.ipynb](./2_3_group_lasso_v2.ipynb) | 结构网络清洗 | 面对多分类或者基因网络时，要么全都不要，要就要一整排。用 $\ell_{2,1}$ 范数达成聚集。 | ⬜ 待迁移 |
| [2_4_penalized_glm_v2.ipynb](./2_4_penalized_glm_v2.ipynb) | 非高斯稀疏 | 无论是二分类概率还是到店人次泊松计数，通过改写似然函数，稀疏化所向披靡。 | ⬜ 待迁移 |
| [2_5_cross_validation_theory_v2.ipynb](./2_5_cross_validation_theory_v2.ipynb) | 定价折点 | 是选择稳点还是选激进掉更多的边？理论上展示折数选择对收敛界限的干扰。 | ⬜ 待迁移 |
| [2_6_random_matrices_rip_v2.ipynb](./2_6_random_matrices_rip_v2.ipynb) | 极限 RIP 挑战 |如果苹果和微软的股价 99% 的时间都在同向走（极度共线性），Lasso 会错杀无辜吗？必须满足 RIP 隔离约束。 | ⬜ 待迁移 |
