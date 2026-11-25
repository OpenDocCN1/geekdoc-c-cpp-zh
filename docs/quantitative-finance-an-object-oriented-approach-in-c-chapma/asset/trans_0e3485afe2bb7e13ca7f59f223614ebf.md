

```cpp
// Calculate the implied volatility for a given price.
double BlackScholesAsset::
impliedVolatility(double price,double mat,double K,double r,
int sign) const
{
	/* Create function for Black/Scholes formula with only the
	volatility variable, all other inputs fixed. Volatility
	is represented as the integral over squared volatility
	over the life of the option. */
	boost::function<double> objective_function
	= boost::bind(&BlackScholesAsset::genericBlackScholes,
	this,(double)(zero+(+dividend)(mat))/(+dividend)(0.0)),
	(double)(K*exp(-mat*r)),_1,sign);
	// instantiate Roots class
	RootsBoost::function<double (double),double,double>
	rs(objective_function,price,0.3,0.2,1e-9);
	// Solve for volatility input
	double vol = rs.solve();
	// Return implied volatility as annualised volatility.
	return sqrt(vol/mat);
}
```

## 清单 6.1：计算 Black/Scholes 隐含波动率

关于未来的思考，模型校准是前瞻性的，而模型估计是回顾性的。

给定同一标的资产不同到期日的期权市场价格，通常会得到不同到期日的不同隐含波动率。通常，如果允许时间变化的确定性波动率，例如第 4 章定理 4.7 中所示，这仍可与 Black/Scholes 模型相协调。³ 这称为波动率期限结构。给定同一标的资产不同行权价的期权市场价格，通常也会得到不同的隐含波动率。由于虚值期权的隐含波动率通常高于平值期权，这称为波动率微笑。波动率微笑的期限结构构成了波动率曲面。然而，波动率微笑无法与 Black/Scholes 模型的假设相协调；微笑的存在是市场对模型错误的明确声明，⁴ 具体而言，是其假设标的资产遵循几何布朗运动，并且在每个时间跨度上服从对数正态分布。

大量研究致力于构建更好地反映市场上观察到的期权价格的模型，但至今尚未有任何模型达到能够与 Black/Scholes 相抗衡的主导地位和广泛接受度。在本章中，我们将考虑两种方法：隐含分布和随机波动率。

## 6.1 计算隐含分布

早期，Breeden 和 Litzenberger (1978) 指出，给定特定到期日连续行权价的期权价格，可以恢复到期时标的资产价值的风险中性概率分布：假设标的资产 X(T) 的风险中性概率密度为 f(x)，并考虑行权价为 K 的看跌期权的远期价格 P，

$P = E[(K - X(T))^+] = \int_{-\infty}^{K} (K - x)f(x)dx$ (6.2)

对 K 求导，可得

$\frac{\partial P}{\partial K} = (K - K)f(K) + \int_{-\infty}^{K} f(x)dx$ (6.3)

$\frac{\partial^2 P}{\partial K^2} = f(K)$ (6.4)

将模型拟合到隐含风险中性分布是确保与当前市场价格一致的最直接方法。在实践中，期权市场价格仅在少数行权价可得，因此有必要进行插值。这种插值可以在三个层面之一实现：期权价格、隐含波动率或隐含分布。乍看之下，在隐含波动率层面进行插值颇具吸引力，因为这抽象了进入期权价格的所有其他市场和合约变量，仅关注这些价格中包含的增量（即波动率）信息。然而，为了维持无套利而需要对隐含波动率的插值施加的条件并不直截了当。6 相比之下，任何插值的隐含概率密度，只要它是有效的密度，就天然是无套利的。

5 注意，考虑期权的远期价格消除了对预期收益进行贴现的需要。如果利率是确定性的，这意味着 f(x) 仍将对应于通常的即期风险中性概率度量。如果利率是随机的，f(x) 将对应于时间 T 的远期度量（参见第 9 章）。6 关于此问题的讨论，参见 Jackwerth (2004)。另外，欧洲看涨期权价格无套利插值的一种可能方法在下文 6.2 节中讨论。

表示拟合观察到的期权价格的隐含风险中性密度的一种特别易处理的方法是 Gram/Charlier Type A 级数展开。在适当假设下，一个模型，其中标的资产价值对数的风险中性密度由 Gram/Charlier Type A 级数展开给出，可以说与 Black/Scholes 模型一样易于处理：正如 Corrado (2007) 首次证明的那样，欧洲期权可以用完整的（未截断）级数展开解析定价；事实上，Skipper/Buchen 公式 (4.52) 用于在 Black/Scholes 环境下定价大类异型期权，也推广到多个资产在多个时间点的联合分布由 Gram/Charlier Type A 级数展开给出的情况。后一种情况超出了本文的范围，但有兴趣的读者可参阅 Schlögl (2013)。

