discrete time over all points in the domain of calculation. This contradicts the principle of propagation at a finite speed of the continuous problem (the solution \(u(t^{n+1}, x_j) = u(t^n, x - c\Delta t)\) depends only on \(u(t^n, y)\) for the points \(y \in [x - c\Delta t, x]\)). More precisely, the matrix \(C\) is expressed as

![](bbox=[0.15, 0.2, 0.55, 0.37])

In fact, it is convenient to express the matrix \((\mathbb{I} + \frac{\Delta t}{h} C)\) of the linear system in the form \((1 + \frac{c\Delta t}{h})(\mathbb{I} - \lambda N)\), where \(N\) is the nilpotent matrix

![](bbox=[0.15, 0.45, 0.55, 0.61])

and \(\lambda = \frac{c\Delta t}{1 + \frac{c\Delta t}{h}}\). The calculation of the inverse thus becomes very simple; we obtain

![](bbox=[0.15, 0.68, 0.85, 0.9])