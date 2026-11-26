find \(\theta\) that determines the function (in this case, (3.17)). Our stochastic gradient algorithm now becomes

```
\(\theta^{n+1} = \theta^n + \alpha_n \frac{dF^n(x^{\pi,N}(p^n|\theta^n), W^{n+1})}{d\theta},\)
\(= \theta^n + \alpha_n \frac{dF^n(x^{\pi,N}(p^n|\theta^n), W^{n+1})}{dx} \frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta},\)
```

Remember that \(\theta^n\) is a four-element column vector, while \(x^n\) is a scalar. The first derivative is our original stochastic gradient

```
\(\frac{dF^n(x^{\pi,N}(p^n|\theta^n), W^{n+1})}{dx} = \left\{ \begin{array}{ c c } p - c & x \le W, \\ -c & x > W. \end{array} \right.\)
```

The second derivative is computed directly from the policy (3.17), which is given by

```
\(\frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta} = \left( \begin{array}{ c } \frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta_1} \\ \frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta_2} \\ \frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta_3} \\ \frac{dx^{\pi,N}(p^n|\theta^n)}{d\theta_4} \end{array} \right)\)
\(= \left( \begin{array}{ c } 1 \\ \frac{p^n}{\theta_1^n} \\ \frac{(p^n)^{\theta_3}}{\theta_2(p^n)^{\theta_3} \ln p^n} \end{array} \right).\)
```

Using the parametric model can be very effective if the parametric form matches the true form of the function \(x^{\pi,N}(p)\). The lookup table representation is more general, which can be a feature, but if the discretization is too fine, then it will require a much larger number of iterations to solve.

With these strategies in mind, consider the next three extensions:

# **3.10 —** Return to the objective function in Equation (3.14) where the price is only revealed after we make the order decision, but now \(p^{n+1}\) depends on history, as in

```
\(p^{n+1} = p^n + \varepsilon^{n+1}.\)
```