where

```
\tilde{r}_{\infty} = r_{\infty}^a, \quad f_{1/2} = r_{\infty}^a / r_{\infty}^m \quad \text{and} \quad x = f/f_{1/2}.
```

Thus the ratio x determines the extent to which the average performance of the combined arithmetic pipeline and memory approaches asymptotically that of the arithmetic pipeline alone. The peak performance \(\tilde{r}_{\infty}\) is defined as the performance in the limit \(f \to \infty\), and is equal in this model to \(r_{\infty}^a\). Equation (1.21b) shows that the manner in which this asymptote is reached is identical to the way the average performance of a single pipeline, \(r\), approaches its asymptote, \(r_{\infty}\), as a function of vector length \(n\), namely like the pipeline function pipe(x) (see equation (1.9a) and figure 1.16). Hence, in analogy to \(n_{1/2}\), we introduce another parameter \(f_{1/2}\) (the 'half-performance intensity') which is the value of \(f\) required to achieve half the peak performance. The parameter \(f_{1/2}\) is a property of the computer hardware alone and provides a yardstick to which the computational intensity, \(f\) (which is a function of the algorithm and application alone), should be compared in order to estimate the average performance, \(r_{\infty}\). If \(f = f_{1/2}\), then the average performance is half the maximum possible (as with \(n_{1/2}\)); but if we require 90% of the maximum performance (\(0.9r_{\infty}^a\)) then we need \(f = 9 f_{1/2}\). Equation (1.21c) shows how the \(n_{1/2}\) of the combined memory and arithmetic pipeline varies from that of the memory for small \(f\) to that of the arithmetic pipeline for large \(f\). Figures 1.21(a) and (b) show measurements of \(f_{1/2}\) for an FPS 164 linked by a channel to an IBM 4381 host (Hockney 1987c). Similar measurements have also been reported for the FPS 5000 (Curington and Hockney 1986).

The value of \(f_{1/2}\) is determined by plotting \(f/r_{\infty}\) versus \(f\), which should be approximately linear. The inverse slope of the best straight line is \(\tilde{r}_{\infty}\) and the negative intercept with the \(f\) axis is \(f_{1/2}\), because rearranging equation (1.21b) we have

```
\(f/r_{\infty} = \tilde{r}_{\infty}^{-1}(f + f_{1/2}).\) (1.21d)
```

If, on the other hand, memory transfers may take place at the same time as the arithmetic pipeline performs arithmetic, it is possible to overlap memory transfer with arithmetic. In this case, a different functional form arises which we define as the knee function. This is the truncated ramp function

```
\(\text{knee}(x) = \left\{ \begin{array}{ll} x & \text{if } x \leqslant 1 \\ 1 & \text{if } x \geqslant 1. \end{array} \right.\) (1.22a)
```

The performance of the combined pipelines with memory transfer overlap is then

```
\(r_{\infty} = \tilde{r}_{\infty} \text{knee}(0.5 f/f_{1/2})\) (1.22b)
```