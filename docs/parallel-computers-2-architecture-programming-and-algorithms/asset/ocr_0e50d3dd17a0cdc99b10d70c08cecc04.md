![](bbox=[0.14, 0.1, 0.83, 0.39])

FIGURE 5.11 The selection of the best algorithm for the solution of $m$ tridiagonal systems of $n$ equations for a computer with limited parallelism of approximately $m$ or $n$ (here $n_{1/2} = 100$). We compare Gaussian elimination applied in parallel to all $m$ systems (MULTGE), with the serial (SERICR$_{seq}$) and parallel (PARACR$_{seq}$) versions of cyclic reduction applied sequentially to the $m$ systems.

Figure 5.11 shows the comparison between these two algorithms and MULTGE for the case $n_{1/2} = 100$. The vertical line separating the PARACR$_{seq}$ and SERICR$_{seq}$ methods is obtained from the equality in equation (5.67a) or figure 5.9, and is true for all $m$. Multiple Gaussian elimination will have a performance better than or equal to the parallel variant of cyclic reduction applied sequentially when

```
$P_{MULTGE} \geqslant P_{PARACR_{seq}}$ or when
$m \geqslant n_{1/2}[(1.5 \log_2(n) - 1) + (1.5n_{1/2} \log_2 n)/n]^{-1},$ 
$\geqslant 0.6n/\log_2 n \quad \text{as } n_{1/2} \to \infty.$ (5.70c)
```

Similarly we find that MULTGE is superior to SERICR$_{seq}$ when
$P_{MULTGE} \geqslant P_{SERICR_{seq}}$ or when

```
$m \geqslant n_{1/2}[1.125 + 2.125(n_{1/2} \log_2 n)/n]^{-1}.$ (5.70d)
```

We find, broadly speaking, that the multiple application of the sequential