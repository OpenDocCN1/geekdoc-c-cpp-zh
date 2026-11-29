

| Engine | Description |
|---|---|
| default_random_engine | 一个具有广泛适用性和低成本的引擎的别名 |
| linear_congruential_engine<UI,a,c,m> | x<sub>i+1</sub> = (a*x<sub>i</sub> + c) mod m |
| mersenne_twister_engine<UI,w,n,m,r,a,u,d,s,t,l,b> | §iso.26.5.3.2 |
| subtract_with_carry_engine<UI,w,s,r> | x<sub>i+s</sub> = (x<sub>i</sub>) - m mod b，其中 b = m<sup>r</sup> - m<sup>s</sup> + 1 且 a = b - (b - 1)/m |

标准随机数引擎的 UI 参数必须是无符号整数类型。对于 linear_congruential_engine<UI,a,c,m>，如果模数 m 为 0，则使用 numeric_limits<result_type>::max()+1 的值。例如，这会输出数字首次重复的索引：

```
map<int,int> m;
linear_congruential_engine<unsigned int,17,5,0> linc_eng;
for (int i=0; i<1000000; ++i)
    if (i<++m[linc_eng()]()) cout << i << '\n';
```

我运气不错；参数不是太差，我没有得到重复值。尝试 <unsigned int,16,5,0> 并看看区别。除非你有真正的需求并且知道自己在做什么，否则请使用 default_random_engine。

随机数引擎适配器将随机数引擎作为参数，并生成具有不同随机性属性的新随机数引擎。

| Adaptor | Description |
|---|---|
| discard_block_engine<E,p,r> | E 是引擎；§iso.26.5.4.2 |
| independent_bits_engine<E,w,UI> | 在类型 UI 中生成 w 位；§iso.26.5.4.3 |
| shuffle_order_engine<E,k> | §iso.26.5.4.4 |

例如：

```
independent_bits_engine<default_random_engine,4,unsigned int> ibe;
for (int i=0; i<100; ++i)
    cout << ' ' << ibe() << ' ';
```

这将生成范围 [48:63) ('0'0'+0'+2^4-1)) 中的 100 个数字。

为有用的引擎定义了几个别名：

```
using minstd_rand0 = linear_congruential_engine<uint_fast32_t, 16807, 0, 2147483647>;
using minstd_rand = linear_congruential_engine<uint_fast32_t, 48271, 0, 2147483647>;
using mt19937 = mersenne_twister_engine<uint_fast32_t, 32,624,397,
    31,0x900B0bd,
    11,0xffffffff,
    7,0x9d2c5680,
    15,0xefc60000,
    18,1812433253>
```

```
using mt19937_64 = mersenne_twister_engine<uint_fast64_t, 64,312,156,
31,0xb5026f5aa96619e9,
29, 0x5555555555555555,
17, 0x71d67fffeda60000,
37, 0xfff7eee000000000,
43, 6364136223846793005>;
using ranlux24_base = subtract_with_carry_engine<uint_fast32_t, 24, 10, 24>;
using ranlux48_base = subtract_with_carry_engine<uint_fast64_t, 48, 5, 12>;
using ranlux24 = discard_block_engine<ranlux24_base, 223, 23>;
using ranlux48 = discard_block_engine<ranlux48_base, 389, 11>;
using knuth_b = shuffle_order_engine<minstd_rand0,256>;
```

## 40.7.2 随机设备

| random_device (§iso.26.5.6) |
| :--- |
| random_device rd (s); 字符串 s 标识随机数源；由实现定义；显式 |
| d=entropy() d 是 double 类型；对于伪随机数生成器，d==0.0 |

将 `s` 视为随机数源的名称，例如盖革计数器、Web 服务或包含真正随机源记录的文件/设备。熵定义为 $S(P_0, \dots, P_{n-1}) = -\sum_{i=0}^{n-1} P_i \log P_i$

对于具有 n 个状态且各自概率为 $P_0, \dots, P_{n-1}$ 的设备。熵是生成数字的随机性（即不可预测程度）的估计。与热力学相反，高熵对随机数是有益的，因为这意味着后续数字难以猜测。该公式反映了反复掷一个完美的 n 面骰子的结果。

`random_device` 旨在用于密码学应用，但在未先仔细研究其实现的情况下信任 `random_device` 的实现，违背了此类应用的所有规则。

## 40.7.3 分布

随机数分布是一个函数对象，当用随机数生成器参数调用时，它会生成其结果类型的一系列值：

| 随机数分布 D (§iso.26.5.6) (续) |
| :--- |
| D::result_type D 的元素类型 |
| D::param_type 构造 D 所需的参数集合的类型 |
| D d (); 默认构造函数 |
| D d (p); 从 param_type p 构造 |

| 随机数分布 D (续) (§iso.26.5.6) |
|---|
| d.reset() | 重置为默认状态 |
| p==d.param() | p 是 d 的 param_type 参数 |
| d.param(p) | 重置为由 param_type p 确定的状态 |
| x==d(g) | x 是由 d 在生成器 g 下生成的值 |
| x=d(g,p) | x 是由 d 在生成器 g 和参数 p 下生成的值 |
| x=d.min() | x 是 d 可以返回的最小值 |
| x=d.max() | x 是 d 可以返回的最大值 |
| d==d2 | d 和 d2 是否会生成相同的元素序列？ |
| d!=d2 | !(d==d2) |
| os<<d | 将 d 的状态写入 os，以便可以通过 >> 读回 |
| is>>d | 从 is 中读取之前由 << 写入的状态到 d |

在以下表格中，模板参数 R 表示数学公式中需要实数，默认为 double。i 表示需要整数，默认为 int。

