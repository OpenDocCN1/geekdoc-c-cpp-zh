algorithm is so called because it would run in the minimum time if it were executed on a serial computer for which $n_{1/2} = 0$;

+   (2) the parallel variant of the vector algorithm, which is obtained by minimising the number of vector operations $q$ (or equivalently maximising the average vector length $\bar{n}$) — this formulation would execute in minimum time on an infinitely parallel computer for which $n_{1/2} = \infty$, or on an array of processors with a processor for every element of the longest vector.

The analyses that we give below limit consideration to these two possible formulations. In more complex situations, formulations may be desirable which are hybrids of the above extreme cases. For example, if the vector length in a problem is much larger than the number of processors in an array of processors, then the serial variant can often be used to reduce the vector lengths to less than the array size, after which the parallel variant is used.

# (vi) Scalar and vector units

The $n_{1/2}$ method of analysis, expressed in algorithmic phase diagrams, can also be used to compare the performance of a scalar algorithm in the scalar unit of a computer with the performance of an equivalent vector algorithm in the vector unit of the same computer. Suppose the scalar algorithm has $s^{(n)}$ floating-point operations, then the time for the scalar algorithm executing in the scalar unit is

$T_s = s^{(n)} / r_{\infty s}$ (5.6a)

where $r_{\infty s}$ is the performance of the scalar unit. If the vector unit is characterised by the parameters $(r_{\infty v}, n_{1/2})$, then the time to execute the vector algorithm will be

$T_v = (s^{(n)} + n_{1/2}q^{(n)}) / r_{\infty v}$ (5.6b)

where the superscript (v) indicates the counts of the operations for the vector algorithm. The formula for the equal performance line between the two alternatives is given by the condition $T_s = T_v$, whence

$n_{1/2} = (R_{\infty}s^{(n)} - s^{(v)}) / q^{(n)}$ (5.7)

where $R_{\infty} = (r_{\infty v} / r_{\infty s})$ is the ratio of the asymptotic performance of the vector and scalar units. An example of such a comparison is given in figure 5.3(a) for the problem of summing a set of numbers.

# (vii) Variation of $r_{\infty}$, $n_{1/2}$

For simplicity, the derivation of the $n_{1/2}$ method of algorithm analysis given above is based on the assumption that the two parameters $(r_{\infty}, n_{1/2})$ may be