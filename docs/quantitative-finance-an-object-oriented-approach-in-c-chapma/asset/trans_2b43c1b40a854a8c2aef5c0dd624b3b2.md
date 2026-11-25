

用欧洲看涨期权 \(c(S, \tau)\) 和提前行权溢价来表示 \(C(S, \tau)\)，则有

\(C(S, \tau) = c(S, \tau) + \kappa a_1 S^{b_1} \tag{4.138}\)

看跌期权同理

\(P(S, \tau) = p(S, \tau) + \kappa a_2 S^{b_2} \tag{4.139}\)

在临界资产价格 \(S^*\) 和 \(S^*\) 处，美式期权价格等于提前行权所得。

\(C(S^*, \tau) = S^* - K \tag{4.140}\)
\(P(S^*, \tau) = K - S^* \tag{4.141}\)

令 (4.140) 和 (4.141) 两侧的斜率相等，得到附加方程

\(\frac{\partial}{\partial S} C(S^*, \tau) = 1 \tag{4.142}\)
\(\frac{\partial}{\partial S} P(S^*, \tau) = -1 \tag{4.143}\)

联立 (4.140) 和 (4.142) 以消去 \(\kappa a_1\)，得到

\(S^* - K = c(S^*, \tau) + (1 - e^{-q\tau} N(h_1(S^*))) \frac{S^*}{b_1} \tag{4.144}\)

其中

\(h_1(S^*) = \frac{\ln \frac{S^*}{K} + (r - q + \frac{1}{2}\sigma^2) \tau}{\sigma \sqrt{\tau}}\)

可使用根搜索算法求解 (4.144) 得到 \(S^*\)。将此 \(S^*\) 代回 (4.142)，并利用该结果在 (4.138) 中消去 \(\kappa a_1\)，可得到近似美式看涨期权公式

\(C(S, \tau) = \begin{cases} c(S, \tau) + A_1 (\frac{S}{S^*})^{b_1} & \text{for } S < S^* \\ S - K & \text{for } S \ge S^* \end{cases} \tag{4.145}\)

其中

\(A_1 = (1 - e^{-q\tau} N(h_1(S^*))) \frac{S^*}{b_1}\)

同理，(4.141) 和 (4.143) 对 \(S^*\) 构成不动点问题，

\(K - S^* = p(S^*, \tau) + (1 - e^{-q\tau} N(-h_1(S^*))) \frac{S^*}{b_2} \tag{4.146}\)

由此得到的近似美式看跌期权公式为

\(P(S, \tau) = \begin{cases} p(S, \tau) + A_2 (\frac{S}{S^*})^{b_2} & \text{for } S > S^* \\ K - S & \text{for } S \le S^* \end{cases} \tag{4.147}\)

其中

\(A_2 = (e^{-q\tau} N(-h_1(S^*)) - 1) \frac{S^*}{b_2}\)

作为求解 (4.144) 和 (4.146) 根搜索的初始点，Barone-Adesi 和 Whaley (1987) 建议最简单的方法是将行权价格 \(K\) 作为 \(S^*\) 的初始猜测值。或者，他们推导出近似行权值

```
\(\begin{aligned} S^* &= K + (S^*(\infty) - K)(1 - e^{d_1}) \\ d_1 &= -((r - q)\tau + 2\sigma\sqrt{\tau}) \frac{K}{S^*(\infty) - K} \end{aligned}\) (4.148)
```

并且

```
\(\begin{aligned} S^* &= S^*(\infty) + (K - S^*(\infty))e^{d_2} \\ d_2 &= ((r - q)\tau - 2\sigma\sqrt{\tau}) \frac{K}{K - S^*(\infty)} \end{aligned}\) (4.149)
```

其中 \(S^*(\infty)\) 和 \(S^*(\infty)\) 是期权到期时间无限时的临界值，即

```
\(S^*(\infty) = \frac{K}{1 - 2(-(N - 1) + \sqrt{(N - 1)^2 + 4M})^{-1}}\) (4.150)
```

```
\(S^*(\infty) = \frac{K}{1 - 2(-(N - 1) - \sqrt{(N - 1)^2 + 4M})^{-1}}\) (4.151)
```

### 4.5.2 Geske 和 Johnson 的复合期权近似方法

