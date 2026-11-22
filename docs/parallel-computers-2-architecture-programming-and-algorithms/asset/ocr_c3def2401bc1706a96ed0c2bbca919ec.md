![](bbox=[0.19, 0.1, 0.81, 0.4])

FIGURE 5.117 The regions of the $(n, m/n_{1/2})$ plane in which either the (A + B) scheme or the PARAFT algorithm has the higher performance when applied in parallel to $m$ fast Fourier transforms each of length $n$. When $m = 1$ the graph applies to the selection of the best algorithm for a single transform.

basis are shown in figure 5.17 (with m = 1). The above considerations apply accurately to pipelined computers and to processor arrays in an average sense (see §13.3). Other alternatives exist, and Jesshope (1980a) has shown that a combination of the two methods is advantageous on processor arrays when the transform length exceeds the array size. In this case the length of the transform is successively halved using the A + B scheme, until the transfer length is less than the array size. At this stage the PARAFT algorithm is used to complete the transform.

If faced with the problem of calculating m independent transforms each of length n, the approach will depend on the amount of parallelism desired. We first consider the methods which have the maximum parallelism and compare the performance of the A + B scheme and PARAFT when applied in parallel across the m transforms. These methods are suitable for machines with large natural parallelism, for example the CYBER 205 and the ICL DAP. The execution times will be proportional to

```
$t_{(A+B)_{par}} = 20n_{1/2}(\sqrt{n-1}) + 5mn \log_2 n, \quad (5.99a)
$t_{\text{PARAFT}_{par}} = 8(n_{1/2} + mn) \log_2 n. \quad (5.99b)
```

Compared with equation (5.4b) these have average vector lengths of