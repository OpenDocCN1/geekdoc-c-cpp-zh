The function \( f \) is quadratic and hence Fréchet differentiable. Its semidifferential at \( x \) in the direction \( x' \) is

\( d_H f(x; x') = [Qx - a] \cdot x'. \)

The semidifferential of the composition \( g = f \circ \hat{x} \) at \( b \) in the direction \( b' \) is given by the chain rule applied to the semidifferentials of \( f \) and \( \hat{x} \):

\(\begin{aligned} d_H g(b; b') &= d_H f(\hat{x}(b); d_H \hat{x}(b; b')) \\ &= \left( Q \hat{x}(b) - a \right) \cdot \left( Q^{-1} B^T \left[ B Q^{-1} B^T \right]^{-1} b' \right) \\ &= \left( \left[ B Q^{-1} B^T \right]^{-1} B Q^{-1} \left[ Q \hat{x}(b) - a \right] \right) \cdot b'. \end{aligned}\)

But, recall that, from the first equation of the optimality system, \( Q \hat{x}(b) + B^T \hat{\lambda}(b) = a \). By substituting, this gives

\(\begin{aligned} d_H g(b; b') &= \left( \left[ B Q^{-1} B^T \right]^{-1} B Q^{-1} \left[ Q \hat{x}(b) - a \right] \right) \cdot b' \\ &= \left( \left[ B Q^{-1} B^T \right]^{-1} \left[ - B Q^{-1} B^T \hat{\lambda}(b) \right] \right) \cdot b' = - \hat{\lambda}(b) \cdot b' \\ \Rightarrow \nabla g(b) = -\hat{\lambda}(b) \end{aligned}\)

since the semidifferential is linear with respect to the direction and hence Fréchet (Hadamard) differentiable.

# 4 Exercises of Chapter 5

# Exercise 5.1

Find the global minima of

\( f(x) = x_1 + (x_2 - 1)^2 \)

with respect to the set

\( U = \{ x = (x_1, x_2) \in \mathbb{R}^2 : g(x) = x_1^2 = 0 \} \)

by using the Lagrange multipliers theorem. If this is not possible or if it provides no information, use the method of your choice.

Answer. The functions \( f \) and \( g \) are \( C^0 \) in \( \mathbb{R}^2 \) and

\( \nabla f(x) = (1, 2(x_2 - 1)), \quad \nabla g(x) = (2x_1, 0). \)

None of the points of \( U \) is a regular point of \( g \):

\( \forall x = (0, x_2), \quad \nabla g(0, x_2) = 0. \)

The Lagrange multipliers theorem yields no information.