Geske 和 Johnson (1984) 指出，百慕大期权（即仅能在到期前的离散时间点集合中行权的期权）可以作为多重复合期权进行估值，并可采用闭式解定价（直到计算适当维度的多元正态累积分布函数）。他们分别计算具有一、两、三和四个均匀间隔的潜在行权时间的期权价值，然后使用 Richardson 外推法确定极限值（即潜在提前行权时间为连续集合的情况，也就是美式期权）。

当只有一个行权时间时，我们得到欧洲期权价格；将其记为 \(P_1(X(T_0), T_0, \overline{T})\)。对于两个潜在行权时间 \(T_1\) 和 \(T_2\)，时间线如下

```
\(\left\{ \begin{aligned} T_0^{(2)} &= T_0, T_1^{(2)} = T_0 + \frac{\overline{T} - T_0}{2}, T_2^{(2)} = \overline{T} \end{aligned} \right\}\) (4.152)
```

其中 \(T_0^{(2)} = T_0\) 表示“今天”，\(\overline{T}\) 是期权的到期时间。一旦到达 \(T_2^{(2)}\)，只剩下一个未来的行权时间，因此在时间 \(T_1^{(2)}\) 持有期权的价值由欧洲期权价格 \(P_1(X(T_1^{(2)}), T_1^{(2)}, \overline{T})\) 给出，该价值取决于基础资产 \(X\) 在时间 \(T_1^{(2)}\) 时的价值 \(X(T_1^{(2)})\)。如果 \(K\) 是看跌期权的行权价，则在 \(T_1^{(2)}\) 行权期权的价值为（如果期权处于实值状态）

\(K - X(T_1^{(2)})\) (4.153)

由于看跌期权的 Delta 始终大于 -1，不动点问题 \(X(T_1^{(2)})\)

\(K - X(T_1^{(2)}) = P_1(X(T_1^{(2)}), T_1^{(2)}, \overline{T})\) (4.154)

具有唯一解 \(\overline{\mathbf{X}}_1^{(2)}\)（临界股价），并且当且仅当 \(X(T_1^{(2)}) < \overline{\mathbf{X}}_1^{(2)}\) 时才会提前行权。因此，具有两个潜在行权时间的看跌期权在时间 \(T_1^{(2)}\) 的收益为

\((K - X(T_1^{(2)})) \mathbb{I}_{\{X(T_1^{(2)}) < \overline{\mathbf{X}}_1^{(2)}\}}\) (4.155)

以及在时间 \(\overline{T}\) 的收益为

\((K - X(T_2^{(2)})) \mathbb{I}_{\{X(T_2^{(2)}) < K\}} \mathbb{I}_{\{X(T_1^{(2)}) \ge \overline{\mathbf{X}}_1^{(2)}\}}\) (4.156)

注意这两个收益是互斥的。这些收益可以表示为 M-Binaries (4.51) 并使用 Skipper/Buchen 公式进行估值，其中 (4.156) 的估值涉及二元正态累积分布函数。将此值记为 \(P_2(X(T_0), T_0, \overline{T})\)。

接下来，考虑三个潜在行权时间，即时间线

\(\left\{ T_0^{(3)} = T_0, T_1^{(3)} = T_0 + \frac{\overline{T} - T_0}{3}, T_2^{(3)} = T_0 + \frac{2(\overline{T} - T_0)}{3}, T_3^{(3)} = \overline{T} \right\}\) (4.157)

然后，时间 \(T_2^{(3)}\) 处的临界股价 \(\overline{\mathbf{X}}_2^{(3)}\) 求解不动点问题

\(K - X(T_2^{(3)}) = P_1(X(T_2^{(3)}), T_2^{(3)}, \overline{T})\) (4.158)

时间 \(T_1^{(3)}\) 处的临界股价 \(\overline{\mathbf{X}}_1^{(3)}\) 求解

\(K - X(T_1^{(3)}) = P_2(X(T_1^{(3)}), T_1^{(3)}, \overline{T})\) (4.159)

（因为在 \(T_1^{(3)}\) 之后还剩下两个潜在行权时间）。期权随后具有三个互斥的收益：

\((K - X(T_1^{(3)})) \mathbb{I}_{\{X(T_1^{(3)}) < \overline{\mathbf{X}}_1^{(3)}\}}\) (4.160)

在时间 \(T_1^{(3)}\)，以及

