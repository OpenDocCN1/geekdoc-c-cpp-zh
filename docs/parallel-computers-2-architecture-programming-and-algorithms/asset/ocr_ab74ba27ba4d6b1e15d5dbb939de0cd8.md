![](bbox=[0.25, 0.1, 0.7, 0.35])

![](bbox=[0.25, 0.38, 0.7, 0.62])

FIGURE 1.21 (a) Variation of asymptotic performance, \(\bar{r}_\infty\), as a function of the number of floating-point operations per memory reference, \(f\), for an FPS 164 linked via a channel to an IBM 4381 host. Data held in the host is transferred to the FPS 164 for computation, then returned. The measured values are fitted to equation (1.21b) with \(\bar{r} = 1.08\) Mflop/s and \(f_{1/2} = 1.5\). The computation is a dyadic vector multiply, \(A(I) = B(I) * C(I)\); \(I = 1, N\). (From Hockney (1987c).) (b) The average half-performance length, \(\bar{n}_{1/2}\), as a function of floating-point operations per memory reference, \(f\), for an FPS 164 linked via a channel to an IBM 4381 host. The measured values are fitted to equation (1.21c) with \(f_{1/2} = 1.5\), \(n_{1/2}^m = 2900\) and \(n_{1/2}^a = 4\). (From Hockney (1987c).)

where

```
\(\bar{r}_\infty = r_\infty^a \quad \text{as before, but now} \quad f_{1/2} = 0.5 \ r_\infty^a / r_\infty^m. \quad (1.22c)\)
```