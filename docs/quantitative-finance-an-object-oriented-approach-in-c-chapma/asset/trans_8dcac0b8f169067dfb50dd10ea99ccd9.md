

```
class MBinary {
public:
MBinary(
    /// Vector of pointers to underlying assets.
    const std::vector<const BlackScholesAsset&> xUnderlying,
    /// (Deterministic) term structure of interest rates.
    const TermStructure& xts,
    /// Time line collecting all event dates.
    const Array<double,1>& xtimeline,
    /// A 2 x N matrix of indices, where each column represents
    /// the indices of an (asset,time) combination affecting
    /// the payoff.
    const Array<int,2>& xindex,
    /// Payoff powers.
    const Array<double,1>& xalpha,
    /// Exercise indicators.
    const Array<int,2>& xS,
    /// Exercise condition matrix.
    const Array<double,2>& xA,
    /// Strike vector.
    const Array<double,1>& xa
);
/* ... */
};
```

清单 4.1: MBinary 构造函数的声明。

函数。然而，这些将在第 7 章和第 8 章的相关上下文中讨论。

### 4.4.2 具有离散事件日期的期权的价格和对冲敏感度

考虑第 4.3 节中描述的任何一种具有离散事件日期的期权，例如表 4.2 中的障碍期权——连同一组事件日期 \(T_k\) 和一个基础 BlackScholesAsset，此表中的条目完全表征了期权。因此，一般来说，类 `MBinary` 的构造函数需要清单 4.1 中的输入，其中向量 `a`（输入 `xa`）、\(\alpha\)（输入 `xalpha`）和矩阵 `S`（输入 `xS`）、`A`（输入 `xA`）定义如 (4.51) 所示，而 \(2 \times n\) 索引矩阵表示索引映射 \(\tilde{i}(i)\) 和 \(\tilde{k}(k)\)（回顾 \(n\) 是收益表示的 `payoff` 维度）。因此，对于单一基础资产且有 4 个监测日期的障碍期权，其中 \(\tilde{i}(i) = 1\) 和 \(\tilde{k}(k) = k\)，我们有（注意资产索引的偏移，因为 C++ 索引从零开始）：

```
xindex = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 2 & 3 & 4 \end{pmatrix} (4.116)
```

| 1 | 4.475086394 |
|---|---|
| 2 | 0.494481802 |
| 3 | 0.176394120 |
| 4 | 0.089075387 |
| 5 | 0.053365158 |
| 6 | 0.035431662 |
| 7 | 0.025206325 |
| 8 | 0.018846073 |

表 4.9 一年内在 52 个每周事件日期对基础资产进行观察的协方差矩阵的前八个特征值。基础资产的波动率恒定为每年 42%。

对于支付两个资产最大值的 M-Binary，其中 \(\tilde{i}(i) = i\) 和 \(\tilde{k}(k) = 1\)，我们有

```
xindex = \left( \begin{array}{ c c }
0 & 1 \\
1 & 1
\end{array} \right)
```

有了这些输入，我们就可以按照第 4.3.1 节中定义的方式初始化变量 \(\beta\)、\(h\) 和 \(C\)。这是在 `MBinary::initialise()` 中完成的。

要通过 (4.52) 对期权进行定价，可以调用成员函数 `price()`。在这里，唯一剩下的任务是计算多元正态分布的累积分布函数。此任务委托给第 2.2.3 节中介绍的类 `MultivariateNormal` 的一个实例。

对于某些类型的收益，例如事件日期数量众多的障碍期权或回顾期权，人们可能会质疑 Skipper/Buchen 方法的实用性：如果评估非常高维正态分布的最佳方法是蒙特卡洛方法，那么直接通过蒙特卡洛模拟实现期权价格（如第 7 章所做）是否不是更好？人们可能会说，如果多元累积分布函数是通过蒙特卡洛模拟计算的，那么这两种方法在本质上是等价的。34 然而，尤其是在事件日期数量众多时，协方差矩阵在数值上不会具有满秩，这意味着并非所有特征值都足够不同于零以在计算中发挥作用。例如，表 4.9 给出了一年内 52 个每周事件日期集合的协方差矩阵的前八个特征值。只有主导特征值足够大以具有相关性，从而显著降低计算工作量——在此示例中，第一个特征值覆盖了超过 80% 的变异性，前两个覆盖了约 90%，前五个超过 95%，前八个约 97.5%。这尤其重要

34 诸如 (4.52) 的公式仍通常被视为“闭式”，尽管评估高维正态累积分布函数远非如此，这表明“闭式”与数值解之间的区别更多是语义上的而非实际的。

在使用准随机方法时。35 此外，在近乎连续监测（例如障碍期权或回顾期权）的情况下，相应的连续监测期权对正确价格给出了非常接近的近似。第 4.3.5 节中提出的公式将这些期权表示为构建块的组合，这些构建块是行权维度非常低（例如 1 或 2）的 M-Binary。从我们的角度来看，Skipper/Buchen 公式的主要优势在于它允许我们采用“一次实现”的方法，即定价公式只需实现一次，只需指定其收益即可对非常大的一类异国期权进行定价。

