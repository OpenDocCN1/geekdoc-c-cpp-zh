
重载以允许提前行权和类似路径条件。2 这导致路径条件以一种天真的方式被应用，即在有限差分网格的每个节点上，如下文 (5.3) 中定义的状态变量 x 被转换为相应的基础资产价值 S，并且路径条件（例如，如果立即行权的收益超过持续价值，即持有期权的价值，则提前行权）基于此 S 进行评估。有更复杂的方法将有限差分方案适应提前行权的自由边界问题，这里不予介绍。3

下面描述的三种有限差分方案在一个类层次结构中实现，最简单的方案（“显式”方案）构成基类 FiniteDifference，ImplicitFiniteDifference 和 CrankNicolson 从中派生。公共类声明给于清单 5.3、5.6 和 5.7 — 注意，方案的实现仅在类构造函数和成员函数 rollBack() 中有所不同。鉴于所有方案都在状态 j 的整个网格上计算 PDE 的解，因此很容易提取对冲敏感度 delta 和 gamma 的有限差分近似值。成员函数 delta() 和 gamma() 将报告当前时间片中中央（平价）状态的这些值。当前切片的时间取决于 rollBack() 的前一次调用，并且通常只有在我们之前通过网格“回滚”到时间零时，调用 delta() 或 gamma() 才有意义，在这种情况下，将报告初始时间的对冲敏感度。

## 5.2 显式有限差分方法

考虑方程 (4.9)，即 Black/Scholes 偏微分方程，

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - \partial_2 C(t, S(t)) S(t))
```

考虑恒定股息收益率 $\delta$，这变为

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - (r - \delta) \partial_2 C(t, S(t)) S(t))
```

并将变量更改为 $x = \ln S$ 并定义 $\nu := r - \delta$ 得到具有常系数的 PDE，

```
-\partial_t C(t, x(t)) = \frac{1}{2} \sigma^2 \partial_{2,2} C(t, x(t)) + \nu \partial_2 C(t, x(t)) - r C(t, x(t)) \quad (5.3)
```

即，$x$ 和 $t$ 在 $C$ 及其偏导数之外没有依赖关系。用关于 $t$ 的前向差商近似偏导数，并用关于 $x$ 的中心差商

```
class FiniteDifference {
public:
    FiniteDifference(const BlackScholesAsset& xS, double xr,
                     double xt, int xN, int xM);
    //// Calculate the value of the underlying asset at a given
    //// grid point.
    inline double underlying(int i, ////< Time index
                             int j ////< State index
                             ) const;
    inline void underlying(int i, Array<double,1>& u) const;
    inline void apply_payoff(int i, boost::function<double (double)> f);
    virtual void rollback(int from, int to);
    //// Rollback with early exercise or similar condition.
    virtual void rollback(int from, int to,
                          boost::function<double (double,double)> f);
    inline double result() const { return gridSlice(Nj); };
    double delta() const;
    double gamma() const;
};
```

商，得到

\[ - \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - r C_{i+1,j} \quad (5.4) \]

其中 \( C_{i,j} = C(t_i, x_j) \)，对所有 \( i \) 和 \( j \) 有 \( t_{i+1} = t_i + \Delta t \) 和 \( x_{j+1} = x_j + \Delta x \)。遵循 Clewlow 和 Strickland (1998) 的表述，这可以写成

\[ \begin{aligned} C_{i,j} &= p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1} \quad (5.5) \\ p_u &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} + \frac{\nu}{2\Delta x} \right) \\ p_m &= 1 - \Delta t \frac{\sigma^2}{\Delta x^2} - r \Delta t \\ p_d &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} - \frac{\nu}{2\Delta x} \right) \end{aligned} \]

以这种方式从时间 \( t_{i+1} \) “回滚”到时间 \( t_i \) 在类 FiniteDifference 的成员函数 rollback() 中实现（参见清单 5.4）。在极限情况下，(5.5) 等同于在（三叉）树上计算贴现期望。同样，在任何离散化水平下，如果有人

4 另请参见网站上的 C++ 源文件 FiniteDifference.cpp。

```
void FiniteDifference::rollback(int from,int to)
{
    int i,j;
    for (i=from-1;i>=to;i--) {
        for (j=1;j<2*Nj-1;j++) {
            tmp(j) = pu * gridslice(j+1) + pm * gridslice(j)
                + pd * gridslice(j-1);
            gridslice = tmp;
        }
        // boundary conditions
        boundary_condition(gridslice); }
}
```

清单 5.4：通过显式有限差分网格“回滚”。

将 (5.3) 中的 \(rC(t,x(t))\) 近似为 \(rC_{i,j}\)，而不是像 (5.4) 中的 \(rC_{i+1,j}\)，即

\(-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - rC_{i,j}\) (5.6)

这产生

\(C_{i,j} = \frac{1}{1+r\Delta t}(p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1})\) (5.7)

\(p_u = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)\)

