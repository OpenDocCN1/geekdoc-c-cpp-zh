

![](img/2d438f11aab79acde5a004f211ec93df_180_0.png)

**图 7.1.** 聚类方法的属性。

聚类 \( K \subseteq \Phi \) 是客观的，它“比其他聚类更小，并且在聚类数量、所用变量和差异程度上与专家聚类不同”[11]。需要通过样本 \( Z \) 找出客观聚类，即现有客观簇 \( K_1, K_2, ..., K_{k^\circ} \) 的数量 \( k^\circ \) 和构成。

### 7.1.3 相似性度量

表 7.1 给出了两个对象之间以及对象与簇之间的相似性度量。簇间相似性度量的选择影响着在属性空间中划分出的对象几何分组的类型。因此，基于近邻距离的算法在分组具有复杂链状结构时工作良好。当期望的分组在属性空间中形成球状云时，使用远邻距离。使用质心距离和中间邻近距离的算法处于中间位置，在分组呈椭球形状时效果最佳。

为了估计两个不同聚类之间的接近程度，对于对象集 \(X\)，可以使用相似性度量[12]：

\[
K = \{K_1, K_2, ..., K_{k_1}\}, \quad Q = \{Q_1, Q_2, ..., Q_{k_2}\}
\]

\[
d(K, Q) = \frac{\frac{1}{2} \left( \sum_{i=1}^{k_1} |K_i|^2 + \sum_{j=1}^{k_2} |Q_j|^2 \right) - \sum_{i=1}^{k_1} \sum_{j=1}^{k_2} |K_i \cap Q_j|^2}{\frac{1}{2} \left( \sum_{i=1}^{k_1} |K_i|^2 + \sum_{j=1}^{k_2} |Q_j|^2 \right)} \quad (7.2)
\]

其中 \(k_1, k_2\) 分别是聚类 \(K\) 和 \(Q\) 中的簇数；\(|K_i|, |Q_j|\)（\(i=1,2,\dots,k_1;\ j=1,2,\dots,k_2\)）分别是簇 \(K_i\) 和 \(Q_j\) 中的元素个数。

**表 7.1.** 相似性度量。

| 对象之间，\(d(X_i, X_j)\) | 簇之间，\(d(K_i, K_j)\) | 对象与簇之间，\(d(X, K_i)\) |
| :--- | :--- | :--- |
| **欧氏空间**<br>\(d_E(X_i, X_j) = \left[\sum_{l=1}^m (x_{il} - x_{jl})^2\right]^{1/2}\) | **近邻**<br>\(d_{\min}(K_i, K_j) = \min_{X_i \in K_i,\ X_m \in K_j} d(X_i, X_m)\) | **最近邻**<br>\(d_{NN}(X, K_i) = \min_{X_k \in K_i} d(X, X_k)\) |
| **加权欧氏空间**<br>\(d_{WE}(X_i, X_j) = \left[\sum_{l=1}^m w_l (x_{il} - x_{jl})^2\right]^{1/2}\) | **远邻**<br>\(d_{\max}(K_i, K_j) = \max_{X_i \in K_i,\ X_m \in K_j} d(X_i, X_m)\) | **相似性度量函数**<br>\(d_{PMS}(X, K_i) = \left( \prod_{X_k \in K_i} d(X, X_k) \right)^{1/n_i}\) |
| **势函数-1**<br>\(d_{P1}(X_i, X_j) = \left[1 + \alpha d_E^2(X_i, X_j)\right]^{-1},\ \alpha > 0\) | **中间邻居**<br>\(d_{mean}(K_i, K_j) = \frac{1}{n_i \cdot n_j} \sum_{X_i \in K_i} \sum_{X_m \in K_j} d(X_i, X_m)\) | **马氏距离**<br>\(d_M(X, K_i) = (X - \mu_i)^T C_i^{-1} (X - \mu_i)\) |
| **势函数-2**<br>\(d_{P2}(X_i, X_j) = \exp(-\alpha d_E(X_i, X_j))\) | **质心距离**<br>\(d_C(K_i, K_j) = d_E(\mu_i, \mu_j)\) | **势函数**<br>\(d_P(X, K_i) = \frac{1}{n_i} \sum_{X_k \in K_i} d_P(X, X_k)\) |
| **势函数-3**<br>\(d_{P3}(X_i, X_j) = \left| \frac{\sin(\alpha d_E^2(X_i, X_j))}{\alpha d_E^2(X_i, X_j)} \right|\) | **势函数**<br>\(d_P(K_i, K_j) = \frac{1}{n_i \cdot n_j} \sum_{X_i \in K_i} \sum_{X_m \in K_j} d_P(X_i, X_m)\) | **角度相似性度量**<br>\(d_{PSJ}(X, K_i) = \left[ \prod_{X_k \in K_i} \sin d(X, X_k) \right]^{1/n_i}\) |
| **角度度量**<br>\(d(X_i, X_j) = \arccos\left[ \frac{X_i \cdot X_j}{|X_i| \cdot |X_j|} \right]\) | **马氏距离**<br>\(d_M(K_i, K_j) = (\mu_i - \mu_j)^T C^{-1} (\mu_i - \mu_j)\) | **到簇“质心”的距离**<br>\(d_C(X, K_i) = d_E(X, \mu_i)\) |

