constraint could lead to a significant increase (or decrease) in the objective function. If we assume the underlying optimization problem is to maximize investor utility, then the Lagrange Multiplier tells us how much additional utility an investor could get from increasing or decreasing a given constraint.

To see this, recall that the first-order condition of the Lagrangian is:

\(\nabla f(\vec{x}) - \lambda \nabla g(\vec{x}) = 0, g(\vec{x}) = c\) (17.7)
\(\nabla f(\vec{x}) = \lambda \nabla g(\vec{x})\) (17.8)
\(\frac{\partial f(\vec{x})}{\partial x_i} = \lambda \frac{\partial g(\vec{x})}{\partial x_i} \forall i\) (17.9)

That is, the Lagrangian is tangent to the constraint at critical points, as discussed in chapter 9. Further, we know that as we move the constraint value, c, the optimal solution \(\vec{x}\) changes. Therefore, \(\vec{x}\) depends on c. If we write \(\vec{x}\) as a function of c and take the derivative of \(g(\vec{x}(c)) = c\) with respect to c we get:

\(\sum_{i=1}^N \frac{\partial g(\vec{x})}{\partial x_i} \frac{dx_i}{dc} = 1\) (17.10)

where on the left-hand side we are using the chain rule and calculating the total derivative. On the right-hand side, clearly the derivative of c with respect to a change in c must be 1. Said differently, as we increase the constraint value, c must change by the amount of our increase or decrease in the constraint by construction. Intuitively, this equation tells us that the total change in the constraint function \(g(\vec{x}(c))\) must be equal to the total change in c, which given that it is an equality constraint, makes sense.

Next, let's calculate the change in \(f(\vec{x})\) for a corresponding change in c:

\(\frac{df(\vec{x})}{dc} = \sum_{i=1}^N \left\{ \frac{\partial f(\vec{x})}{\partial x_i} \frac{\partial x_i}{\partial c} \right\}\)
\(= \sum_{i=1}^N \lambda \left\{ \frac{\partial g(\vec{x})}{\partial x_i} \frac{\partial x_i}{\partial c} \right\}\)
\(= \lambda\) (17.11)

where in the second step we substituted the left-hand side of (17.9) for the right-hand side and in final step we used the fact that the total derivative must equal one as shown in (17.10).

Therefore, the Lagrange Multipliers, or the \(\lambda\)'s, have an important economic interpretation. In practice, the \(\lambda\)'s are often referred to as shadow prices of inventory and in this section we show why. Fundamentally, they represent the extent to which our optimal solution would improve if we were able to modify our constraint. Or said differently, it is a measure of how much the constraint is costing us. In the context of portfolio optimization, the \(\lambda\)'s may tell us the additional utility that we could get by relaxing a given constraint. In the context of calibration formulated with option prices as constraints, the \(\lambda\)'s will tell us the increase in the objective function that we could get by changing the option price. We saw an example of this in chapter 12,