# 重构高维统计：PYTHON漫游数字空间 （ hdstats-lab Project ）

[🌎 English Version (英文版)](./README_EN.md)

> 本项目是重构高维统计的开源官方代码及原稿库。

> **G**raph | **W**orkshop | **T**heory | **J**ourney  
> 每个知识点文件 = 一篇可执行的微型教材  
> 覆盖高维统计、因果推断、时间序列与金融应用

---

## 如何使用本项目

| 你的目标 | 推荐路径 |
|----------|----------|
| 从零开始系统学习 | Module 0 → Module 1 → Module 2 → Module 3 → Module 4/5 → 6/7 |
| 只学 Lasso 及其理论保证 | `0_3` → `1_2` → `2_1` → `2_2` |
| 只学因果推断（DML/DR） | `0_3` → `2_1` → `3_3` → `4_1` → `4_2` → `4_3` |
| 只学因果发现（图模型） | `0_1` → `5_1` → `5_2` → `5_3` → `5_4` |
| 直接看金融应用 | 先读 Module 6-7 的 README，按需回溯 |

**元规范教学体系**（所有模块的内部核心质量架构）：采用不出海的独创五层教学架构

---

## 全局知识关系图

### 工具链 → 方法链 → 应用链

```mermaid
graph TD
    subgraph M0["Module 0: 数学工具"]
        M0_1["0_1 线性代数基础"]
        M0_2["0_2 概率论基础"]
        M0_3["0_3 浓度不等式 ⭐"]
        M0_4["0_4 渐近理论与收敛速率"]
    end

    subgraph M1["Module 1: 经验过程"]
        M1_1["1_1 VC维与覆盖数"]
        M1_2["1_2 经验过程界"]
        M1_3["1_3 Rademacher复杂度"]
    end

    subgraph M2["Module 2: 稀疏回归"]
        M2_1["2_1 Lasso Oracle不等式"]
        M2_2["2_2 高维推断与去偏"]
        M2_3["2_3 Group Lasso"]
        M2_4["2_4 惩罚GLM"]
        M2_5["2_5 交叉验证理论"]
        M2_6["2_6 随机矩阵与RIP条件"]
    end

    subgraph M3["Module 3: 非参数方法"]
        M3_1["3_1 核方法与RKHS"]
        M3_2["3_2 Super Learner"]
        M3_3["3_3 BART与高斯过程"]
        M3_4["3_4 局部多项式回归"]
        M3_5["3_5 Minimax下界"]
        M3_6["3_6 自适应估计"]
    end

    subgraph M4["Module 4: 因果推断"]
        M4_1["4_1 倾向评分与DR估计"]
        M4_2["4_2 DML双重机器学习"]
        M4_3["4_3 TMLE目标最小损失"]
        M4_4["4_4 CATE异质处理效应"]
    end

    subgraph M5["Module 5: 因果发现"]
        M5_1["5_1 PC算法"]
        M5_2["5_2 GES贪婪等价搜索"]
        M5_3["5_3 FCI隐变量扩展"]
        M5_4["5_4 NOTEARS连续优化"]
    end

    subgraph M6["Module 6: 时间序列"]
        M6_1["6_1 PCMCI因果时序"]
        M6_2["6_2 状态空间模型"]
        M6_3["6_3 高维VAR"]
    end

    subgraph M7["Module 7: 金融应用"]
        M7_1["7_1 波动率网络"]
        M7_2["7_2 高维协方差估计"]
        M7_3["7_3 因子模型与组合优化"]
        M7_4["7_4 金融因果推断"]
    end

    %% 工具层依赖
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

### 浓度不等式的下游调用链（核心主轴）

```mermaid
graph LR
    A["0_3 浓度不等式<br/>Hoeffding / Bernstein"] --> B["1_2 经验过程界<br/>sup_f |P_n f - Pf|"]
    B --> C["2_1 Lasso Oracle<br/>预测误差界"]
    C --> D["4_2 DML<br/>nuisance误差传播"]
    D --> E["4_4 CATE<br/>个体处理效应界"]

    A --> F["2_6 RIP条件<br/>随机矩阵尾概率"]
    F --> C

    A --> G["4_3 TMLE<br/>影响函数余项控制"]
    G --> D

    style A fill:#ff6b6b,color:#fff,stroke:#ff6b6b
    style C fill:#4ecdc4,color:#fff,stroke:#4ecdc4
    style D fill:#45b7d1,color:#fff,stroke:#45b7d1