在单一资产 X 和单一到期日 T 的情况下，令 x 为 X(T) 的标准化对数值，即：

```
x = \frac{\ln X(T) - E[\ln X(T)]}{\sqrt{\text{Var}[\ln X(T)]}} \quad (6.5)
```

并作如下假设

### 假设 6.1. 在固定时间 t 和固定到期日 T 下，资产价格 X(T) 的对数的标准化风险中性分布由 Gram/Charlier Type A 级数展开给出

```
f(x) = \sum_{j=0}^\infty c_j \text{He}_j(x) \phi(x) \quad (6.6)

c_r = \frac{1}{r!} \int_{-\infty}^\infty f(x) \text{He}_r(x) dx

\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}
```

即 \(\phi(x)\) 是标准正态密度函数。

Hermite 多项式 \(\text{He}_c(\cdot)\) 由以下恒等式定义

```
(-D)^c \phi(x) = \text{He}_c(x) \phi(x) \quad (6.7)
```

其中

```
D = \frac{d}{dx}
```

是微分算子。因此 \(\text{He}_0(x) = 1\) 且 \(\text{He}_1(x) = x\)，高阶多项式可通过递推关系生成

```
\text{He}_{n+1}(x) = x \text{He}_n(x) - n \text{He}_{n-1}(x) \quad (6.8)
```

无套利要求对 \(E[\ln X(T)]\) 施加 Corrado (2007) 所称的“显式鞅限制”，即：

### 提议 6.2. 在假设 6.1 下，资产价格 \(X(T)\) 的对数的风险中性期望值 \(\mu\) 必须满足

```
\mu = \ln \frac{X(t)}{B(t,T)} - \ln \sum_{j=0}^\infty c_j \sigma^j - \frac{1}{2} \sigma^2 \quad (6.9)
```

其中 \(X(t)\) 是当前资产价值，\(B(T,t)\) 是时间 t 下到期于 T 的零息债券的价值，\(\sigma\) 是 \(\ln X(T)\) 的标准差。

令 \(\sigma = \sqrt{\text{Var}[\ln X(T)]}\)，则可得⁸

### 提议 6.3. 在假设 6.1 下，时间 t 上资产 \(X(T)\) 到期日为 T 的看涨期权价格由以下给出

```
\(\begin{aligned} C &= B(T,t) \int_{-\infty}^{\infty} [e^{\sigma x + \mu} - K]^+ f(x) \, dx \\ &= X(t)N(d^*) - B(T,t)KN(d^* - \sigma) \\ &+ X(t) \left( \sum_{j=0}^{\infty} c_j \sigma^j \right)^{-1} \phi(d^*) \sum_{j=2}^{\infty} \sum_{i=1}^{j-1} c_i \sigma^i He_{j-1-i}(-d^* + \sigma) \end{aligned}\)
```

其中

```
\(d^* = \frac{\mu - \ln K + \sigma^2}{\sigma}\)
```

根据提议 6.3，可以使用固定到期日不同行权价的一组市场期权价格来校准标的资产价格的风险中性分布。使用 (6.10) 计算期权价格时，无穷级数在有限项后截断。众所周知，在这种情况下，由于 Gram/Charlier 级数 A 展开中的多项式项，需要对 (6.6) 中的展开系数 \(c_j\) 施加条件，以确保 \(f(x)\) 表示一个有效的概率密度且 \(f(x) \ge 0 \forall x\)。⁹ 对第四阶矩进行截断（这是文献中最常考虑的情况），Jondeau 和 Rockinger (2001) 描述了 \(c_3\) 和 \(c_4\) 的允许取值集合。基于他们的结果，可以在校准的优化中施加约束（通常涉及最小化市场价格与模型价格之间的某种平方距离），以始终产生有效密度。不幸的是，不清楚如何以实用的方式将他们的方法扩展到涉及更高阶矩的截断 Gram/Charlier 展开。然而，常见的无约束非线性优化算法可以调整，以确保校准的展开系数确实产生有效的概率密度。在此，我们通过将 Brent 的线搜索限制在 Powell 算法中的截断 Gram/Charlier 展开允许系数的凸集内来实现这一点。

始终有 \(c_0 = 1\)，并且我们将 \(f(x)\) 标准化为零期望和

