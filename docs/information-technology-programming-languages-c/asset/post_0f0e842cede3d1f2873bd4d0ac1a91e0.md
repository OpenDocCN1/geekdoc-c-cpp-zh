
```cpp
using result_type = RealType;
using param_type = unspecified;

// constructors and reset functions
explicit exponential_distribution(RealType lambda = 1.0);
explicit exponential_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
RealType lambda() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

explicit exponential_distribution(RealType lambda = 1.0);
2 Requires: 0 < lambda.
3 Effects: Constructs an exponential_distribution object; lambda corresponds to the parameter of the distribution.
RealType lambda() const;
4 Returns: The value of the lambda parameter with which the object was constructed.

## 29.6.8.4.3 Class template gamma_distribution [rand.dist.pois.gamma]

1 A gamma_distribution random number distribution produces random numbers x > 0 distributed according to the probability density function

p(x | \alpha, \beta) = \frac{e^{-x/\beta}}{\beta^\alpha \cdot \Gamma(\alpha)} \cdot x^{\alpha-1}.

```cpp
template<class RealType = double>
class gamma_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;

// constructors and reset functions
explicit gamma_distribution(RealType alpha = 1.0, RealType beta = 1.0);
explicit gamma_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
RealType alpha() const;
RealType beta() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

explicit gamma_distribution(RealType alpha = 1.0, RealType beta = 1.0);
2   Requires: 0 < alpha and 0 < beta.
3   Effects: Constructs a gamma_distribution object; alpha and beta correspond to the parameters of the distribution.

RealType alpha() const;
4   Returns: The value of the alpha parameter with which the object was constructed.

RealType beta() const;
5   Returns: The value of the beta parameter with which the object was constructed.

## 29.6.8.4.4 Class template weibull_distribution [rand.dist.pois.weibull]

1 A weibull_distribution random number distribution produces random numbers x >= 0 distributed according to the probability density function

p(x|a,b) = \frac{a}{b} \cdot (\frac{x}{b})^{a-1} \cdot \exp \left( - (\frac{x}{b})^a \right) .

```cpp
template<class RealType = double>
class weibull_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;

// constructor and reset functions
explicit weibull_distribution(RealType a = 1.0, RealType b = 1.0);
explicit weibull_distribution(const param_type& parm);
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

explicit weibull_distribution(RealType a = 1.0, RealType b = 1.0);
2 Requires: 0 < a and 0 < b.
3 Effects: Constructs a weibull_distribution object; a and b correspond to the respective parameters of the distribution.
RealType a() const;
4 Returns: The value of the a parameter with which the object was constructed.
RealType b() const;
5 Returns: The value of the b parameter with which the object was constructed.

## 29.6.8.4.5 Class template extreme_value_distribution [rand.dist.pois.extreme]

1 An extreme_value_distribution random number distribution produces random numbers x distributed according to the probability density function:274)

p(x|a, b) = \frac{1}{b} \cdot \exp \left( \frac{a - x}{b} - \exp \left( \frac{a - x}{b} \right) \right) .

```cpp
template<class RealType = double>
class extreme_value_distribution {
public:
  // types
  using result_type = RealType;
  using param_type = unspecified;

  // constructor and reset functions
  explicit extreme_value_distribution(RealType a = 0.0, RealType b = 1.0);
  explicit extreme_value_distribution(const param_type& parm);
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

explicit extreme_value_distribution(RealType a = 0.0, RealType b = 1.0);
2 Requires: 0 < b.
3 Effects: Constructs an extreme_value_distribution object; a and b correspond to the respective parameters of the distribution.

274) The distribution corresponding to this probability density function is also known (with a possible change of variable) as the Gumbel Type I, the log-Weibull, or the Fisher-Tippett Type I distribution.

RealType a() const;

4 Returns: The value of the a parameter with which the object was constructed.

RealType b() const;

5 Returns: The value of the b parameter with which the object was constructed.

## 29.6.8.5 Normal distributions

### 29.6.8.5.1 Class template normal_distribution

A normal_distribution random number distribution produces random numbers x distributed according to the probability density function

$p(x|\mu, \sigma) = \frac{1}{\sigma\sqrt{2\pi}} \cdot \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$.

The distribution parameters \(\mu\) and \(\sigma\) are also known as this distribution's mean and standard deviation .

```cpp
template<class RealType = double>
class normal_distribution {
public:
  // types
  using result_type = RealType;
  using param_type = unspecified;

  // constructors and reset functions
  explicit normal_distribution(RealType mean = 0.0, RealType stddev = 1.0);
  void reset();

  // generating functions
  template<class URBG>
  result_type operator()(URBG& g);
  template<class URBG>
  result_type operator()(URBG& g, const param_type& parm);

  // property functions
  RealType mean() const;
  RealType stddev() const;
  param_type param() const;
  void param(const param_type& parm);
  result_type min() const;
  result_type max() const;
};
```

explicit normal_distribution(RealType mean = 0.0, RealType stddev = 1.0);

2 Requires: 0 < stddev.

3 Effects: Constructs a normal_distribution object; mean and stddev correspond to the respective parameters of the distribution.

RealType mean() const;

4 Returns: The value of the mean parameter with which the object was constructed.

RealType stddev() const;

5 Returns: The value of the stddev parameter with which the object was constructed.

### 29.6.8.5.2 Class template lognormal_distribution [rand.dist.norm.lognormal]

1 A lognormal_distribution random number distribution produces random numbers x > 0 distributed according to the probability density function

p(x|m, s) = \frac{1}{sx\sqrt{2\pi}} \cdot \exp\left(-\frac{(\ln x - m)^2}{2s^2}\right)

```cpp
template<class RealType = double>
class lognormal_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;

// constructor and reset functions
explicit lognormal_distribution(RealType m = 0.0, RealType s = 1.0);
explicit lognormal_distribution(const param_type& parm);
void reset();

// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);

// property functions
RealType m() const;
RealType s() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
```

explicit lognormal_distribution(RealType m = 0.0, RealType s = 1.0);

2 Requires: 0 < s.

3 Effects: Constructs a lognormal_distribution object; m and s correspond to the respective parameters of the distribution.

RealType m() const;

4 Returns: The value of the m parameter with which the object was constructed.

RealType s() const;

5 Returns: The value of the s parameter with which the object was constructed.

### 29.6.8.5.3 Class template chi_squared_distribution [rand.dist.norm.chisq]

1 A chi_squared_distribution random number distribution produces random numbers x > 0 distributed according to the probability density function

p(x|n) = \frac{x^{(n/2)-1} \cdot e^{-x/2}}{\Gamma(n/2) \cdot 2^{n/2}}