```

---

### 因果推断方法比较

```mermaid
graph TD
    DATA["观测数据 n, p"] --> PS["倾向评分<br/>4_1"]
    DATA --> DML["双重机器学习<br/>4_2"]
    DATA --> TMLE["TMLE<br/>4_3"]

    PS --> IPW["IPW估计<br/>一般效率"]
    PS --> DR["双重稳健<br/>4_1"]
    DR --> TMLE
    DR --> DML

    DML --> CATE["CATE 异质效应<br/>4_4"]
    TMLE --> CATE

    ML["Super Learner<br/>3_2 / BART 3_3"] --> DML
    ML --> TMLE

    style DML fill:#6c5ce7,color:#fff
    style TMLE fill:#00b894,color:#fff
    style CATE fill:#fdcb6e,color:#333
```

---

### 因果发现方法谱系

```mermaid
graph LR
    subgraph Constraint["基于约束（条件独立性检验）"]
        PC["5_1 PC算法<br/>无隐变量"]
        FCI["5_3 FCI<br/>允许隐变量"]
        PC -->|"放宽假设"| FCI
    end

    subgraph Score["基于评分（结构优化）"]
        GES["5_2 GES<br/>贪婪等价搜索"]
        NOTEARS["5_4 NOTEARS<br/>连续约束优化"]
    end

    subgraph Time["时序扩展"]
        PCMCI["6_1 PCMCI<br/>时序因果"]
    end

    PC -->|"转换为评分"| GES
    GES -->|"高维连续化"| NOTEARS
    PC -->|"加入时序"| PCMCI
    FCI -->|"加入时序"| PCMCI
```

---

## 模块目录

| 模块 | 主题 | 知识点数 | 
|------|------|----------|------|
| [Module 0](./Module_0_Tools/README.md) | 数学工具基础 | 4 | 
| Module 1 | 经验过程理论 | 3 | 
| Module 2 | 稀疏回归 | 6 | 
| Module 3 | 非参数方法 | 6 | 
| Module 4 | 因果推断 | 4 | 
| Module 5 | 因果发现 | 4 | 
| Module 6 | 时间序列 | 3 | 
| Module 7 | 金融应用 | 4 | 

**总计：34 个知识点文件 + 3 个综合项目（计划中）**

---

## 跨模块综合题

完成 Module 0-2 后，尝试以下综合题：

**综合题 0-1-2：** 给定 n=200, p=1000 的设计矩阵 X（满足 RIP），Lasso 的预测误差界是多少？  
你需要：`0_3`（浓度不等式）→ `1_2`（经验过程）→ `2_1`（Oracle 不等式）

完成 Module 4 后：

**综合题 2-3-4：** 用 DML 估计高维医疗数据中的 ATE，如何选择 nuisance 估计器？  
你需要：`2_1` + `3_2` → `4_2` → 对 `4_3` 与 `4_2` 进行效率比较

---

## 模块质量标准（独创元架构）

本项目中的所有微型教材均严格遵循原作者独创的“五层认知架构”标准编写。这不仅是开源代码的组织形式，也是未来出版教材的闭源底层骨架：

```
Layer 0: 认知锚点（Hook）       — 真实场景引入
Layer 1: 定位层                — 前置 / 本节 / 后置
Layer 2: 演化层                — 逻辑必然性 + 反事实
Layer 3: 理论层                — 公式+直觉双轨 + 伤痕展示
Layer 4: 关系层                — 横向对比 + 调用契约
Layer 5: 实践层                — 验证型/对比型/诊断型实验
```

---

*项目启动：2026-04-15 | 作者/维护者：hdstats-lab Project 原作者*

---

> ⚠️ **商业实体出版与版权声明 (Commercial IP Reservation)**
> 
> 本项目所有源代码基于 **Apache License 2.0** 协议开源，文本及教程类内容基于 **CC BY-NC-SA 4.0** 共享。
> 
> **特别声明**：《重构高维统计：PYTHON漫游数字空间》相关的书籍名称、首发独创的章节结构体系及全部核心理论推导内容的**商业出版权、衍生品制作与发行权**归原作者全权独占保留。任何未经授权的机构或个人不得将本项目主体内容打包用于付费专栏、商用教培或实体/电子出版物的牟利性售卖。在此项目中提交的外部实质贡献 (PR)，将会受限于 [CLA (贡献者许可协议)](./CONTRIBUTING.md) 以确保后续顺畅出版。
>
> ⚠️ **Commercial IP Reservation (English)**
> 
> All source code in this project is open-sourced under the **Apache License 2.0**, while text and tutorial contents are shared under **CC BY-NC-SA 4.0**.
> 
> **Special Declaration**: The commercial publication rights, derivatives production, and distribution rights regarding the book title "*Refactoring High-Dimensional Statistics*", the original chapter architecture, and the core theoretical contents are exclusively reserved by the original author. No unauthorized institution or individual may package the main content of this project for paid columns, commercial training, or profitable physical/electronic publications. Any external substantial contribution (PR) submitted to this project will be subject to the [CLA (Contributor License Agreement)](./CONTRIBUTING_EN.md) to ensure unhindered future publication.
