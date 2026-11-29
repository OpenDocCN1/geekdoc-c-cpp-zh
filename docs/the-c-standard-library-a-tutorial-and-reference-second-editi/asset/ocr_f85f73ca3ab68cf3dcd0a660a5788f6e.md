# binomial_distribution:

$P(i|t,p) = \binom{t}{i} \cdot p^i \cdot (1-p)^{t-i}$

Parameters:

+   IntType t (default: 1)

+   double p (default: 0.5)

# geometric_distribution:

$P(i|p) = p \cdot (1-p)^i$

Parameters:

+   double p (default: 0.5)

# negative_binomial_distribution:

$P(i|k,p) = \binom{k+i-1}{i} \cdot p^k \cdot (1-p)^i$

Parameters:

+   IntType k (default: 1)

+   double p (default: 0.5)

# poisson_distribution:

$P(i|\mu) = \frac{e^{-\mu}\mu^i}{i!}$

Parameters:

+   double mean (default: 1.0)

# exponential_distribution:

$p(x|\lambda) = \lambda e^{-\lambda x}$

Parameters:

+   RealType lambda (default: 1.0)

# gamma_distribution:

$p(x|\alpha, \beta) = \frac{e^{-x/\beta}}{\beta^\alpha \cdot \Gamma(\alpha)} \cdot x^{\alpha-1}$

Parameters:

+   RealType alpha (default: 1.0)

+   RealType beta (default: 1.0)

# weibull_distribution:

$p(x|a,b) = \frac{a}{b} \cdot \left(\frac{x}{b}\right)^{a-1} \cdot \exp\left(-\left(\frac{x}{b}\right)^a\right)$