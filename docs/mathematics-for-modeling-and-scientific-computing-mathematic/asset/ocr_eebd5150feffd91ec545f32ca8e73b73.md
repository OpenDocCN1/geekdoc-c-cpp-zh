of the Laplace matrix, the descent steps must be made smaller when the grid is finer. This difficulty is also related to the conditioning of the underlying linear system. As a result, it is necessary to perform a very large number of iterations and not be fooled by a solution that remains close to a different state of the desired solution. Therefore, the efficiency of the method is also strongly dependent on the choice of the initial guess.

# 2.8. Neumann conditions: the optimization perspective

For the problem

```
\(-\frac{d}{dx} \left( k(x) \frac{d}{dx} u(x) \right) = f(x) \quad \text{for } x \in ]0, 1[,\)

\(\frac{d}{dx} u(0) = 0 = \frac{d}{dx} u(1),\)

[2.34]
```

we previously made the following remarks:

+   - if a solution exists, say \(u_0\), it is not unique because for all \(c \in \mathbb{R}\), \(x \mapsto u_0(x) + c\) is also a solution;
+   - integrating the equation, we realize that the data must satisfy \(\int_0^1 f(x) \, dx = 0\) in order for the equation to make sense;
+   - these difficulties spread at the discrete level, see note 2.3: the corresponding finite difference matrix for a constant coefficient \(k\) is written as

```
\(\mathbb{A}^{\text{Neumann}} = \frac{k}{h^2} \left( \begin{array}{ccccc} -1 & 1 & 0 & \cdots & 0 \\ 1 & -2 & & & \\ 0 & & \ddots & & \\ & & & -2 & 1 \\ 0 & \cdots & 0 & 1 & -1 \end{array} \right) \in \mathcal{M}_N.\)
```

Note that \(\text{Ker}(\mathbb{A}^{\text{Neumann}}) = \text{Span}(1, 1, ..., 1)\).

The following statement makes this last observation more precise.

LEMMA 2.9~ The matrix \(\mathbb{A}^{\text{Neumann}}\) is coercive on \([\text{Span}(1, 1, ..., 1)]^\perp\) and there exists a constant \(\alpha > 0\), such that for all \(x \in \mathbb{R}^N\), we have

```
\(\mathbb{A}^{\text{Neumann}} x \cdot x \ge \alpha |x - (x)e|^2\)
```