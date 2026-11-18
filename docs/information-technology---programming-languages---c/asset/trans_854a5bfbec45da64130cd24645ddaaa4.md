

### 26.5.8.4.2 类模板 exponential_distribution

exponential_distribution 随机数分布生成 x > 0 的随机数，其分布遵循概率密度函数

$p(x|\lambda) = \lambda e^{-\lambda x}$

```
template<class RealType = double>
class exponential_distribution
{
public:
    // types
    typedef RealType result_type;
    typedef unspecified param_type;

    // constructors and reset functions
    explicit exponential_distribution(RealType lambda = 1.0);
    explicit exponential_distribution(const param_type& parm);
    void reset();

    // generating functions
    template<class URNG>
    result_type operator()(URNG& g);
    template<class URNG>
    result_type operator()(URNG& g, const param_type& parm);

    // property functions
    RealType lambda() const;
    param_type param() const;
    void param(const param_type& parm);
    result_type min() const;
    result_type max() const;
};
```

`explicit exponential_distribution(RealType lambda = 1.0);`

- 2. 要求：0 < lambda。

- 3. 效果：构造一个 exponential_distribution 对象；lambda 对应分布的参数。

`RealType lambda() const;`

- 4. 返回：用于构造该对象的 lambda 参数的值。

### 26.5.8.4.3 类模板 gamma_distribution

gamma_distribution 随机数分布生成 x > 0 的随机数，其分布遵循概率密度函数

$p(x|\alpha, \beta) = \frac{e^{-x/\beta}}{\beta^\alpha \cdot \Gamma(\alpha)} \cdot x^{\alpha-1}$

```
template<class RealType = double>
class gamma_distribution
{
public:
// types
typedef RealType result_type;
typedef unspecified param_type;
// constructors and reset functions
explicit gamma_distribution(RealType alpha = 1.0, RealType beta = 1.0);
explicit gamma_distribution(const param_type& parm);
void reset();
// generating functions
template<class URNG>
result_type operator()(URNG& g);
template<class URNG>
result_type operator()(URNG& g, const param_type& parm);
// property functions
RealType alpha() const;
RealType beta() const;
void param(const param_type& parm);
param_type param() const;
result_type min() const;
result_type max() const;
};
```

- 2. 要求：0 < alpha 且 0 < beta。

- 3. 效果：构造一个 gamma_distribution 对象；alpha 和 beta 对应分布的参数。

`RealType alpha() const;`

- 4. 返回：用于构造该对象的 alpha 参数的值。

`RealType beta() const;`

- 5. 返回：用于构造该对象的 beta 参数的值。

### 26.5.8.4.4 类模板 weibull_distribution [rand.dist.pois.weibull]

1 weibull_distribution 随机数分布生成 x >= 0 的随机数，其分布遵循概率密度函数

![](img/a3343ecd5e6f168b6932816f4f3e5709_961_0.png)

```
template<class RealType = double>
class weibull_distribution
{
public:
// types
typedef RealType result_type;
typedef unspecified param_type;
// constructor and reset functions
explicit weibull_distribution(RealType a = 1.0, RealType b = 1.0);
explicit weibull_distribution(const param_type& parm);
void reset();
// generating functions
template<class URNG>
result_type operator()(URNG& g);
template<class URNG>
result_type operator()(URNG& g, const param_type& parm);
// property functions
RealType a() const;
RealType b() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

`explicit weibull_distribution(RealType a = 1.0, RealType b = 1.0);`

- 2. 要求：0 < a 且 0 < b。

- 3. 效果：构造一个 weibull_distribution 对象；a 和 b 分别对应分布的各自参数。

`RealType a() const;`

- 4. 返回：用于构造该对象的 a 参数的值。

`RealType b() const;`

- 5. 返回：用于构造该对象的 b 参数的值。

### 26.5.8.4.5 类模板 extreme_value_distribution [rand.dist.pois.extreme]

1 extreme_value_distribution 随机数分布生成 x 的随机数，其分布遵循概率密度函数

$p(x|a, b) = \frac{1}{b} \cdot \exp \left( \frac{a-x}{b} - \exp \left( \frac{a-x}{b} \right) \right) .$

```
template<class RealType = double>
class extreme_value_distribution
{
public:
// types
typedef RealType result_type;
typedef unspecified param_type;
// constructor and reset functions
explicit extreme_value_distribution(RealType a = 0.0, RealType b = 1.0);
explicit extreme_value_distribution(const param_type& parm);
void reset();
// generating functions
template<class URNG>
result_type operator()(URNG& g);
template<class URNG>
result_type operator()(URNG& g, const param_type& parm);
// property functions
RealType a() const;
RealType b() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

279) 与此概率密度函数对应的分布也称为（可能经过变量变换后）Gumbel Type I、log-Weibull 或 Fisher-Tippett Type I 分布。

`explicit extreme_value_distribution(RealType a = 0.0, RealType b = 1.0);`

- 2. 要求：0 < b。

- 3. 效果：构造一个 extreme_value_distribution 对象；a 和 b 分别对应分布的各自参数。

`RealType a() const;`

- 4. 返回：用于构造该对象的 a 参数的值。

`RealType b() const;`

- 5. 返回：用于构造该对象的 b 参数的值。

## 26.5.8.5 正态分布 [rand.dist.norm]

### 26.5.8.5.1 类模板 normal_distribution [rand.dist.norm.normal]

1 normal_distribution 随机数分布生成 x 的随机数，其分布遵循概率密度函数

$p(x | \mu, \sigma) = \frac{1}{\sigma\sqrt{2\pi}} \cdot \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right).$

分布参数 \mu 和 \sigma 也称为该分布的均值和标准差。

```
template<class RealType = double>
class normal_distribution {
public:
// types
typedef RealType result_type;
typedef unspecified param_type;

// constructors and reset functions
explicit normal_distribution(RealType mean = 0.0, RealType stddev = 1.0);
explicit normal_distribution(const param_type& parm);
void reset();

// generating functions
template<class URNG>
result_type operator()(URNG& g);

template<class URNG>
result_type operator()(URNG& g, const param_type& parm);

// property functions
RealType mean() const;
RealType stddev() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

`explicit normal_distribution(RealType mean = 0.0, RealType stddev = 1.0);`

- 2. 要求：0 < stddev。

- 3. 效果：构造一个 normal_distribution 对象；mean 和 stddev 分别对应分布的各自参数。

`RealType mean() const;`

- 4. 返回：用于构造该对象的 mean 参数的值。

`RealType stddev() const;`

- 5. 返回：用于构造该对象的 stddev 参数的值。

### 26.5.8.5.2 类模板 lognormal_distribution [rand.dist.norm.lognormal]

1 lognormal_distribution 随机数分布生成 x > 0 的随机数，其分布遵循概率密度函数

![](img/a3343ecd5e6f168b6932816f4f3e5709_964_0.png)

```
template<class RealType = double>
class lognormal_distribution
{
public:
// types
typedef RealType result_type;
typedef unspecified param_type;

// constructor and reset functions
explicit lognormal_distribution(RealType m = 0.0, RealType s = 1.0);
explicit lognormal_distribution(const param_type& parm);
void reset();

// generating functions
template<class URNG>
result_type operator()(URNG& g);
```

