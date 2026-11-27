

```
```cpp
template<class RealType = double>
class chi_squared_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
// constructor and reset functions
explicit chi_squared_distribution(RealType n = 1);
explicit chi_squared_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
RealType n() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```
```

explicit chi_squared_distribution(RealType n = 1);

- 2 要求：0 < n.
- 3 效果：构造一个 chi_squared_distribution 对象；n 对应于分布的参数。

RealType n() const;

- 4 返回：返回构造对象时使用的 n 参数的值。

## 26.6.8.5.4 类模板 cauchy_distribution [rand.dist.norm.cauchy]

1 cauchy_distribution 随机数分布生成的随机数 x 服从以下概率密度函数分布

![](img/522edbc4a3e0e1dac4095c36c8743371_1098_0.png)

```
```cpp
template<class RealType = double>
class cauchy_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
// constructor and reset functions
explicit cauchy_distribution(RealType a = 0.0, RealType b = 1.0);
explicit cauchy_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
RealType a() const;
RealType b() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```
```

explicit cauchy_distribution(RealType a = 0.0, RealType b = 1.0);

- 2 要求：0 < b.
- 3 效果：构造一个 cauchy_distribution 对象；a 和 b 分别对应分布的相应参数。

RealType a() const;

- 4 返回：返回构造对象时使用的 a 参数的值。

RealType b() const;

- 5 返回：返回构造对象时使用的 b 参数的值。

## 26.6.8.5.5 类模板 fisher_f_distribution [rand.dist.norm.f]

1 fisher_f_distribution 随机数分布生成的随机数 x >= 0 服从以下概率密度函数分布

p(x | m, n) = \frac{\Gamma((m+n)/2)}{\Gamma(m/2) \Gamma(n/2)} \cdot (\frac{m}{n})^{m/2} \cdot x^{(m/2)-1} \cdot (1 + \frac{mx}{n})^{-(m+n)/2} .

```
```cpp
template<class RealType = double>
class fisher_f_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
// constructor and reset functions
explicit fisher_f_distribution(RealType m = 1, RealType n = 1);
explicit fisher_f_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
RealType m() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```
```

explicit fisher_f_distribution(RealType m = 1, RealType n = 1);

- 要求：0 < m 和 0 < n.
- 效果：构造一个 fisher_f_distribution 对象；m 和 n 分别对应分布的相应参数。

RealType m() const;

- 返回：返回构造对象时使用的 m 参数的值。

RealType n() const;

- 返回：返回构造对象时使用的 n 参数的值。

## 26.6.8.5.6 类模板 student_t_distribution [rand.dist.norm.t]

1 student_t_distribution 随机数分布生成的随机数 x 服从以下概率密度函数分布

p(x | n) = \frac{1}{\sqrt{n\pi}} \cdot \frac{\Gamma((n+1)/2)}{\Gamma(n/2)} \cdot \left(1 + \frac{x^2}{n}\right)^{-(n+1)/2} .

```
```cpp
template<class RealType = double>
class student_t_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
// constructor and reset functions
explicit student_t_distribution(RealType n = 1);
explicit student_t_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
RealType n() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```
```

explicit student_t_distribution(RealType n = 1);

- 要求：0 < n.
- 效果：构造一个 student_t_distribution 对象；n 对应于分布的参数。

RealType n() const;

- 返回：返回构造对象时使用的 n 参数的值。

## 26.6.8.6 采样分布

### 26.6.8.6.1 类模板 discrete_distribution

discrete_distribution 随机数分布生成随机整数 i，0 <= i < n，服从离散概率函数

P(i|p0,...,pn-1) = pi 。

除非另有说明，否则分布参数计算如下：pk = wk/S，其中 k = 0, ..., n-1，在此处，值 wk（通常称为 *权重*）应为非负、非 NaN 和非无穷。此外，应满足以下关系：0 <= S = w0 + ... + wn-1。

```
```cpp
template<class IntType = int>
class discrete_distribution {
public:
// types
using result_type = IntType;
using param_type = unspecified;
// constructor and reset functions
discrete_distribution();
template<class InputIterator>
discrete_distribution(InputIterator firstW, InputIterator lastW);
discrete_distribution(initializer_list<double> wl);
template<class UnaryOperation>
discrete_distribution(size_t nw, double xmin, double xmax, UnaryOperation fw);
explicit discrete_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
vector<double> probabilities() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```
```

discrete_distribution();

- 效果：构造一个 n = 1 且 p0 = 1 的 discrete_distribution 对象。[ 注：此类对象将始终返回值 0。— 结束注 ]

template<class InputIterator>
discrete_distribution(InputIterator firstW, InputIterator lastW);

- 要求：InputIterator 应满足输入迭代器的要求（24.2.3）。此外，iterator_traits<InputIterator>::value_type 应表示可转换为 double 的类型。如果 firstW == lastW，则令 n = 1 和 w_0 = 1。否则，[firstW,lastW) 应形成长度 n > 0 的序列 w。效果：构造一个 discrete_distribution 对象，其概率由上述公式给出。

discrete_distribution(initializer_list<double> wl);

- 效果：与 discrete_distribution(wl.begin(), wl.end()) 相同。

template<class UnaryOperation>
discrete_distribution(size_t nw, double xmin, double xmax, UnaryOperation fw);

- 要求：类型 UnaryOperation 的每个实例应为函数对象（20.14），其返回类型应可转换为 double。此外，double 应可转换为 UnaryOperation 唯一参数的类型。如果 nw = 0，则令 n = 1，否则令 n = nw。应满足关系 0 <= delta = (xmax - xmin)/n。效果：构造一个 discrete_distribution 对象，其概率由上述公式给出，并使用以下值：如果 nw = 0，则令 w_0 = 1。否则，令 w_k = fw(xmin + k * delta + delta/2)，其中 k = 0,...,n-1。复杂度：fw 的调用次数不应超过 n。

vector<double> probabilities() const;

- 返回：返回一个 vector<double>，其 size 成员返回 n，其 operator[] 成员在使用参数 k 调用时返回 p_k，其中 k = 0,...,n-1。

### 26.6.8.6.2 类模板 piecewise_constant_distribution [rand.dist.samp.pconst]

piecewise_constant_distribution 随机数分布生成随机数 x，b_0 <= x < b_n，在每个子区间 [b_i, b_{i+1}) 上均匀分布，服从概率密度函数

p(x|b_0,...,b_n, \rho_0,...,\rho_{n-1}) = \rho_i，其中 b_i <= x < b_{i+1}。

n + 1 个分布参数 b_i（也称为此分布的区间边界）应满足关系 b_i < b_{i+1}，其中 i = 0,...,n-1。除非另有说明，其余 n 个分布参数计算如下：

\rho_k = \frac{w_k}{S \cdot (b_{k+1} - b_k)} \text{ for } k=0,...,n-1，

在此处，值 w_k（通常称为 *权重*）应为非负、非 NaN 和非无穷。此外，应满足以下关系：0 < S = w_0 + ... + w_{n-1}。

```
```cpp
template<class RealType = double>
class piecewise_constant_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
// constructor and reset functions
piecewise_constant_distribution();
template<class InputIteratorB, class InputIteratorW>
piecewise_constant_distribution(InputIteratorB firstB, InputIteratorB lastB,
InputIteratorB firstw);
template<class UnaryOperation>
piecewise_constant_distribution(initializer_list<RealType> bl, UnaryOperation fw);
```
```