| 分布 | 前提条件 | 默认值 | 结果 |
|---|---|---|---|
| uniform_int_distribution<IntType>(a,b) | a <= b | (a,max) | [a:b] |
| | P(i|a,b) = 1/(b-a + 1) | | |
| uniform_real_distribution<RealType>(a,b) | a <= b | (0.0,1.0) | [a:b) |
| | p(x|a,b) = 1/(b-a) | | |

前提条件字段指定分布参数的要求。例如：

```
uniform_int_distribution<int> uid1 (1,100); // OK
uniform_int_distribution<int> uid2 (100,1); // error: a>b
```

默认值字段指定默认参数。例如：

```
uniform_real_distribution<double> urd1 {}; // use a==0.0 and b==1.0
uniform_real_distribution<double> urd2 urd(10,20); // use a==10.0 and b==20.0
uniform_real_distribution<> urd3 {}; // use double and a==0.0 and b==1.0
```

结果字段指定结果的范围。例如：

```
uniform_int_distribution<> uid3 (0,5);
default_random_engine e;
for (int i=0; i<20; ++i)
    cout << uid3(e) << ' ';
```

uniform_int_distribution 的范围是闭区间，我们看到六个可能的值：

```
2 0 2 5 4 1 5 5 0 1 1 5 0 0 5 0 3 4 1 4
```

对于 uniform_real_distribution，与所有其他浮点结果分布一样，范围是半开区间。

伯努利分布反映了不同偏差程度的硬币抛掷序列：

| 分布 | 前提条件 | 默认值 | 结果 |
|---|---|---|---|
| bernoulli_distribution(p) | 0<=p<=1 P(b|p) = { p if b = true 1 - p if b = false } | (0.5) | {true,false} |
| binomial_distribution<(t,p) | 0 <= p <= 1 and 0 <= t P(i|t, p) = ( t i ) p^i(1 - p)^(t-i) | (1, 0.5) | [0:∞) |
| geometric_distribution<(p) | 0 < p < 1 P(i|p) = p(1 - p)^i | (0.5) | [0:∞) |
| negative_binomial_distribution<(k,p) | 0 < p < 1 and 0 < k P(i|k, p) = ( k + i - 1 i ) p^k(1 - p)^i | (1, 0.5) | [0:∞) |

泊松分布表达了在固定时间和/或空间间隔内发生给定数量事件的概率：

| 分布 | 前提条件 | 默认值 | 结果 |
|---|---|---|---|
| poisson_distribution<(m) | 0 < m P(i|μ) = e^-μ μ^i / i! | (1.0) | [0:∞) |
| exponential_distribution<R>(lambda) | 0 < lambda p(x|λ) = λe^-λx | (1.0) | [0:∞) |
| gamma_distribution<R, R>(alpha, beta) | 0 < alpha and 0 < beta p(x|α, β) = e^-x/β / (β^α Γ(α)) * x^(α-1) | (1.0,1.0) | [0:∞) |
| weibull_distribution<R>(a, b) | 0 < a and 0 < b p(x|a, b) = a/b (x/b)^(a-1) exp(-(x/b)^a) | (1.0,1.0) | [0:∞) |
| extreme_value_distribution<R>(a, b) | 0 < b p(x|a, b) = 1/b exp((a-x)/b - exp((a-x)/b)) | (0.0,1.0) | R |

正态分布将实值映射为实值。最简单的是著名的“钟形曲线”，它在峰值（均值）周围对称分布值，元素与均值的距离由标准差参数控制：

## 正态分布 (§26.5.8.5)

| 分布 | 前提条件 | 默认值 | 结果 |
|---|---|---|---|
| normal_distribution<RealType>(m,s) | 0 < s | (0.0,1.0) | R |
| p(x|m, σ) = 1/(σ√2π) exp(-(x - μ)² / 2σ²) | | | |
| lognormal_distribution<RealType>(m,s) | 0 < s | (0.0,1.0) | >0 |
| p(x|m, s) = 1/(sx√2π) exp(-(ln x - m)² / 2s²) | | | |
| chi_squared_distribution<RealType>(n) | 0 < n | (1) | >0 |
| p(x|n) = x^((n/2)-1) e^(-x/2) / (Γ(n/2)2^(n/2)) | | | |
| cauchy_distribution<RealType>(a,b) | 0 < b | (0.0,1.0) | R |
| p(x|a, b) = (πb (1 + ((x - a) / b)²))^-1 | | | |
| fisher_f_distribution<RealType>(m,n) | 0 < m and 0 < n | (1,1) | >=0 |
| p(x|m, n) = Γ((m+n)/2) / (Γ(m/2)Γ(n/2)) * (m/n)^(m/2) * x^((m/2)-1) * (1 + mx/n)^(-(m+n)/2) | | | |
| student_t_distribution<RealType>(n) | 0 < n | (1) | R |
| p(x|n) = 1/(√(nπ)) * Γ((n+1)/2) / Γ(n/2) * (1 + x²/n)^(-(n+1)/2) | | | |

要了解这些分布，请查看各种参数的图形表示。此类表示易于生成，并且在 Web 上更容易找到。

采样分布根据其概率密度函数 P 将整数映射到特定范围：

## 采样分布 (§26.5.8.6) (continues)

| 分布 | 前提条件 | 默认值 | 结果 |
|---|---|---|---|
| discrete_distribution<RealType>(b,e) | 0<b[i] | 无 | [0:e-b) |
| P(i|p0 ... pn-1) = pi | | | |
| 序列 [b:e) 提供权重 wi，使得 pi = wi/S 且 0 < S = w0 + ... + w(e-1)，其中 n = e-b | | | |

