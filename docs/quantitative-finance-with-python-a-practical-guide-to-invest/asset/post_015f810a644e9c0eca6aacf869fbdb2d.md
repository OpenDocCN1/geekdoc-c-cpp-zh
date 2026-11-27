
Importantly, a property of stationary points is that the function's derivative equals zero. Therefore, when looking for a local maximum or minimum, our approach will be to look for stationary points and confirm whether they are maxima, minima or inflection points. Information about the second derivative can be used to judge this. Consequently, when searching for a maxima or minima we can do so by finding points that satisfy the so-called first- and second-order conditions. A first-order condition (F.O.C.) is one in which the partial derivative with respect to a given variable is equal to zero:

```
\frac{\partial f(x^*)}{\partial x^*} = 0
```

This is a necessary, but not sufficient conditions for $x^*$ to be a global maximum of $f(x)$. Similarly, a second-order condition is one in which we verify the sign of the second derivative.

The second-order condition (S.O.C.) for a maximum requires that the second derivative is less than zero, meaning that the function switches from increasing to decreasing:

```
\frac{\partial^2 f(x^*)}{\partial x^{*2}} < 0
```

Similarly, the second-order condition for a minimum requires a positive second derivative:

```
\frac{\partial f(x^*)}{\partial x^*} = 0
```

```
\frac{\partial^2 f(x^*)}{\partial x^{*2}} > 0
```

These second-order conditions are necessary but not sufficient conditions for a given point, $x^*$ to be a global maximum or minimum of $f(x)$, respectively.

In the case of a function with many variables, $N$, the first-order conditions will become a vector, which is referred to as the gradient. That is, the first-order conditions will become: $\nabla f(x^*) = 0$. Similarly, the second-order conditions will become an $N \times N$ matrix of second-order derivatives and cross partial derivatives. The S.O.C. is then that the Hessian is negative definite for a maximum and that it is positive definite for a minimum. This is analogous to the requirement that they be negative or positive, respectively, in the single variable case.

## 9.5.4 Unconstrained Optimization

Let's start by walking through a very simple unconstrained minimization example:

```
\min_x f(x)
f(x) = x^2 + 3x + 12
```

where f(x) is our objective function and x is our single optimization parameter. This simple unconstrained optimization problem can be solved by finding the point that satisfies the first and second-order conditions:

```
\frac{\partial f(x)}{\partial x} = 0 \quad (9.85)
\frac{\partial^2 f(x)}{\partial x^2} > 0 \quad (9.86)
```

In this case, our objective function f(x) is easily differentiable leading to the following conditions:

```
\frac{\partial f(x)}{\partial x} = 2x + 3 = 0 \quad (9.87)
\frac{\partial^2 f(x)}{\partial x^2} = 2 > 0 \quad (9.88)
```

Solving the first-order condition we can see the optimal value of x is x = -1.5 which is a minimum for the function f(x). This is validated by the second-order condition being greater than zero at the optimal point. In fact, in this example, we see that the second derivative is positive at all points. That is because the function f(x) is a convex function and means that there is a unique local minimum that is also a global minimum. In cases where the objective function is convex$^{12}$, the first-order condition is sufficient to show a point is a minimum. This will turn out to be a very convenient property for objective functions, and wherever possible we will look to formulate our objective functions as convex$^{13}$.

## 9.5.5 Lagrange Multipliers

Constrained optimization problems with equality constraints require that we introduce another piece of theory: Lagrange Multipliers [26]. The key insight behind Lagrange Multipliers is that the function f(x, y) is tangent to the constraint g(x, y) = c at optimal points.

Recall that two functions are tangent when their gradients are parallel. Therefore, we have:

```
\nabla f(x, y) = \lambda \nabla g(x, y) \quad (9.89)
```

when the constraint is g(x, y) = c.

Lagrange re-wrote this as a single function, referred to as a Lagrangian, which incorporates the constraint. Note the extra variable \lambda:

```
\mathcal{L}(x, y, \lambda) = f(x, y) - \lambda(g(x, y) - c)
\nabla \mathcal{L}(x, y, \lambda) = \nabla f(x, y) - \lambda \nabla g(x, y)
\partial_i \mathcal{L}(x, y, \lambda) = -(g(x, y) - c) \quad (9.90)
```

Importantly, it should be emphasized that we have re-formulated our optimization as an **unconstrained** optimization with an additional variable \(\lambda\). Also notice that if we differentiate the Lagrangian with respect to this new variable, \(\lambda\), we recover the equality constraint. This means that if the first order condition with respect to \(\lambda\) holds, then the constraint will be enforced.

