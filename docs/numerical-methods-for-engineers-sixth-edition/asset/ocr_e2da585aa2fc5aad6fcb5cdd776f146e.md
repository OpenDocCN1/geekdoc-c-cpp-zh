the solution could exhibit rounding errors of up to $10^{2(6.5-7.2)} = 3 \times 10^{-5}$. Note that such estimates almost always overpredict the actual error. However, they are useful in alerting you to the possibility that round-off errors may be significant.

Practically speaking, the problem with implementing Eq. (10.26) is the computational price required to obtain $\|A^{-1}\|$. Rice (1983) outlines some possible strategies to mitigate this problem. Further, he suggests an alternative way to assess system condition: run the same solution on two different compilers. Because the resulting codes will likely implement the arithmetic differently, the effect of ill-conditioning should be evident from such an experiment. Finally, it should be mentioned that software packages such as MATLAB and Mathcad have the capability to conveniently compute matrix condition. We will review these capabilities when we review such packages at the end of Chap. 11.

# 10.3.3 Iterative Refinement

In some cases, round-off errors can be reduced by the following procedure. Suppose that we are solving the following set of equations:

```
a11x1 + a12x2 + a13x3 = b1
a21x1 + a22x2 + a23x3 = b2
a31x1 + a32x2 + a33x3 = b3
(10.27)
```

For conciseness, we will limit the following discussion to this small (3 x 3) system. However, the approach is generally applicable to larger sets of linear equations.

Suppose an approximate solution vector is given by $\{X\}^T = [\tilde{x}_1 \quad \tilde{x}_2 \quad \tilde{x}_3]$. This solution can be substituted into Eq. (10.27) to give

```
a11x̃1 + a12x̃2 + a13x̃3 = b̃1
a21x̃1 + a22x̃2 + a23x̃3 = b̃2
a31x̃1 + a32x̃2 + a33x̃3 = b̃3
(10.28)
```

Now, suppose that the exact solution $\{X\}$ is expressed as a function of the approximate solution and a vector of correction factors $\{\Delta X\}$, where

```
x1 = x̃1 + Δx1
x2 = x̃2 + Δx2
x3 = x̃3 + Δx3
(10.29)
```

If these results are substituted into Eq. (10.27), the following system results:

```
a11(x̃1 + Δx1) + a12(x̃2 + Δx2) + a13(x̃3 + Δx3) = b1
a21(x̃1 + Δx1) + a22(x̃2 + Δx2) + a23(x̃3 + Δx3) = b2
a31(x̃1 + Δx1) + a32(x̃2 + Δx2) + a33(x̃3 + Δx3) = b3
(10.30)
```