\(p_m = 1 - \Delta t \frac{\sigma^2}{\Delta x^2}\)

\(p_d = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)\)

然而，类 `FiniteDifference` 中的实现使用表示式 (5.5)，其中 \(p_u\)、\(p_m\) 和 \(p_d$ 在构造函数中初始化。此外，构造函数设置了有限差分方案运行的 \((\Delta t, \Delta x)$ 网格。

这里必须小心以确保方案收敛。为了当前论证的目的，对于网格边界之外的任何 \(j$，将 \(C_{i,j}$ 设置为零。然后 (5.7) 可以写成矩阵形式为

\(C_{i,:} = A C_{i+1,:}.\) (5.8)

```
FiniteDifference::
FiniteDifference(const double r,double T,int N,int M)
{
    // precompute constants
    double sig = S.volatility(0.0,T);
    dt = T / N;
    nu = r - 0.5 * sig*sig;
    // Adjust nu for dividend yield - note that average dividend yield
    // over the life of the option is used. This is OK for European
    // options, but inaccurate for path-dependent (including American)
    // options when dividends actually are time-varying. */
    nu -= S.dividendYield(0.0,T);
    dx = sig * std::sqrt(3.0 * dt);
    edx = std::exp(dx);
    double sigx = sig/dx;
    sigxdx = sigx;
    pu = 0.5 * dt * (sigx + nu / dx);
    pm = 1.0 - dt * sigx - r * dt;
    pd = 0.5 * dt * (sigx - nu / dx);
}
```

清单 5.5：类 FiniteDifference 的构造函数。

其中

\( A = \begin{pmatrix} p_m & p_u & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & p_d & p_m \end{pmatrix} \)

因此我们有

\( C_{0,-} = A^k C_{k,-}. \tag{5.9} \)

用于将某个任意时间步 \( k$ 中的值回滚到时间零。不可避免地，\( C_{k,-}$ 将因某些数值误差 \( e_{k,-}$ 而偏离“真实”的理论值 \( C_k$。仅考虑时间 \( k$ 处的此误差，(5.9) 变为

\( C_{0,-} = A^k(C_{k,-} + e_{k,-}) \tag{5.10} \)

即，\( C_{0,-}$ 将受到误差 \( A^k e_{k,-}$ 的影响。因此问题是，乘以 \( A^k$ 是减弱还是加剧误差，并且只有在前一种情况下

方案才可被视为稳定。为了回答这个问题，Seydel (2006) 提供了线性代数中的两个有用引理。5

### 引理 5.1

定义 \(\rho(A)$ 为 \(M \times M$ 矩阵 \(A$ 的谱半径，

\(\rho(A) := \max_i |\lambda_i^A|\)

其中 \(\lambda_1^A, \dots, \lambda_M^A$ 是 \(A$ 的特征值。那么

\(\rho(A) < 1 \Leftrightarrow A^k z \to 0 \text{ for all } z \text{ and } k \to \infty \Leftrightarrow \lim_{k \to \infty} \{(A^k)_{ji}\} = 0\)

因此，如果 \(A$ 最大绝对特征值小于 1，则 (5.10) 中的误差会被减弱。为了推导确保这一点的 \(\Delta x$ 的充分条件，我们使用

### 引理 5.2

令 \(G = \begin{pmatrix} \alpha & \beta & 0 \\ \gamma & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \beta \\ 0 & & \gamma & \alpha \end{pmatrix}$ 为一个 \(M \times M$ 矩阵。

\(G$ 的特征值 \(\lambda_j^G$ 和特征向量 \(v^{(j)}$ 为

\(\lambda_j^G = \alpha + 2\beta \sqrt{\frac{\gamma}{\beta}} \cos \frac{j\pi}{M+1}, \quad j=1, \dots, M\)

\(v^{(j)} = \left( \sqrt{\frac{\gamma}{\beta}} \sin \frac{j\pi}{M+1}, \left( \sqrt{\frac{\gamma}{\beta}} \right)^2 \sin \frac{2j\pi}{M+1} \dots \left( \sqrt{\frac{\gamma}{\beta}} \right)^M \sin \frac{Mj\pi}{M+1} \right)\)

因此，如果误差被减弱，则

\(\left| p_m + 2p_u \sqrt{\frac{p_d}{p_u}} \cos \frac{j\pi}{M+1} \right| < 1 \quad \forall 1 \le k \le M \Leftrightarrow |p_m + 2\sqrt{p_d p_u}| < 1 \quad \forall 1 \le k \le M\)

代入 (5.7)，这变为

\(\left| 1 - \Delta t \frac{\sigma^2}{\Delta x^2} \pm \Delta t \left( \frac{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} }{\Delta x^2} \right) \right| < 1 \Leftrightarrow \begin{cases} \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < \frac{\sigma^2}{\Delta x^2} \\ \Delta t \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < 2 - \Delta t \frac{\sigma^2}{\Delta x^2} \end{cases}\)
