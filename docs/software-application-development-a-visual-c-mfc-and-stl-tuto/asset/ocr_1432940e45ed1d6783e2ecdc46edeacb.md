$x_1 = f_1(x_0, x_1)$
$x_2 = f_2(x_1)$
$x_3 = f_3(x_2)$
(22.5)

i.e.,

\begin{bmatrix} x_0 \\ x_1 \\ x_2 \\ x_3 \end{bmatrix} - \begin{bmatrix} f_0(t) \\ f_1(x) \\ f_2(x) \\ f_3(x) \end{bmatrix} = \mathbf{0}
(22.6)

or more generally

$\boldsymbol{x}(t) - \boldsymbol{f}(\boldsymbol{x}(t)) = \boldsymbol{F}(\boldsymbol{x}(t)) = \mathbf{0}$
(22.7)

where
\(\boldsymbol{x}(t) = [x_0(t), x_1(t), ..., x_{s-1}(t)]^T\) is the generalized output signal vector
\(\boldsymbol{f}(\boldsymbol{x}(t)) = [f_0(\boldsymbol{x}(t)), f_1(\boldsymbol{x}(t)), ..., f_{s-1}(\boldsymbol{x}(t))]^T\) is a vector of block-operation functions \(f_i(\boldsymbol{x}(t))\) (here, for simplicity, scalar functions \(f_i\) for \(i \in [0, s-1]\) that is in general a function of the output signal vector \(\boldsymbol{x}(t)\))
\(s\) is the number of blocks that produce output signals

The system vector \(\boldsymbol{F}(\boldsymbol{x}(t))\) is the difference between the signal output vector \(\boldsymbol{x}(t)\) and the block-operation function vector \(\boldsymbol{f}(\boldsymbol{x}(t))\), which should be zero. The roots or zeros of this system are the vectors \(\boldsymbol{x}_i(t)\) that satisfy (22.7) and form the output signal solution vector of this system at each time point of the simulation.

# 22.3.1 NEWTON'S METHOD

Consider a differentiable scalar function \(f(x)\) (not to be confused with a block-operation function \(f_i(x)\) as shown earlier) for which roots \(x_i\) are sought that satisfy the equation

$f(x_i) = 0$
(22.8)

Newton's method, also called the Newton–Raphson method, as described by Fisher [3], is the process of making approximations \(x_{k+1}\), which are the intersections, with the x axis, of the tangent line to the curve \(y = f(x)\) at the point \((x_k, f(x_k))\), for \(k = 0, 1, ...\). The equation of the tangent line at \((x_k, f(x_k))\) is

$y = f(x_k) + (x - x_k)f'(x_k)$
(22.9)

and since the point \((x_{k+1}, f(x_{k+1}))\) lies on the x axis, the earlier equation may be written as

$0 = f(x_k) + (x_{k+1} - x_k)f'(x_k)$
(22.10)