

| 期限 | ATM | 25D RR | 25D BF | 10D RR | 10D BF |
|---|---|---|---|---|---|
| 1W | 10.8750 | -0.7500 | 0.3253 | -1.2500 | 0.5000 |
| 2W | 10.3750 | -0.6250 | 0.3207 | -1.0000 | 0.5100 |
| 3W | 10.2500 | -0.5000 | 0.3058 | -0.8750 | 0.6300 |
| 1M | 9.5750 | -0.4500 | 0.2750 | -0.7500 | 1.1250 |
| 2M | 9.3250 | -0.4500 | 0.3000 | -0.7500 | 1.2250 |
| 3M | 9.2250 | -0.6000 | 0.3250 | -0.7500 | 1.3250 |
| 4M | 9.0505 | -0.4950 | 0.3535 | -0.8910 | 1.4191 |
| 6M | 8.9500 | -0.4750 | 0.3750 | -0.7500 | 1.4250 |
| 9M | 8.9500 | -0.5250 | 0.3990 | -0.7750 | 1.6234 |
| 1Y | 8.7500 | -0.5250 | 0.4000 | -0.8000 | 1.6125 |
| 18M | 8.6505 | -0.5445 | 0.4091 | -0.9801 | 1.6463 |
| 2Y | 8.6500 | -0.5250 | 0.4047 | -0.8000 | 1.7189 |
| 5Y | 7.6000 | -0.5500 | 0.3535 | -1.0692 | 1.7675 |

表 6.1 2011年1月24日USD/EUR平值（ATM）隐含波动率，25%-delta（25D）和10%-delta（10D）风险逆转（RR）及蝶差（BF）。来源：Numerix CrossAsset XL.

水平。13 例如，25%-delta看涨期权的行权价由

```
\frac{X(t)\tilde{B}(t,T)}{B(t,T)} \exp \left\{ -\sigma_C \sqrt{T-t} \mathcal{N}^{-1}(0.25) + \frac{1}{2} \sigma_C^2 (T-t) \right\} (6.19)
```

而对于25%-delta看跌期权，

```
\frac{X(t)\tilde{B}(t,T)}{B(t,T)} \exp \left\{ -\sigma_P \sqrt{T-t} \mathcal{N}^{-1}(0.75) + \frac{1}{2} \sigma_P^2 (T-t) \right\} (6.20)
```

将一个月期限的市场数据输入GramCharlier-Asset: calibrate()，14 我们得到m = 4时的合理拟合，m = 6时的更好拟合，以及m = 8时的完美拟合，如表6.2所示。图6.1比较了由此得到的归一化（即零均值和单位方差）风险中性密度与标准正态密度；请注意隐含分布的偏度和更肥的尾部。

13 通过期权Delta来表征行权价，比绝对行权价或相对“价内程度”更具信息性，因为它主要由（以非线性方式）标的资产分布中介于远期价格与行权价之间的标准差数量决定。绝对行权价无法说明期权是价内还是价外；如果相对行权价基于标的资产的当前现货价格和行权价（与波动率无关），则毫无意义。

14 参见本书网站上的GEMpirical.cpp。

| 行权价 | 隐含波动率 | Black/Scholes价格 | 拟合Gram/Charlier价格 m=4 | m=6 | m=8 |
|---|---|---|---|---|---|
| 1.44751 | 0.10075 | 0.0345393 | 0.0345391 | 0.0345243 | 0.0345393 |
| 1.47556 | 0.09575 | 0.0162668 | 0.0162429 | 0.0162719 | 0.0162668 |
| 1.50405 | 0.09625 | 0.0060296 | 0.0060350 | 0.0060288 | 0.0060296 |
| 1.41705 | 0.11075 | 0.0607606 | 0.0608989 | 0.0607624 | 0.0607606 |
| 1.53369 | 0.10325 | 0.0020562 | 0.0020558 | 0.0020563 | 0.0020562 |
| Sigma | | | 0.0296962 | 0.0295336 | 0.0295042 |
| Skewness | | | -0.221359 | -0.143105 | -0.101406 |
| Excess kurtosis | | | 1.65674 | 1.50254 | 1.45571 |
| c5 | | | N/A | 0.00475034 | 0.0106612 |
| c6 | | | N/A | 4.49E-05 | 0.000152405 |
| c7 | | | N/A | N/A | 0.000682596 |
| c8 | | | N/A | N/A | 0.000114547 |