## 9.5.6 Optimization with Equality Constraints

A natural example of an optimization problem with a single equality constraint is to find the minimum variance portfolio of a fully invested portfolio. To see this, let's consider the case of two assets, leading to the following optimization problem:

\(\min_{w_1, w_2} \{f(w_1, w_2) | g(w_1, w_2) = c\}\) (9.91)

where

\(f(w_1, w_2) = w_1^2\sigma_1^2 + w_2^2\sigma_2^2 - 2w_1w_2\sigma_1\sigma_2\rho\) \(g(w_1, w_2) = w_1 + w_2 = 1\) (9.92)

where \(f(w_1, w_2)\) is the well-known formula for variance of a portfolio with two assets\(^{14}\) and \(g(w_1, w_2)\) is the fully invested constraint. Further, \(w_1\) and \(w_2\) are the portfolio weights, \(\sigma_1\) and \(\sigma_2\) are the volatilities of each asset and \(\rho\) is the correlation between the two assets.

To solve this problem, we can use **Lagrange Multipliers**. That is, we can re-write (9.92) in terms of the following Lagrangian:

\(\max_{w_1, w_2, \lambda} \mathcal{L}(w_1, w_2, \lambda)\) \(\mathcal{L}(w_1, w_2, \lambda) = \left(w_1^2\sigma_1^2 + w_2^2\sigma_2^2 - 2w_1w_2\sigma_1\sigma_2\rho\right) - \lambda(w_1 + w_2 - 1)\) (9.93)

Notice that through the use of Lagrange Multipliers we have transformed our problem into an unconstrained optimization. As a result, we can use the same procedure for finding a local maximum as we did in the unconstrained case. That is, we can do so by checking the first and second-order conditions. The First-Order Conditions are:

\(\frac{\partial \mathcal{L}(w_1, w_2, \lambda)}{\partial w_1} = 2w_1\sigma_1^2 - 2w_2\sigma_1\sigma_2\rho - \lambda = 0\) (9.94) \(\frac{\partial \mathcal{L}(w_1, w_2, \lambda)}{\partial w_2} = 2w_2\sigma_2^2 - 2w_1\sigma_1\sigma_2\rho - \lambda = 0\) (9.95) \(\frac{\partial \mathcal{L}(w_1, w_2, \lambda)}{\partial \lambda} = w_1 + w_2 - 1 = 0\) (9.96)

This is a system of three equations with three unknowns that can be solved analytically. Doing so yields:

$w_1 = \frac{\sigma_2^2 - \sigma_1 \sigma_2 \rho}{\sigma_1^2 + \sigma_2^2 - 2\sigma_1 \sigma_2 \rho}$ (9.97)
$w_2 = 1 - w_1$ (9.98)

We could similarly make the Hessian from the derivatives computed above. However in this case as the objective function can be shown to be convex this step is unnecessary. In chapter 17 we will solve more general version of this problem with various additional constraints.

## 9.5.7 Minimum Variance Portfolios in Practice: Stock & Bond Minimum Variance Portfolio Weights

In this section we apply the two asset minimum variance portfolio concepts to two assets: the S&P 500 and an overarching US Bond Index (AGG). Doing so yields the following portfolio weights:

| SPY | AGG |
| --- | --- |
| 4% | 96% |

We can see that the minimum variance weights are heavily skewed toward the bond index, with only 4% weight in the S&P. Intuitively, we can think of this as because the volatility in the stock index is significantly higher than that of the bond index, meaning that we can lower our variance by holding a portfolio of almost exclusively bonds. It is interesting and noteworthy, however, that the allocation isn't 100% in the bond index. This is an indication the variance in a bond portfolio can be lowered by adding a small amount of equities, which is an example of the benefits of diversification that we have explored in other sections of the book, in action.

## 9.5.8 Convex Functions

Under certain conditions, we can guarantee that a function will have one and only one local minimum or maximum. These functions will be particularly relevant in optimization because they will significantly reduce the complexity of finding a global minima. In particular this is true for convex functions, which have a positive second derivative at all points. This means that for convex functions, if we find a local minimum then we know it is also a global minimum$^{15}$. This reduces the problem of finding a global minimum to the significantly easier problem of finding a local minima, which we can do using the techniques discussed earlier. As this greatly simplifies our optimization problem, it is recommended that we use convex objective functions in our minimization problems whenever possible.
