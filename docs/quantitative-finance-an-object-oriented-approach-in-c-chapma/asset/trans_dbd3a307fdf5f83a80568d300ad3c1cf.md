

```cpp
double GaussianHJM::ZCBOption(double T1, ///< Option expiry
double T2, ///< Maturity of the underlying bond
double K, ///< Exercise price
int sign ///< 1 if call (default), -1 if put
) const
{
    double vol = v->FwdBondVol(0.0,T1,T2);
    double B1 = initialTS()->operator()(T1);
    double B2 = initialTS()->operator()(T2);
    double h1 = (log(K/(K+B1)) * 0.5*vol * vol;
    return sign * ( (K+B1)*boost::math::cdf(N,sign*(h1-vol)));
}
```

### 清单 8.4: GaussianHJM::ZCBOption().

零息债券价格（如公式 8.39 所示），由远期债券波动率的积分给出。这由派生自抽象基类 DeterministicAssetVol（代表高斯/马尔可夫 HJM 波动率）的类在虚成员函数 FwdBondVol() 中实现。也就是说，派生自抽象基类 DeterministicAssetVol 的具体类（例如 ConstVol、ExponentialVol 或 PiecewiseConstVol）代表 HJM 瞬时远期利率波动率 \(\sigma(t, T)\)，并相应地实现 FwdBondVol() 以计算各自远期债券波动率的积分。通过将波动率积分的计算委托给波动率函数对象，高斯/马尔可夫 HJM 模型中的零息债券期权定价公式及所有其他封闭形式计算均独立于瞬时远期利率波动率的具体函数形式实现。第 4 章（特别是第 4.4.1 节）采用了类似的方法，现将其扩展以包含零息债券波动率 = \(\sigma^-(t, T)\)。

如第 8.3 节所述，高斯/马尔可夫 HJM 模型的一因子和两因子版本中的附息债券期权可以以（近似）封闭形式定价。这两种情况在成员函数 CBOption() 中实现，如果模型包含超过两个因子，则该函数会抛出 std::logic_error。假设债券面值为 $1，债券由期限结构 Array<double,1> tenor 定义（指定票息计息期），以及相关票息支付的 Array<double,1> coupon 定义（即计息期从 tenor(i) 到 tenor(i + 1)，票息 coupon(i) 在时间 tenor(i+1) 支付）。在一因子情况下，附息债券期权可表示为零息债券期权之和（如公式 8.46 所示），每个期权均通过调用 ZCBOption() 定价。在两因子情况下，CBOption() 实现了 Brigo 和 Mercurio (2001) 的方法，如公式 (8.47) 至 (8.55) 所示。如第 2 章所述，10 互换可用附息债券表示；因此，作为固定腿接收方（支付方）的固定对浮动利率互换期权（互换期权）可表示为

```cpp
double GaussianHJM::FXOption(double X0, /// Initial exchange rate.
 double T1, /// Option expiry.
 double K, /// Strike.
 const GaussianHJM model,
 const deterministicVolatility vol,
 int sign /// Call = 1, put = -1.
 )
{
 double B = initialTS->operator()(T1);
 double fB = model.initialTS->operator()(T1);
 double var = fvol.volProduct(0.0,T1,fvol);
 var += v->bondBondvolProduct(0.0,T1,T1,v->v);
 var += fmodel.v->bondBondvolProduct(0.0,T1,T1,v->fmodel.v);
 var += 2.0 * v->bondvolProduct(0.0,T1,T1,fvol);
 var -= 2.0 * fmodel.v->bondvolProduct(0.0,T1,T1,fvol);
 var += fmodel.v->volProduct(0.0,T1,T1,fmodel.fvol);
 double sd = sqrt(var);
 double h1 = (log(X0*B/K)+0.5*var) / sd;
 return sign * (X0*fB*boost::math::cdf(N,sign*h1)
 - K*B*boost::math::cdf(N,sign*(h1-sd)));
}
```

### 清单 8.5: GaussianHJM::FXOption().

作为按面值行权的附息债券看涨期权（看跌期权）。这在成员函数 `swaption()` 中实现，该函数调用 `CBOption()`。

一个 *caplet* 支付给定未来计息期 \([T, T+\delta]\) 内单利复利利率 \(r_a(T, T+\delta)\) 与给定行权水平 \(\kappa\) 之间的差额（若为正）。付款发生在时间 \(T+\delta\)，但金额在时间 \(T\) 已知。时间 \(T+\delta\) 的付款为

\(\delta \max(0, r_a(T, T+\delta) - \kappa)\)

通过第 2 章中的定义 2.3，这可以用零息债券价格表示为

\(\delta \max \left( 0, \frac{1}{\delta} \left( \frac{1}{B(T, T+\delta)} - 1 \right) - \kappa \right)\) (8.89)

贴现到时间 \(T\) 后，这变为

\(\max(0, 1 - B(T, T+\delta) - \delta \kappa B(T, T+\delta)) = (1+\delta\kappa) \max \left( 0, \frac{1}{1+\delta\kappa} - B(T, T+\delta) \right)\)

