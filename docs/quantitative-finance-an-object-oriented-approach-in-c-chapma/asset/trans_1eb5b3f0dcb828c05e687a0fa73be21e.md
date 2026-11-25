

```cpp
template <class price_process,
          class random_variable>
double
RandomShiftQMCMapping<price_process, random_variable, QR_generator>::
mapping(random_variable x)
{
  size_t i;
  double result = 0.0;
  QRgen.reset();
  for (i = 0; i < QRgen.number_of_points(); i++)
    result += mc_mapping(mapping(QRgen.random(x));
  return result / QRgen.number_of_points();
}
```

### 列表 7.26：将给定随机偏移映射为准随机蒙特卡洛估计

实现外层循环不需要新代码——这只是一个通用的蒙特卡洛算法，可以通过以下方式实例化：

```cpp
MCGeneric<Array<double,2>, double, RandomArray<ranlib::Uniform<double>,double>> randomQMC(QRfunc, unigen); (7.91)
```

其中 unigen 是具有成员函数 random() 的 RandomArray<ranlib::Uniform<double>,double>，该函数返回适当大小的 Array<double,2>& —— 与之前的 SobolArray 一样，约定是当蒙特卡洛模拟的每次抽取需要 j 维的 n 个独立点时，使用 (j x n) Array，例如 j 维随机过程的 n 个时间步。运行

```cpp
randomQMC.simulate(mcgathererQRan, 32); (7.92)
```

在 MCGatherer mcgathererQRan 上运行，然后由 mcgathererQRan.stddev() 返回蒙特卡洛估计量 mcgathererQRan.mean() 的合理有意义的标准差。

内层准随机模拟循环包含在仿函数 boost::function<double (Array<double,2>)> QRfunc (7.93) 中。

```cpp
QRfunc =
boost::bind(&RandomShiftQMCMapping<GeometricBrownianMotion,
                                      Array<double,2>, SobolArrayNormal>::mapping,
                                      &QR_mapping, _1);
```

我们需要模板类 RandomShiftQMCMapping<GeometricBrownianMotion, Array<double,2>, SobolArrayNormal> 的一个实例 QR mapping (7.94)。

该类模板的公共接口镜像 MCMapping（参见列表 7.5），它将随机偏移 v 的一个实现映射为折现预期收益的准随机估计。RandomShiftQMCMapping 的构造函数

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_278_0.png)

### 图 7.6：蒙特卡洛 Margrabe 期权价格估计的置信区间收敛，对数/对数尺度，准随机情况添加了趋势线。

（在列表 7.25 中给出）从表示收益、标的资产的价格过程、利率期限结构以及与模拟所依据的鞅测度相关的计价资产指数的对象中创建适当的 MCMapping。成员函数 mapping()（在列表 7.26 中给出）以及类似地 mappingArray()（用于多个收益）通过重载成员函数 random()，例如 SobolArrayNormal，计算给定准随机序列生成器偏移的准随机估计，例如

```cpp
Array<double,2>& SobolArrayNormal::random(Array<double,2>& shift)
```

列表 7.27 给出了在双因子 Black/Scholes 模型中使用随机化准随机蒙特卡洛对 Margrabe 期权进行定价的示例——这是列表 7.24 的“随机化”版本。完整的可运行代码在网站上的 QRMargrabeExample.cpp 中给出。该示例程序将伪随机蒙特卡洛（带有和不带有反向采样）与随机化准随机蒙特卡洛进行比较。图 7.6 绘制了三种情况下置信区间的收敛情况——请注意，准随机采样提高了收敛速度，而反向采样降低了初始误差水平，但收敛速率与“普通”蒙特卡洛的相同 O(N^-2) 速率。

随机化允许我们将控制变量与准随机采样相结合——这在网站上的 QRCVTest.cpp 文件中实现，用于算术平均值看涨期权的情况。请注意，使用基于模板的通用蒙特卡洛算法实现

