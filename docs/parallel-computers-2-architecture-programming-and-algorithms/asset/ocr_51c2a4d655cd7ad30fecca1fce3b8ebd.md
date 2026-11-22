![](bbox=[0.22, 0.1, 0.78, 0.45])

FIGURE 5.7 Routing diagram for the serial cyclic reduction algorithm (SERICR) for \(n' = 8\). Rectangular boxes indicate the evaluation of equation (5.50) and the diamonds the evaluation of equation (5.51). The variables calculated are written inside the boxes with the notation \(\mathbf{p}_i = (a_i, b_i, c_i, k_i)\).

length of \(n_{1/2}\) is proportional to (i.e. omitting the common factor \(r_{00}^{-1}\))

\(t_{5.50} = 12 \sum_{l=1}^{\log_2(n')} (n_{1/2} + n'2^{-l} - 1)\) 
\(= 12[n' + n_{1/2} \log_2(n') - n_{1/2} - \log_2(n') - 1].\) (5.53a)

In these comparisons we will only keep terms of order \(n'\) and \(\log_2 n'\), hence for \(n_{1/2} > 1\) and \(\log_2 n' > 1\) approximately we have

\(t_{5.50} \simeq 12(n' + n_{1/2} \log_2 n').\) (5.53b)

The evaluation of equation (5.51) requires 5 operations with parallelism \(n'2^{-l}\) for \(l = \log_2 n', \dots, 2, 1\).

Hence

\(t_{5.51} = 5 \sum_{l=1}^{\log_2 n'} (n_{1/2} + n'2^{-l}),\) (5.54a) 
\(= 5[n' + n_{1/2} \log_2(n') - 1],\) (5.54b)