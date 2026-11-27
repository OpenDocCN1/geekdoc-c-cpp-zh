```
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
```

```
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
```

+   2 Requires: 0 < b.

+   3 Effects: Constructs a cauchy_distribution object; a and b correspond to the respective parameters of the distribution.

```
RealType a() const;
```

+   4 Returns: The value of the a parameter with which the object was constructed.

```
RealType b() const;
```

+   5 Returns: The value of the b parameter with which the object was constructed.

# 26.6.8.5.5 Class template fisher_f_distribution [rand.dist.norm.f]

+   1 A fisher_f_distribution random number distribution produces random numbers x >= 0 distributed according to the probability density function

p(x | m, n) = \frac{\Gamma((m+n)/2)}{\Gamma(m/2) \Gamma(n/2)} \cdot (\frac{m}{n})^{m/2} \cdot x^{(m/2)-1} \cdot (1 + \frac{mx}{n})^{-(m+n)/2} .

```
template<class RealType = double>
class fisher_f_distribution {
public:
// types
using result_type = RealType;
using param_type = unspecified;
```

```
// constructor and reset functions
explicit fisher_f_distribution(RealType m = 1, RealType n = 1);
explicit fisher_f_distribution(const param_type& parm);
void reset();
```

```
// generating functions
template<class URBG>
result_type operator()(URBG& g);
template<class URBG>
result_type operator()(URBG& g, const param_type& parm);
```

```
// property functions
RealType m() const;
```