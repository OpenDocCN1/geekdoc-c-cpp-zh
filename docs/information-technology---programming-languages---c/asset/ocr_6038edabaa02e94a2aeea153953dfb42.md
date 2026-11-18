```
template<class URNG>
result_type operator()(URNG& g, const param_type& parm);
// property functions
RealType m() const;
RealType s() const;
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};

explicit lognormal_distribution(RealType m = 0.0, RealType s = 1.0);
```

+   2 Requires: 0 < s.

+   3 Effects: Constructs a lognormal_distribution object; m and s correspond to the respective parameters of the distribution.

+   4 Returns: The value of the m parameter with which the object was constructed.

+   5 Returns: The value of the s parameter with which the object was constructed.

# 26.5.8.5.3 Class template chi_squared_distribution [rand.dist.norm.chisq]

1 A chi_squared_distribution random number distribution produces random numbers x > 0 distributed according to the probability density function

p(x|n) = \frac{x^{(n/2)-1} \cdot e^{-x/2}}{\Gamma(n/2) \cdot 2^{n/2}} .

```
template<class RealType = double>
class chi_squared_distribution
{
public:
// types
typedef RealType result_type;
typedef unspecified param_type;
// constructor and reset functions
explicit chi_squared_distribution(RealType n = 1);
explicit chi_squared_distribution(const param_type& parm);
void reset();
// generating functions
template<class URNG>
result_type operator()(URNG& g);
template<class URNG>
result_type operator()(URNG& g, const param_type& parm);
// property functions
RealType n() const;
}
```

§ 26.5.8.5.3