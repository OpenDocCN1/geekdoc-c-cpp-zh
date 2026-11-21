Example 6.6 The lifetime of an automobile tire is measured in miles rather than time. Suppose a tire company produces three versions of a tire: a standard tire whose lifetime Xs has an exponential distribution with mean 1/λ > 0, an economy version whose lifetime Xe has an exponential distribution with mean 0.77/λ, and a premium tire with lifetime Xp whose distribution is exponential with mean 1.25/λ. Suppose one tire of each type is chosen randomly and independently and tested to find its lifetime and the lifetime of each is xs = 28, xe = 25, and xp = 31 (in thousands of miles). Find the maximum likelihood estimate of λ.

Solution We have Xs ~ Exp(λ), Xe ~ Exp(1.3λ), and Xp ~ Exp(0.8λ), so the likelihood is

```
L(λ) = fs(Xs; λ)fe(Xe; λ)fp(Xp; λ)
= λe^(-λXs) (1.3λ)e^(-1.3λXe) (0.8λ)e^(-0.8λXp)
= 1.04λ^2 e^(-(Xs + 1.3Xe + 0.8Xp)λ).
```

The log-likelihood and its derivative with respect to λ are:

```
ln(L(λ)) = ln(1.04) + 3 ln(λ) - (Xs + 1.3Xe + 0.8Xp)λ.
L'(λ) / L(λ) = 3/λ - (Xs + 1.3Xe + 0.8Xp)
```

Hence, setting L'(λ) = 0 yields the estimator λ̂ = 3/(Xs + 1.3Xe + 0.8Xp); for the given data, we have the estimate λ̂ = 0.0395.

For standard tires, the estimated average lifetime is E[X̂s] = 1/λ̂ = 25.3 thousand miles; for economy tires, E[X̂e] = 1/(1.3λ̂) = 19.5 thousand miles; for premium tires, E[X̂p] = 1/(0.8λ̂) = 31.6 thousand miles.

In all examples, so far where a MLE existed, we were able to find a closed form expression. In many situations, this is not possible.

Example 6.7 Suppose X1, X2, ..., Xn are a random sample from the Cauchy distribution with pdf f(x; θ) = 1/(π(1 + (x - θ)^2)) for -∞ < x < ∞, -∞ < θ < ∞. The likelihood function for θ is

```
L(θ) = 1 / (π^n Π_{i=1}^n [1 + (Xi - θ)^2])
```

Thus, L(θ) will be a maximum when Π_{i=1}^n [1 + (Xi - θ)^2] is a minimum. The value of θ that minimizes this expression must usually be determined by numerical methods.

For instance, suppose our observations are X1 = 1, X2 = 2, X3 = 2, X4 = 3, X5 = 4. Then, to maximize L(θ), we will need to minimize

```
g(θ) = (1 + (1 - θ)^2)(1 + (2 - θ)^2)^2(1 + (3 - θ)^2)(1 + (4 - θ)^2).
```