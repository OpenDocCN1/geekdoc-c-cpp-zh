we find that

```
\(\Phi = \sum_\alpha \left( \frac{Y_\alpha^2}{n p_\alpha} - 2 Y_\alpha + n p_\alpha \right)\)
\(= \frac{1}{n} \sum_\alpha \left( \frac{Y_\alpha^2}{p_\alpha} \right) - 2n + n = \frac{1}{n} \sum_\alpha \left( \frac{Y_\alpha^2}{p_\alpha} \right) - n .\)
```

\(\Phi\) characterizes our specific draw of pseudo-random numbers. We need to establish a reasonable value for \(\Phi\). If the experimentally measured value for \(\Phi\) is too small or too large, it is reasonable to suspect (and we are right to do so with a given probability) that the random number generator has some flaws, and does not faithfully represent the probability distribution we want to reproduce. First of all, remember that the degrees of freedom of the problem is

```
\(\nu \equiv K - 1\)
```

(a degree of freedom is constrained: \(\sum_\alpha Y_\alpha = n\), and given \(Y_2, \dots, Y_n\) we also know \(Y_1\)). It can be proven that (see for example [Abramowitz and Stegun (1965)]) \(\Phi\) follows the \(\chi^2\) distribution with \(\nu\) degrees of freedom. The probability \(P(\chi^2, \nu)\) that \(\Phi \le x^2\) is

```
\(P(\chi^2, \nu) = \frac{\int_0^{x^2} t^{\frac{\nu}{2}-1} e^{-\frac{t}{2}} dt}{2^{\frac{\nu}{2}} \Gamma\left(\frac{\nu}{2}\right)}, \quad 0 \le \chi^2 < \infty , \quad (11.4)\)
```

where \(\Gamma\) is Euler Gamma function. In Table 11.2 we report the values of \(\chi^2\) corresponding to the various choices of \(\nu\) (first column) and the probability \(P(\chi^2, \nu)\) (first row). The integral of the formula (11.4) cannot be calculated analytically. It is evaluated with numeric integration methods discussed in Chapter 8. Table 11.2 tells us that (due to the random fluctuations) the quantity \(\Phi\) is larger than the value indicated in a given position with the probability \(P\) given in the first row. For example, for 20 degrees of freedom, \(\Phi\) is larger than 28.41 only in average one time over ten. Knuth [Knuth (1969)] tells us we can make the following statements:

+   - the generator is **obviously inaccurate** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.99 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.01;
+   - the generator is **suspect** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.95 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.05;
+   - the generator is **slightly suspect** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.90 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.10.