因此，caplet 相当于 \((1+\delta\kappa)\) 个对在 \(T+\delta\) 到期、行权价为 \(1/(1+\delta\kappa)\) 的零息债券的看跌期权，期权在时间 \(T\) 到期。成员函数 `caplet()` 通过调用成员函数 `ZCOption()` 实现此功能。

第 8.4.1 节的外汇期权公式在成员函数 `FXOption()` 中实现。调用此成员函数的 `GaussianHJM` 实例 `*this` 被假设代表国内经济。如清单 8.5 所示，`FXOption()` 的参数包括一个代表国外经济的 `GaussianHJM` 实例的引用、一个代表汇率波动率的（派生自）`DeterministicAssetVol` 类实例的引用，以及汇率的初始值 $X(0)$。`FXoption()` 中的大部分代码用于计算远期汇率波动率的积分（收集在变量 `var` 中）。为了能够抽象化第 8.4.1 节定价公式中涉及的三个波动率函数（$\sigma_X(u)$、$\tilde{\sigma}_B(u, T)$、$\sigma_B(u, T)$）的具体形式，这些波动率函数之间乘积的积分由 `DeterministicAssetVol` 的虚成员函数计算。这些成员函数为

```
DeterministicAssetVol::volproduct()
DeterministicAssetVol::bondvolproduct()
DeterministicAssetVol::bondbondvolproduct()
```

这些版本是必要的，因为 `DeterministicAssetVol` 的实例可以直接（例如 $\sigma_X(u)$）或通过零息债券波动率（其本身也是一个积分）间接进入波动率积分的计算，即

$$\sigma_B(u, T) = -\sigma^*(u, T) = \int_u^T \sigma(u, s) ds$$

其中 `DeterministicAssetVol` 的实例表示 $\sigma(u, s)$，即瞬时远期利率的 HJM 波动率。因此，在清单 8.5 中，语句

```
fxvol.volproduct(0.0,T1,fxvol);
```

计算

$$\int_0^{T_1} \sigma_X^2(u) du$$

`DeterministicAssetVol::volproduct()` 的一般调用约定是（如果 `DeterministicAssetVol vol1` 表示波动率函数 $\sigma^{(1)}(u)$，而 vol2 表示波动率函数 $\sigma^{(2)}(u)$）：

```
vol1.volproduct(t, \(\Delta t\), vol2);
```

计算

$$\int_t^{t+\Delta t} \sigma^{(1)}(u)\sigma^{(2)}(u)du$$

如果 vol1 表示瞬时远期利率的 HJM 波动率，则有

$$\sigma_B^{(1)}(u, T) = -\int_u^T \sigma^{(1)}(u, s)ds$$

以及语句

```
vol1.bondvolproduct(t, \Delta t, t, vol2);
```

计算

$$\int_t^{t+\Delta t} \sigma_B^{(1)}(u, T)\sigma^{(2)}(u)du$$

如果此外 vol2 表示国外瞬时远期利率的 HJM 波动率，则语句

```
vol1.bondbondvolproduct(t, \Delta T, T_1, T_2, vol2);
```

计算

$$\int_t^{t+\Delta T} \sigma_B^{(1)}(u, T_1) \sigma_B^{(2)}(u, T_2) du$$

与实现 (8.92) 类似，实现 (8.93) 和 (8.94) 是一项非平凡的任务，因为它不仅取决于 vol1 的具体规范（例如 ConstVol、ExponentialVol 或 PiecewiseVol），还取决于 vol2（且两者可以混合搭配）。第 4 章的第 4.4.1 节讨论了如何在 volproduct() 的实现中，通过类 DeterministicVolMediator 处理不同具体类型的波动率函数对象之间的交互。DeterministicVolMediator 还处理 bondvolproduct() 和 bondbondproduct() 的此类交互。因此，当向库中添加派生自 DeterministicAssetVol 的新具体类时，必须将计算波动率积分的相应功能添加到 DeterministicVolMediator 中。诚然，这很繁琐，但仍远不如在需要的地方修改波动率积分计算那么繁琐——后者通过将波动率积分计算封装在抽象基类 DeterministicAssetVol 的三个成员函数中来避免。

同样，为了在由高斯/马尔可夫 HJM 模型给出的随机利率下，对具有确定性波动率和确定性股息收益率期限结构的资产（即 BlackScholesAsset）定价欧洲期权，GaussianHJM::option() 使用 DeterministicAssetVol 的三个成员函数计算远期资产价格波动率的积分。(8.92)、(8.93) 和 (8.94)。

GaussianHJM 还提供了成员函数 QuantoCaplet()，用于以固定汇率 X_0 转换为国内货币的外国 caplet 的付款定价。为了通过在付款时间 T + \delta 下的国内远期计量下计算期望来对适当修改的 caplet 付款 (8.89) 定价，请考虑

$$B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{1}{\delta} \left( \frac{1}{\tilde{B}(T, T + \delta)} - 1 \right) - \bar{\kappa} \right]^+ \right]
= B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{\tilde{B}(0, T)}{\tilde{B}(0, T + \delta)} \right] \right.
\left. \exp \left\{ \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta)) d\tilde{W}_{T+\delta}(u) \right. \right.
\left. \left. - \frac{1}{2} \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta))^2 du \right\} - (1 + \delta \bar{\kappa}) \right]^+$$