表 6.2 对2011年1月24日一个月期限USD/EUR期权数据的拟合。

## 6.2 构建隐含波动率曲面

鉴于Breeden和Litzenberger（1978）关系（6.4），插值标准欧洲期权15价格无套利的充分条件是相对于行权价的二阶导数存在且为正。这里，让我们考虑Kahalé（2004）提出的方法，该方法满足此条件。假设对于固定期限，给定行权价 \(k_i, 0 < i \le n\) 的看涨期权市场价格。通过以下方式将这些期权价格作为行权价 \(k\) 在每个区间 \([k_i, k_{i+1}]\) 上的函数进行插值：

```
\(\psi_i(k) = f_+ N(d_+^{(i)}) - k N(d_-^{(i)}) + a_i k + b_i \quad (6.21)\)
\(d_+^{(i)} = \frac{\ln \frac{k}{k_i} + \frac{1}{2} \sigma_i^2}{\sigma_i} \quad d_-^{(i)} = d_+^{(i)} - \sigma_i\)
```

其中 \(\psi_i(k)\) 被视为期权的“远期”价格，即如果期权到期日为 \(T\) 且当前时间为 \(t\)，则期权价格 \(C(k)\) 由以下给出

```
\(C(k) = B(t, T) \psi_i(k) \quad \text{for } k \in [k_i, k_{i+1}] \quad (6.22)\)
```

与 \(B(t, T)\) 为时间 \(t\) 时到期于时间 \(T\) 的零息债券价格。允许对低于 \(k_1\) 和高于 \(k_n\) 的行权价进行外推，设置 \(k_0 = 0\) 和 \(k_{n+1} = \infty\)，尽管在这些行权价上我们只能考虑（6.21）的极限表达式，因此（6.22）变为

```
\(C(k) = B(t, T) \psi_i(k) \quad \text{for } k \in [k_i, k_{i+1}] - \{0, \infty\} \quad (6.23)\)
```

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_212_0.png)

图 6.1 对2011年1月24日一个月期限USD/EUR期权数据拟合的归一化隐含风险中性分布（实线），与标准正态分布（虚线）相比。

因此，需要对所有 \( 0 \le i \le n \) 确定（6.21）的系数 \( f_i, \sigma_i, a_i, b_i \)（\( 4n + 4 \) 个变量）。

首先，我们有四个极限条件（素号表示相对于行权价 \( k \) 的求导），

```
\lim_{k \to 0} C(k) = X(t) \Rightarrow f_0 + b_0 = \frac{X(t)}{B(t,T)} \quad (6.24)
\lim_{k \to 0} C'(k) = -B(t,T) \Rightarrow a_0 = 0 \quad (6.25)
\lim_{k \to \infty} C(k) = 0 \Rightarrow b_n = 0 \quad (6.26)
\lim_{k \to \infty} C'(k) = 0 \Rightarrow a_n = 0 \quad (6.27)
```

其次，系数必须选择以拟合行权价 \( k_i, 1 \le i \le n \) 处的观察到的期权价格 \(\overline{C}_i\)。这产生了 \( 2n \) 个方程

```
\psi_i(k_i) = \overline{C}_i \quad \forall 1 \le i \le n \quad (6.28)
\psi_i(k_{i+1}) = \overline{C}_{i+1} \quad \forall 0 \le i < n \quad (6.29)
```

