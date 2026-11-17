where (6.65b) [(6.81d)] were used to prove (6.86c) [(6.86d)] in agreement with (6.67a). The lowest-order non-linear correction is:

\begin{align*}
\zeta_{4,1}(x) &= a_1 G^3 \int_0^x \sin^3(p\xi) d\xi \frac{G^3}{2} \int_0^x \sin(p\xi) [1 - \cos^2(p\xi)] d\xi \\
&= \frac{G^3}{2p} \left[ 1 - \cos(px) + \frac{1}{3} [\cos^3(px) - 1] \right] \\
&= \frac{G^3}{6p} \left\{ 2 - \cos(px) [3 - \cos^2(px)] \right\} \\
&= \frac{G^3}{12p} \left\{ 4 - \cos(px) [5 - \cos(2px)] \right\} \\
&= \frac{G^3}{24p} \left[ 8 - 9 \cos(px) + \cos(3px) \right] \\
&= \frac{G^3}{12p} \left[ 9 \sin^3\left(\frac{px}{2}\right) - \sin^2\left(\frac{3px}{2}\right) \right],
\end{align*}

where (6.83b; II.5.61c; II.5.88a) were used.

The two lowest order terms in (6.85a, b) have been evaluated explicitly in (6.86a-e) and (6.87a-g) corresponding to the lowest-order non-linear approximation (6.23a) and (6.28a). To estimate the error of the approximation the higher order terms in (6.85b) may be considered. The expansion of the odd power of sine (II.5.79b) \(\equiv\) (6.88) as sum of sines of multiple angles is used to explicitly evaluate the \(m\)-th order:

\(\sin^{2m+1}(p\xi) = (-)^m 2^{-2m} \sum_{j=0}^m (-)^j \binom{2m+1}{j} \sin[(2m-2j+1)p\xi];\)

substituting (6.88) in the m-th order non-linear correction (6.85b) leads to:

\begin{align*}
\zeta_{4,m}(x) &= a_m G^{2m+1} \int_0^x \sin^{2m+1}(p\xi) d\xi \\
&= \frac{a_m}{p} G^{2m+1} (-)^m 2^{-2m} \sum_{j=0}^m (-)^j \binom{2m+1}{j} \frac{1 - \cos[(2m-2j+1)px]}{2m-2j+1} \\
&= \frac{a_m}{p} G^{2m+1} (-)^m 2^{1-2m} \sum_{j=0}^m \frac{(-)^j}{2m-2j+1} \binom{2m+1}{j} \sin^2 \left[ \left(m-j+\frac{1}{2}\right) px \right];
\end{align*}