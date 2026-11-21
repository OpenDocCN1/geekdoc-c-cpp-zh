+   10. Estimate \(\int_{-\infty}^{\infty} e^{-x^4/2} dx\) using the design distribution \(g(x) = (1/\sqrt{2\pi})e^{-x^2/2}\), the pdf for the standard normal distribution.

+   11. A computer algebra system gives the estimate \(\int_0^\infty \ln(1+x)e^{-x} dx = 0.596347\).
+   
+   (a) Compute an estimate of the integral and a confidence interval for the estimate using the pdf of the chi-square distribution with 3 degrees of freedom as the importance function. Use the commands `rchisq` and `dchisq` for obtaining random values and density values, respectively, for the chi-square distribution.
+   
+   (b) Compute an estimate of the integral and a confidence interval for the estimate, using the pdf of the exponential distribution with \(\lambda = 1/2\). Use the commands `rexp` and `dexp` for obtaining random values and density values, respectively, for the exponential distribution.
+   
+   (c) Write the integral in the form \(\int_0^\infty h(x)f(x)dx\); graph both \(h\) functions on one set of axes over the range \((0, 10)\).
+   
+   (d) Which of the two \(f\) gives more accurate estimates? Explain why based on the graph.

+   12. In importance sampling, \((1/N) \sum_{i=1}^N w(X_i)\) is in general not equal to 1. However, it may be equal to 1 on average.
+   
+   (a) Show that if \(g(x) > 0\) whenever \(f(x) > 0\), then \((1/N) \sum_{i=1}^N w(X_i) = 1\).
+   
+   (b) In one example in this chapter, this condition was not met; discuss what happened to \((1/N) \sum_{i=1}^N w(X_i)\) in that example.

+   13. For estimating a probability \(P(A) = \int_A f(x) dx = \int h(x)f(x) dx\) with \(h(x) = 1\) if \(x \in A\) and 0 otherwise, show that if \(g(x) \propto |h(x) - P(A)|f(x)\), then \(g\) has 50% of its probability on each of \(A\) and its complement. This \(g\) is \(g^*_\text{ratio}\), the optimal design for the ratio estimate; this implies that the optimal design samples equally from successes and failures.