其中 \(\mu_j = \frac{1}{n_j} \sum_{X_k \in K_j} X_k\) 是簇 \(K_j\) 的均值向量；\(w_l\) 是加权系数；\(C_i\) 是簇 \(K_i\) 的协方差矩阵，\(C = C_i = C_j\)。

值 \(d(K, Q)\) 的取值范围为 0 到 1：当聚类 \(K\) 和 \(Q\) 的划分完全一致时，\(d(K, Q) = 0\)；当划分完全不同时，\(d(K, Q) = 1\)。

例如，对于集合 \(X = \{a, b, c, d, e, f, g, h, l, m\}\)，设得到两个聚类 \(K\) 和 \(Q\)：

\[
K = \{(a, b, c), (d, e, f), (g, h), (l, m)\};\quad k_1 = 4;\quad |K_1| = |K_2| = 3;\quad |K_3| = |K_4| = 2;
\]
\[
Q = \{(a, b), (c, d, e, f), (g, h, l, m)\};\quad k_2 = 3;\quad |Q_1| = 2;\quad |Q_2| = 4;\quad |Q_3| = 4.
\]

于是，

\[
\sum_{i=1}^{4} |K_i|^2 = 3^2 + 3^2 + 2^2 + 2^2 = 26; \quad \sum_{j=1}^{3} |Q_j|^2 = 2^2 + 4^2 + 4^2 = 36;
\]

\[
K_1 \cap Q_1 = \{a, b\},\ |K_1 \cap Q_1| = 2; \quad K_3 \cap Q_1 = \emptyset,\ |K_3 \cap Q_1| = 0;
\]
\[
K_1 \cap Q_2 = \{c\},\ |K_1 \cap Q_2| = 1; \quad K_3 \cap Q_2 = \emptyset,\ |K_3 \cap Q_2| = 0;
\]
\[
K_1 \cap Q_3 = \emptyset,\ |K_1 \cap Q_3| = 0; \quad K_3 \cap Q_3 = \{g, h\},\ |K_3 \cap Q_3| = 2;
\]
\[
K_2 \cap Q_1 = \emptyset,\ |K_2 \cap Q_1| = 0; \quad K_4 \cap Q_1 = \emptyset,\ |K_4 \cap Q_1| = 0;
\]
\[
K_2 \cap Q_2 = \{d, e, f\},\ |K_2 \cap Q_2| = 3; \quad K_4 \cap Q_2 = \emptyset,\ |K_4 \cap Q_2| = 0;
\]
\[
K_2 \cap Q_3 = \emptyset,\ |K_2 \cap Q_3| = 0; \quad K_4 \cap Q_3 = \{l, m\},\ |K_4 \cap Q_3| = 2.
\]

\[
\sum_{i=1}^{4} \sum_{j=1}^{3} |K_i \cap Q_j|^2 = 2^2 + 1 + 3^2 + 2^2 + 2^2 = 22;
\]
\[
d(K, Q) = \frac{0.5(26 + 36) - 22}{31} \approx 0.3
\]

让我们考虑 \(X\) 中每一对可能的对象 \((X_i, X_j)\)，并确定：

- 1. 两个对象在 \(K\) 中属于同一个簇且在 \(Q\) 中也属于同一个簇的对数：

\[
a_{K,Q} = \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \alpha_{K,Q}(X_i, X_j)
\]

\[
\alpha_{K,Q}(X_i, X_j) = 
\begin{cases}
1, & \text{如果 } X_i, X_j \in K_q \text{ 且 } X_i, X_j \in Q_s,\\
0, & \text{否则}.
\end{cases}
\]

