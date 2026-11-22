\(\simeq S(n' + n_{1,1} \log_2 n')\)

The manner of performing cyclic reduction that has just been described has the least number of scalar arithmetic operations and is therefore the best choice for a serial computer. We will therefore call the algorithm the serial variant of cyclic reduction with the acronym SERICR. The total time required for its execution is therefore proportional to:

\(t_{\text{SERICR}} \equiv t_{s,50} + t_{s,51} \simeq 17(n' + n_{1,2} \log_2 n')\)

On processor arrays it is generally desirable to keep the parallelism as high as possible, and an alternative method of carrying out cyclic reduction keeps the parallelism at \(n\) throughout the reduction phase. At the last level of reduction the solution for all variables is filled in parallel—instead of only the central value in SERICR—and the filling-in phase is not required. Because this method is most suitable for the paraconputer we call it the parallel variant of cyclic reduction with the acronym PARACR.

The routing diagram for the parallel variant is shown in figure 5.8. At each level the reduction equations (5.50) are applied in parallel to all \(n\) equations. A difficult appears to arise when data is required that is not in the defined range \(1 \leqslant i \leqslant n\). However, it may be seen that the correct results are obtained

![](bbox=[0.15, 0.53, 0.85, 0.85])

FIGURE 5.8 Routing diagram for the parallel cyclic reduction algorithm (PARACR) for \(n' = 8\). The special vector \(p_0 = (0, 1, 0, 0)\).