```cpp
// Margrabe option price by randomised quasi-random Monte Carlo
// asset price process
GeometricBrownianMotion gbm(underlying);
// create MCPayoffList from std::libraries
std::vector<MCPayoff*> payoffPtrs; MCPayoff * M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff1 = M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff2 = M2_get_payoff();
MCPayoffList mcpayofflist;
mcpayofflist.push_back(payoff1);
mcpayofflist.push_back(payoff2);
// For nested construction of randomised QMC using random shift
MCPayoffList mcpayofflist2(mcpayofflist);
// * generator for array of uniform random numbers to shift each coordinate
// of the Sobol points *//
RandomArray<ranlib::Uniform<double>,double> ugen(ugen,2,N);
uniform<0,1> uniform;
cout << "randomised QR MC value,95% CI lower bound," ;
cout << " 95% CI upper bound,Difference in standard errors,CI width\n";
boost::math::normal normal;
double d = math::quantile(normal,0.955);
double Fprice = math::quantile(normal);
// loop to demonstrate convergence
while (n<=maxpaths) {
// Nested construction of randomised QMC using random shift
SobolArray<ranlib::sobol<uint,N/2>> sobol;
// MC random array of uniform random numbers to a shifted quasi-random
// simulation estimate of discounted payoffs */
RandomShiftQMCMapping<GeometricBrownianMotion,Array<double,2>,
    SobolArray<Normal>>
QR_mapping(sobol,mcpayofflist,gbm,t,numeraires_index);
// mapping function
boost::function<double (Array<double,2>)> QRfuncn =
    boost::bind(RandomShiftQMCMapping<GeometricBrownianMotion,
    Array<double,2>,
    SobolArray<ranlib::sobol<uint,N/2>>>::mapping,
    &QR_mapping,_1);
// generic Monte Carlo algorithm object
MCGeneric<Array<double,2>,double,
    RandomArray<ranlib::Uniform<double>,double> >
    mcgeneric(QRfuncn,uniform,gen);
mcgeneric.simulate(gen, 64);
cout << mcgeneric.mean() << "," ;
cout << mcgeneric.mean()-d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()+d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()-0.5*Fprice/mcgeneric.stddev() << "," ;
n += 2; }
```

### 列表 7.27：通过随机化准随机蒙特卡洛模拟对 Margrabe 期权进行定价

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_280_0.png)

### 图 7.7：带有和不带有控制变量（CV）的蒙特卡洛 Margrabe 期权价格估计的置信区间收敛，对数/对数尺度，准随机（QR）情况添加了趋势线。

（即 MCGeneric 和 MCGatherer），将控制变量与准随机采样相结合不需要新代码。图 7.7 比较了使用控制变量、准随机采样以及两者结合所实现的方差减少。三种情况中的路径数均经过归一化，以保持每种情况下收益函数的评估次数相同。最初，带有控制变量的伪随机蒙特卡洛比准随机蒙特卡洛更准确，即使后者也使用了控制变量。这是因为控制变量仅在随机化层面有效，而不是在内层准随机循环层面有效，且随机化仅使用有限数量的抽取（此处为 64）。然而，随着准随机采样提供更好的收敛性，其准确性最终会超过带有控制变量的伪随机采样。当结合准随机采样和控制变量时，控制变量对方差减少的贡献会随着准随机点数的增加而减少。可能会达到适得其反的程度，因为控制变量需要额外评估收益函数，因此在我们的归一化比较中，不带控制变量的准随机点数是带控制变量情况的两倍。

## Heath/Jarrow/Morton 模型

在连续时间中对利率期限结构的随机演化进行建模，最初基于“经济均衡”方法，始于 Vasicek (1977) 的开创性论文。在该模型中，连续复利利率服从正态分布，因此可能以正概率变为负值。随后，Cox、Ingersoll 和 Ross (1985) 的模型保证了非负利率。然而，在这两种情况下，初始利率期限结构都是模型的输出而非输入，这使得难以将模型与市场上当前观察到的期限结构相匹配，从而严重限制了模型的实际用途。Hull 和 White (1990) 扩展了 Vasicek 模型，通过校准时间依赖的漂移项，允许对当前期限结构进行精确拟合。在这些论文中，直接建模的量是连续复利短期利率。¹ 通过对连续复利短期利率假设不同的动态，许多作者提出了各种其他所谓的 *短利率模型*，包括 Brennan 和 Schwartz (1977)、Black 和 Karasinski (1991) 以及 Chan、Karolyi、Longstaff 和 Sanders (1992)。

超越短利率建模，Heath、Jarrow 和 Morton (1992) 开发了一个 *模型框架*，用于整个期限结构的随机演化，以所有期限的即期远期利率形式指定。² 在温和的技术条件下，可以证明所有无套利扩散式期限结构模型都是通用 Heath/Jarrow/Morton (HJM) 框架的特例。³ Vasicek (1977) 和 Hull 和 White (1990) 的模型可以被视为单因子高斯/马尔可夫 HJM 模型——“高斯”是因为这些模型中的连续复利利率形成正态（高斯）分布，单因子“马尔可夫”是因为期限结构动态在单个“因子”上是马尔可夫的。Cox、Ingersoll 和 Ross (1985) 的模型也是一个单因子马尔可夫 HJM 模型，具有非中心卡方分布的短利率。Brennan 和 Schwartz (1977)、Black 和 Karasinski 的不太易处理的短利率模型

- 1. 参见第 2 章定义 2.4。
- 2. 即根据第 2 章定义 2.9 对利率期限结构的表示。
- 3. HJM 方法可以扩展到无违约利率的跳跃扩散动态（参见例如 Chiarella 和 Nikitopoulos (2003)），以及可违约利率期限结构的建模（参见例如 Schönbucher (2003) 和 Chiarella、Schlögl 和 Nikitopoulos (2007)）。