- 2. 两个对象在 \(K\) 中属于同一个簇但在 \(Q\) 中属于不同簇的对数：

\[
b_{K,Q} = \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \beta_{K,Q}(X_i, X_j)
\]

\[
\beta_{K,Q}(X_i, X_j) = 
\begin{cases}
1, & \text{如果 } X_i, X_j \in K_q,\ X_i \in Q_l,\ X_j \in Q_s,\ l \neq s,\\
0, & \text{否则}.
\end{cases}
\]

- 3. 两个对象在 \(Q\) 中属于同一个簇但在 \(K\) 中属于不同簇的对数：

\[
c_{K,Q} = \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \gamma_{K,Q}(X_i, X_j)
\]

\[
\gamma_{K,Q}(X_i, X_j) = 
\begin{cases}
1, & \text{如果 } X_i, X_j \in Q_q,\ X_i \in K_t,\ X_j \in K_s,\ t \neq s,\\
0, & \text{否则}.
\end{cases}
\]

其中 \(q \in \{1,\dots,k_2\}\)，\(s, t \in \{1,\dots,k_1\}\)。

可以基于这些值引入相似性度量，例如：

\[
d_G(K, Q) = \frac{a_{K,Q}}{a_{K,K} + b_{K,Q} + c_{K,Q}}
\]

\[
d_M(K, Q) = \sqrt{\frac{a_{K,Q}}{a_{K,K} + b_{K,Q}} \cdot \frac{a_{K,Q}}{a_{K,Q} + c_{K,Q}}}
\]

\(d_G(K, Q), d_M(K, Q)\) 的值越大，聚类之间的差异越小。

### 7.1.4 信息属性选择与最佳聚类搜索：方法分类的通用方法

设有 \(k\) 个对象类 \(K_1, K_2, ..., K_k\)。每个对象由 \(m\) 个属性描述。类 \(K_l\)（\(l = 1, 2, ..., k\)）包含 \(n_l\) 个对象：

\[
n_1 + n_2 + ... + n_k = n
\]

我们将信息属性的选择理解为使压缩映射 \(F\) 满足：

\[
\{X^m\} \xrightarrow{F} \{X^{m_1}\}, \quad m_1 < m
\]

\[
F = F(K_1, K_2, ..., K_k)
\]

并达到某个质量泛函 \(J_X(F)\) 的极值。我们可以将每个这样的映射与向量：

\[
V = (V_1, V_2, ..., V_m)
\]

相关联，其中如果 \(X^i\) 进入所选属性的组成，则 \(V_i = 1\)，否则 \(V_i = 0\)。然后可以将泛函 \(J_X(F)\) 视为定义在单位超立方体 \([0, 1]^m\) 顶点上的函数 \(g_{m_1}(V)\)。需要找到一个顶点，使 \(g_{m_1}(V)\) 达到极值。

从初始属性系统中选择信息属性子系统的问题的数学表述可以表示为：

\[
g_{m_1}(V) \to \min_{V \in D}; \quad D = \{V \in \mathbb{R}^m; V_j = 0 \lor 1\} \quad (7.3)
\]

如果所需子系统的维数 \(m_1\) 未定义；或者以下形式：

\[
g_{m_1}(V) \to \min_{V \in D}; \quad G = \left\{V \in D; \sum_{j=1}^{m} V_j = m_1\right\} \quad (7.4)
\]

如果所需子系统的维数已给定。集合 \(D\) 的元素是划分格（即单位 \(m\) 维超立方体）的顶点。图 7.2 给出了 \(m=4\) 时属性选择超立方体的示例。

该问题的特殊性在于，在大多数情况下函数是多极值的，无法用解析方法研究，因此为了寻找其极值，采用了不同的顶点选择过程，并对其质量进行当前评估。质量判据是从 *先验* 数据和属性系统的初步分析出发定义的。

一般来说，选择最优属性子集只有一种方法，即对初始属性集的每个可能子集进行完全选择。这里变体的数量巨大，从总数为 \(m\) 的属性中选择最佳的 \(m_1\) 元属性子集，需要对函数进行 \(\frac{m!}{m_1!(m-m_1)!}\) 次比较

![](img/2d438f11aab79acde5a004f211ec93df_184_0.png)

**图 7.2.** 属性选择格的示例（\(m = 4\)；顶点是集合 \(D\) 的元素）。

