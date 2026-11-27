

```cpp
template<class RealType = double>
class uniform_real_distribution {
public:
  // types
  using result_type = RealType;
  using param_type = unspecified;

  // constructors and reset functions
  explicit uniform_real_distribution(RealType a = 0.0, RealType b = 1.0);
  explicit uniform_real_distribution(const param_type& parm);
  void reset();

  // generating functions
  template<class URBG>
  result_type operator()(URBG& g);
  template<class URBG>
  result_type operator()(URBG& g, const param_type& parm);

  // property functions
  result_type a() const;
  result_type b() const;
  param_type param() const;
  void param(const param_type& parm);
  result_type min() const;
  result_type max() const;
};
```

- explicit uniform_real_distribution(RealType a = 0.0, RealType b = 1.0);
- 2 要求：a <= b 且 b - a <= numeric_limits<RealType>::max()。
- 3 效果：构造一个 uniform_real_distribution 对象；a 和 b 分别对应分布的相应参数。
- result_type a() const;
- 4 返回：构造对象时使用的 a 参数的值。
- result_type b() const;
- 5 返回：构造对象时使用的 b 参数的值。

## 26.6.8.3 伯努利分布

### 26.6.8.3.1 类 bernoulli_distribution

1 bernoulli_distribution 随机数分布生成按照离散概率函数分布的 bool 值 b

P(b|p) = { p if b = true; 1-p if b = false }

```cpp
class bernoulli_distribution {
public:
  // types
  using result_type = bool;
  using param_type = unspecified;

  // constructors and reset functions
  explicit bernoulli_distribution(double p = 0.5);
  explicit bernoulli_distribution(const param_type& parm);
  void reset();

  // generating functions
  template<class URBG>
  result_type operator()(URBG& g);
  template<class URBG>
  result_type operator()(URBG& g, const param_type& parm);

  // property functions
  double p() const;
  param_type param() const;
  void param(const param_type& parm);
  result_type min() const;
  result_type max() const;
};
```

- explicit bernoulli_distribution(double p = 0.5);
- 2 要求：0 ≤ p ≤ 1。
- 3 效果：构造一个 bernoulli_distribution 对象；p 对应分布的参数。

- double p() const;
- 4 返回：构造对象时使用的 p 参数的值。

### 26.6.8.3.2 类模板 binomial_distribution [rand.dist.bern.bin]

1 binomial_distribution 随机数分布生成按照离散概率函数分布的整数值 i ≥ 0

P(i|t,p) = \binom{t}{i} \cdot p^i \cdot (1-p)^{t-i}

```cpp
template<class IntType = int>
class binomial_distribution {
public:
// types
using result_type = IntType;
using param_type = unspecified;

// constructors and reset functions
explicit binomial_distribution(IntType t = 1, double p = 0.5);
explicit binomial_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
IntType t() const;
double p() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

- explicit binomial_distribution(IntType t = 1, double p = 0.5);
- 2. 要求：0 <= p <= 1 且 0 <= t。
- 3. 效果：构造一个 binomial_distribution 对象；t 和 p 分别对应分布的相应参数。
- IntType t() const;
- 4. 返回：构造对象时使用的 t 参数的值。
- double p() const;
- 5. 返回：构造对象时使用的 p 参数的值。

### 26.6.8.3.3 类模板 geometric_distribution [rand.dist.bern.geo]

1 geometric_distribution 随机数分布生成按照离散概率函数分布的整数值 i >= 0

P(i|p) = p \cdot (1-p)^i.

```cpp
template<class IntType = int>
class geometric_distribution {
public:
// types
using result_type = IntType;
using param_type = unspecified;
// constructors and reset functions
explicit geometric_distribution(double p = 0.5);
explicit geometric_distribution(const param_type& parm);
void reset();
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
// property functions
double p() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

- explicit geometric_distribution(double p = 0.5);
- 2. 要求：0 < p < 1。
- 3. 效果：构造一个 geometric_distribution 对象；p 对应分布的参数。

- double p() const;
- 4 返回：构造对象时使用的 p 参数的值。

### 26.6.8.3.4 类模板 negative_binomial_distribution [rand.dist.bern.negbin]

1 negative_binomial_distribution 随机数分布生成按照离散概率函数分布的随机整数 \( i \ge 0 \)

\( P(i|k,p) = \binom{k+i-1}{i} \cdot p^k \cdot (1-p)^i \).

> [注意：这意味着当 p == 1 时 \( P(i|k,p) \) 未定义。—— 结束注]

```cpp
template<class IntType = int>
class negative_binomial_distribution {
public:
// types:
using result_type = IntType;
using param_type = unspecified;

// constructor and reset functions
explicit negative_binomial_distribution(IntType k = 1, double p = 0.5);
explicit negative_binomial_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
IntType k() const;
double p() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

- explicit negative_binomial_distribution(IntType k = 1, double p = 0.5);
- 2 要求：0 < p <= 1 且 0 < k。
- 3 效果：构造一个 negative_binomial_distribution 对象；k 和 p 分别对应分布的相应参数。

- IntType k() const;
- 4 返回：构造对象时使用的 k 参数的值。

- double p() const;
- 5 返回：构造对象时使用的 p 参数的值。

## 26.6.8.4 泊松分布

### 26.6.8.4.1 类模板 poisson_distribution

1 poisson_distribution 随机数分布生成按照离散概率函数分布的整数值 \( i \ge 0 \)

\( P(i|\mu) = \frac{e^{-\mu}\mu^i}{i!} \) .

分布参数 \( \mu \) 也称为该分布的均值。

```cpp
template<class IntType = int>
class poisson_distribution
{
public:
// types
using result_type = IntType;
using param_type = unspecified;

// constructors and reset functions
explicit poisson_distribution(double mean = 1.0);
explicit poisson_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
double mean() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const
};
```

- explicit poisson_distribution(double mean = 1.0);
- 2 要求：0 < mean。
- 3 效果：构造一个 poisson_distribution 对象；mean 对应分布的参数。

- double mean() const;
- 4 返回：构造对象时使用的 mean 参数的值。

### 26.6.8.4.2 类模板 exponential_distribution

1 exponential_distribution 随机数分布生成按照概率密度函数分布的随机数 \( x > 0 \)

\( p(x|\lambda) = \lambda e^{-\lambda x} \) .

```cpp
template<class RealType = double>
class exponential_distribution {
public:
  // types
```

