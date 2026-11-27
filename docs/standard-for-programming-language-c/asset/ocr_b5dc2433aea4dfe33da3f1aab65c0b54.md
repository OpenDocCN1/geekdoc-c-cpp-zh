```
param_type param() const;
void param(const param_type& parm);
result_type min() const;
result_type max() const;
};
explicit binomial_distribution(IntType t = 1, double p = 0.5);
```

+   2. Requires: 0 <= p <= 1 and 0 <= t.
+   3. Effects: Constructs a binomial_distribution object; t and p correspond to the respective parameters of the distribution.
+      IntType t() const;
+   4. Returns: The value of the t parameter with which the object was constructed.
+      double p() const;
+   5. Returns: The value of the p parameter with which the object was constructed.

# 26.6.8.3.3 Class template geometric_distribution [rand.dist.bern.geo]

1 A geometric_distribution random number distribution produces integer values i >= 0 distributed according to the discrete probability function

P(i|p) = p \cdot (1-p)^i.

```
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

+   explicit geometric_distribution(double p = 0.5);
+   2. Requires: 0 < p < 1.
+   3. Effects: Constructs a geometric_distribution object; p corresponds to the parameter of the distribution.