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

Solving the first-order condition we can see the optimal value of x is x = -1.5 which is a minimum for the function f(x). This is validated by the second-order condition being greater than zero at the optimal point. In fact, in this example, we see that the second derivative is positive at all points. That is because the function f(x) is a convex function and means that there is a unique local minimum that is also a global minum. In cases where the objective function is convex12, the first-order condition is sufficient to show a point is a minimum. This will turn out to be a very convenient property for objective functions, and wherever possible we will look to formulate our objective functions as convex13.

# 9.5.5 Lagrange Multipliers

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