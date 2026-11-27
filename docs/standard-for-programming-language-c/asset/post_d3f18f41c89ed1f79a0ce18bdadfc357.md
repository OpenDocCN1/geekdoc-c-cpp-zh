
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
- 2 Requires: a <= b && b - a <= numeric_limits<RealType>::max().
- 3 Effects: Constructs a uniform_real_distribution object; a and b correspond to the respective parameters of the distribution.
- result_type a() const;
- 4 Returns: The value of the a parameter with which the object was constructed.
- result_type b() const;
- 5 Returns: The value of the b parameter with which the object was constructed.

## 26.6.8.3 Bernoulli distributions

### 26.6.8.3.1 Class bernoulli_distribution

1 A bernoulli_distribution random number distribution produces bool values b distributed according to the discrete probability function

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
- 2 Requires: 0 ≤ p ≤ 1.
- 3 Effects: Constructs a bernoulli_distribution object; p corresponds to the parameter of the distribution.

- double p() const;
- 4 Returns: The value of the p parameter with which the object was constructed.

### 26.6.8.3.2 Class template binomial_distribution [rand.dist.bern.bin]

1 A binomial_distribution random number distribution produces integer values i ≥ 0 distributed according to the discrete probability function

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
- 2. Requires: 0 <= p <= 1 and 0 <= t.
- 3. Effects: Constructs a binomial_distribution object; t and p correspond to the respective parameters of the distribution.
- IntType t() const;
- 4. Returns: The value of the t parameter with which the object was constructed.
- double p() const;
- 5. Returns: The value of the p parameter with which the object was constructed.

### 26.6.8.3.3 Class template geometric_distribution [rand.dist.bern.geo]

1 A geometric_distribution random number distribution produces integer values i >= 0 distributed according to the discrete probability function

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
- 2. Requires: 0 < p < 1.
- 3. Effects: Constructs a geometric_distribution object; p corresponds to the parameter of the distribution.

- double p() const;
- 4 Returns: The value of the p parameter with which the object was constructed.

### 26.6.8.3.4 Class template negative_binomial_distribution [rand.dist.bern.negbin]

1 A negative_binomial_distribution random number distribution produces random integers \( i \ge 0 \) distributed according to the discrete probability function

\( P(i|k,p) = \binom{k+i-1}{i} \cdot p^k \cdot (1-p)^i \).

> [Note: This implies that \( P(i|k,p) \) is undefined when p == 1. — end note]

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
- 2 Requires: 0 < p <= 1 and 0 < k.
- 3 Effects: Constructs a negative_binomial_distribution object; k and p correspond to the respective parameters of the distribution.

- IntType k() const;
- 4 Returns: The value of the k parameter with which the object was constructed.

- double p() const;
- 5 Returns: The value of the p parameter with which the object was constructed.

## 26.6.8.4 Poisson distributions

### 26.6.8.4.1 Class template poisson_distribution

1 A poisson_distribution random number distribution produces integer values \( i \ge 0 \) distributed according to the discrete probability function

\( P(i|\mu) = \frac{e^{-\mu}\mu^i}{i!} \) .

The distribution parameter \( \mu \) is also known as this distribution's mean .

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
- 2 Requires: 0 < mean.
- 3 Effects: Constructs a poisson_distribution object; mean corresponds to the parameter of the distribution.

- double mean() const;
- 4 Returns: The value of the mean parameter with which the object was constructed.

### 26.6.8.4.2 Class template exponential_distribution

1 An exponential_distribution random number distribution produces random numbers \( x > 0 \) distributed according to the probability density function

\( p(x|\lambda) = \lambda e^{-\lambda x} \) .

```cpp
template<class RealType = double>
class exponential_distribution {
public:
  // types
```