\((K - X(T_2^{(3)})) \mathbb{I}_{\{X(T_2^{(3)}) < \overline{\mathbf{X}}_2^{(3)}\}} \mathbb{I}_{\{X(T_1^{(3)}) \ge \overline{\mathbf{X}}_1^{(3)}\}}\) (4.161)

在时间 \(T_2^{(3)}\)，以及

\((K - X(T_3^{(3)})) \mathbb{I}_{\{X(T_3^{(3)}) < K\}} \mathbb{I}_{\{X(T_2^{(3)}) \ge \overline{\mathbf{X}}_2^{(3)}\}} \mathbb{I}_{\{X(T_1^{(3)}) \ge \overline{\mathbf{X}}_1^{(3)}\}}\) (4.162)

在时间 \(T_3^{(3)} = \overline{T}\)。使用 Skipper/Buchen 公式对这些收益进行估值，我们得到价格 \(P_3(X(T_0), T_0, \overline{T})\)。

在 \(n\) 个潜在行权时间的一般情况下，我们有时间线

\(\left\{ T_0^{(n)} = T_0, \dots, T_k^{(n)} = T_0 + k \frac{\overline{T} - T_0}{n}, \dots, T_n^{(n)} = \overline{T} \right\}\) (4.163)

\(n-1\) 个临界股价 \(\overline{\mathbf{X}}_k^{(n)}, 1 \le k < n\)，求解

\( K - X(T_k^{(n)}) = P_{n-k}(X(T_k^{(n)}), T_k^{(n)}, \overline{\mathbf{T}}) \quad (4.164) \)

根据 Skipper/Buchen 公式 (4.52)，我们可以写成

\( P_n(X(T_0), T_0, \overline{\mathbf{T}}) = \sum_{i=1}^n K V_{i,n}^{(1)}(T_0) - V_{i,n}^{(2)}(T_0) \quad (4.165) \)

其中折现预期收益为

\( V_{\ell,n}^{(j)}(T_0) = B(T_0, \overline{T}) E[V_{\ell,n}^{(j)}(T_k^{(n)})] \quad j=1,2 \quad (4.166) \)

\( V_{\ell,n}^{(j)}(T_k^{(n)}) \) 的 Skipper/Buchen 输入为（使用 (4.51) 的记法）：

- \( S \) 是一个 \( i \times i \) 对角矩阵，当 \( \ell < i \) 时 \( S_{\ell,\ell} = 1 \)，且 \( S_{i,i} = -1 \)。
- \( A \) 是一个 \( i \times i \) 单位矩阵。
- \( a \) 是一个 \( i \) 维向量，当 \( \ell < n \) 时 \( a_\ell = \overline{\mathbf{X}}_\ell^{(n)} \)，当 \( \ell = n \) 时 \( a_\ell = K \)（即仅当 \( i=n \) 时 a 才包含 \( K \)）。
- \( \alpha \) 是一个 \( i \) 维向量，当 \( j=1 \) 时恒等于零。当 \( j=2 \) 时，\( \alpha \) 的所有元素均为零，除了 \( \alpha_i = 1 \)。

\( P_n(X(T_0), T_0, \overline{\mathbf{T}}) \) 在私有成员函数中计算

```
double Pnformula(double S,
                 double maturity,
                 double strike,
                 const TermStructure& ts,
                 int n,
                 double today = 0.0);
```

类 `GeskeJohnsonAmericanPut` 在文件 `AnalyticalAmericanPut.cpp` 中。给定 \( n=1, 2, \dots, \Pi \) 的 \( P_n(X(T_0), T_0, \overline{\mathbf{T}}) \)，可以按照 Geske 和 Johnson (1984) 应用多项式 Richardson 外推法来近似连续提前行权极限。

令 \( \Delta t = (\overline{T} - T_0)/\Pi \) 为计算期权价格时潜在行权时间之间的最小步长。记

\( F(\xi_n \Delta t) = P_n(X(T_0), T_0, \overline{T}) \quad \text{with} \quad \xi_n = \frac{\pi}{n} \quad (4.167) \)

假设截断的泰勒级数关系

\( F(\xi_n \Delta t) = F(0) + \sum_{i=1}^{\pi-1} (\xi_n \Delta t)^i b_i + \mathcal{O}((\xi_n \Delta t)^\pi) \quad (4.168) \)

其中 \( F(0) \) 表示要近似的连续提前行权极限。舍去阶数为 \( \mathcal{O}((\xi_n \Delta t)^\pi) \) 的项后，这可以写成