第三，通过以下 \( 2n \) 个方程强制执行相对于行权价的连续一阶和二阶导数，

```
\psi'_i(k_{i+1}) - \psi'_{i+1}(k_{i+1}) = 0 \quad \forall 0 \le i < n \quad (6.30)
\psi''_i(k_{i+1}) - \psi''_{i+1}(k_{i+1}) = 0 \quad \forall 0 \le i < n \quad (6.31)
```

请注意，由于 \(\psi_i\) 相对于行权价的二阶导数与Black/Scholes公式相同，无套利的充分条件 \(C''(k) > 0\) 由构造满足。

使用极限条件（6.24）-（6.27）消除变量 \(a_0, b_0, a_n, b_n\) 后，我们得到一个 \(4n\) 维参数向量

\(\theta = (f_0, \sigma_0, f_1, \sigma_1, a_1, b_1, \dots, f_{n-1}, \sigma_{n-1}, a_{n-1}, b_{n-1}, f_n, \sigma_n)\)

这些参数的值可以通过求解方程组（6.28）-（6.31）来确定，例如使用第2.5.2节讨论的Newton/Raphson算法。为了实现这一点，请注意

\(\psi'_i(k) = \frac{\partial \psi_i}{\partial k} = -\mathcal{N}(d_2^{(i)}) + a_i \quad (6.32)\)

\(\psi''_i(k) = \frac{\partial^2 \psi_i}{\partial k^2} = \phi(d_2^{(i)}) \sigma_i^{-1} k^{-1} \quad (6.33)\)

此外，对于雅可比矩阵，我们需要 \(\psi_i, \psi'_i\) 和 \(\psi''_i\) 相对于系数 \(\sigma_i, a_i\) 和 \(b_i\) 的偏导数。对于 \(1 \le i \le n\)，有

\(\frac{\partial \psi_i}{\partial f_i} = \mathcal{N}(d_1^{(i)}) \quad \frac{\partial \psi'_i}{\partial f_i} = -\phi(d_1^{(i)}) \sigma_i^{-1} f_i^{-1}\)
\(\frac{\partial \psi''_i}{\partial f_i} = -\phi(d_1^{(i)}) \sigma_i^{-2} d_2^{(i)} f_i^{-1} k^{-1}\)

并且由于代换 \(b_0 = \frac{X(t)}{B(t, T)} - f_0\)，

\(\frac{\partial b_0}{\partial f_0} = \mathcal{N}(d_1^{(0)}) - 1\)

对于相对于 \(\sigma_i\) 的导数，对于 \(0 \le i \le n\)，有

\(\frac{\partial \psi_i}{\partial \sigma_i} = f_i \phi(d_1^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} + \frac{1}{2} \right) - k \phi(d_2^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} - \frac{1}{2} \right)\)
\(= f_i \phi(d_1^{(i)}) = k \phi(d_2^{(i)})\)
\(\frac{\partial \psi'_i}{\partial \sigma_i} = -\phi(d_2^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} - \frac{1}{2} \right)\)
\(\frac{\partial \psi''_i}{\partial \sigma_i} = -\phi(d_2^{(i)}) \sigma_i^{-2} k^{-1} + \phi(d_2^{(i)}) d_2^{(i)} \left( \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} + \frac{1}{2} \right)\)

对于相对于 \(a_i\) 和 \(b_i\) 的导数，对于 \(1 \le i < n\)，有

\(\frac{\partial \psi_i}{\partial a_i} = k \quad \frac{\partial \psi'_i}{\partial a_i} = 1 \quad \frac{\partial \psi''_i}{\partial a_i} = 0\)
\(\frac{\partial \psi_i}{\partial b_i} = 1 \quad \frac{\partial \psi'_i}{\partial b_i} = 0 \quad \frac{\partial \psi''_i}{\partial b_i} = 0\)

## 6.3 随机波动率

构建反映市场中观察到的Black/Scholes隐含波动率经验特征（即隐含