这一“一次实现”策略也适用于对冲敏感度（“希腊字母”）。如果 V_t 表示时间 t 时 M-Binary 的价格，我们主要关心 V_t 相对于基础资产的第一阶和第二阶导数（期权的 delta 和 gamma）以及相对于波动率的第一阶导数（期权的 vega）。36

为了执行所需的微分，我们将 (4.52) 中的多元正态累积分布函数表示为多重积分

```
\int_{-\infty}^{a_1} \cdots \int_{-\infty}^{a_n} (2\pi)^{-\frac{1}{2}p} \det_p(\rho SCS)^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} z^\top (SCS)^+ z \right\} dz \quad (4.118)
```

其中 z 是一个 m 维向量。van Pelt–ten Kleij (2004) 的这种多元正态密度表示允许奇异协方差矩阵 SCS，在这种情况下 (SCS)^+ 是 SCS 的 Moore/Penrose 逆37。p 是协方差矩阵的秩，det_p SCS 是 p 个正特征值的乘积。当 p = m 时，(4.118) 与文献中通常见到的多元正态表示一致。38

为了便于实现，将 V_t 表示为 P_t I_t，其中 I_t 由 (4.118) 给出，并且

```
P_t = \beta \prod_{j=1}^n (X_{(j|t)}(t))^{\alpha_j}
```

对于期权 delta，我们有

```
\frac{\partial V_t}{\partial X_t(t)} = P_t \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial P_t}{\partial X_t(t)} \quad (4.119)
```

这两个偏导数在私有成员函数 dPX(int i) 和 dIX(int i) 中实现。对于前者，

```
\frac{\partial P_t}{\partial X_t(i)} = \tilde{\alpha}_i \frac{P_t}{X_t(i)} \quad (4.120)
```

其中 \(\tilde{\alpha}_i\) 是所有 \(\bar{t}(j) = i\) 的 \(\alpha_j\) 之和。要实现 dIX(int i)，请注意这可以写成

```
\frac{\partial I_t}{\partial X_t(i)} = \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(i)} \int_{-\infty}^{h_1} \dots \int_{-\infty}^{h_{m-(i)}} (2\pi)^{-\frac{1}{2}p} (\det p_j \hat{C}^{(j)})^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} (\underline{z}^{(j)})^T (\hat{C}^{(j)})^+ \underline{z}^{(j)} \right\} d\underline{z}^{(j)} \quad (4.121)
```

为了得到“帽”参数，通过“冻结” \(z_j = h_j\) 将多维积分 (4.118) 的维度减一，因为我们正在应用链式法则并对 \(h_j\) 求导，\(h_j\) 是其中一个积分的上限）：通过定义来简化符号

```
\hat{C} = SCS \quad \text{and} \quad \eta = (2\pi)^{-\frac{1}{2}p} \det(p_t S C S)^{-\frac{1}{2}}
```

密度变为

```
\eta \exp \left\{ -\frac{1}{2} \sum_{l=1}^m \sum_{k=1}^m z_l \hat{C}_{lk}^{+-} z_k \right\}
```

在设置 \(z_j = h_j\) 之后，

```
\eta \exp \left\{ -\frac{1}{2} \sum_{\substack{l \neq j \\ k \neq j}} z_l \hat{C}_{lk}^{+-} z_k - \frac{1}{2} \sum_{l \neq j} h_j \hat{C}_{jl}^{+-} z_l - \frac{1}{2} h_j^2 \hat{C}_{jj}^{+-} \right\} \quad (4.122)
```

请注意 39 对于任何有效的协方差矩阵 \(H\) 和 n 维向量 \(\mu\) 和 \(y

```
\exp \left\{ -\frac{1}{2} (y - H\mu)^T H^+ (y - H\mu) \right\} = \exp \left\{ \mu^T \underline{y} - \frac{1}{2} \mu^T H \mu \right\} \exp \left\{ -\frac{1}{2} \underline{y}^T H^+ \underline{y} \right\} \quad (4.123)
```

现在通过设置来定义一个新的 \((n-1) \times (m-1)\) 矩阵 \(\hat{C}^{(j)}\)

```
(\hat{C}^{(j)})_{kl}^+ = \hat{C}_{lk}^{+-} \text{ for } l, k \neq j \quad (4.124)
```

并删除第 j 行和第 j 列，\(\hat{C}^{(j)}\) 然后通过计算得到

```
\hat{C}^{(j)} = \left( (\hat{C}^{(j)})^+ \right)^+
```

35 有关此问题的进一步讨论，请参见第 7 章。36 其他敏感度，例如相对于时间、利率和行权价的敏感度，可以类似地计算，但实际意义较小。时间和行权价只是期权合约的特征，而利率的任何不确定性通常由基础资产的波动率主导——当这种情况不成立时，可以显式建模随机利率；请参见第 8 章。37 在我们的上下文中，SCS 是正半定矩阵，矩阵 A 的 Moore/Penrose 逆 A^+ 是奇异值分解（SVD）。如果 SCS 的 SVD 是 UAU^T，其中 A 是 SCS 的特征值对角矩阵，那么 (SCS)^+ = UA^+U^T，其中 A^+ 是对角矩阵，其 (A^+)^{ii} = (A_{ii})^{-1}。38 参见例如 Kotz, Balakrishnan and Johnson (2000)。

