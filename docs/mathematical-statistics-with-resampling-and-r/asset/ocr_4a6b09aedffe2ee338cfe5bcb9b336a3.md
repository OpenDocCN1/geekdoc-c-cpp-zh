Now, make the substitution x = u/(u + v) and y = u + v. Then u = xy and v = (1 - x)y). Computing the Jacobian for this transformation and making the appropriate changes in the limits of integration, we find

$$\Gamma(\alpha)\Gamma(\beta) = \int_0^1 \int_0^\infty x^{\alpha-1}(1-x)^{\beta-1}y^{\alpha+\beta-1}e^{-y} dy dx$$$$= \Gamma(\alpha + \beta) \int_0^1 x^{\alpha-1}(1-x)^{\beta-1} dx.$$

Thus, the function in Equation B.34 integrates to 1.

# **Theorem B.20** Let _X_ have a beta distribution, _X_ ~ Beta(\(\alpha\), \(\beta\)). Then

$$\text{E}[X] = \frac{\alpha}{\alpha + \beta}, \quad \text{Var}[X] = \frac{\alpha\beta}{(\alpha + \beta)^2(\alpha + \beta + 1)}. \quad \text{(B.35)}$$

The proof is left as an exercise.

# **B.13 THE F DISTRIBUTION**

**Definition B.9** Let _Y_ be a chi-square random variable with _m_ degrees of freedom and _W_ be a chi-square random variable with _n_ degrees of freedom with _Y_ and _W_ independent. The random variable

$$X = \frac{Y/m}{W/n} \quad \text{(B.36)}$$

is called an _F_ distribution with _m_ and _n_ degrees of freedom. We denote this by _X_ ~ _F<sub>m,n</sub>_. Some examples are shown in Figure B.5.

# **Theorem B.21** The pdf of an _F_ distribution with _m_, _n_ degrees of freedom is

$$f(x) = \frac{\Gamma((m+n)/2)m^{m/2}n^{n/2}}{\Gamma(m/2)\Gamma(n/2)} \cdot \frac{x^{m/2-1}}{(mx+n)^{(m+n)/2}}. \quad \text{(B.37)}$$

for _x_ > 0.