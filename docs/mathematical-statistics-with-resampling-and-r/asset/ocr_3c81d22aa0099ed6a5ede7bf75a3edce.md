![](bbox=[0.29, 0.09, 0.72, 0.34])

FIGURE 11.7 Prior and posterior densities for Pew survey example.

In one run of this simulation, we find that the estimated mean of the posterior distribution is 0.643, with density shown in Figure 11.7.

We may draw random variables from any distribution, not just the uniform distribution.

# GENERAL MONTE CARLO INTEGRATION

Suppose that an integral can be written in the form

```
\(\int_C h(x)f(x)dx = \text{E}[h(X)], \quad (11.13)\)
```

where \(f\) is a density with \(f(x) > 0\) over \(C\) and zero elsewhere, and that the integral exists and is finite. Then, we can estimate \(\text{E}[h(X)]\) by generating \(X_1, X_2, \dots, X_n\) i.i.d. from a distribution with pdf \(f\) and using the sample mean

```
\(\frac{1}{N} \sum_{i=1}^N h(X_i). \quad (11.14)\)
```

We leave the verification of this as an exercise (Exercise 9).

We may need to do a bit of manipulation to express a problem in the form required by Equation 11.13. For example, to integrate \(\int_C f(x)dx\), choose a density \(f\) with the proper domain and, then let \(h(x) = r(x)/f(x)\). For example, to integrate \(\int_0^\infty \sin(x^2) \exp(-x^2) dx\), we may choose an exponential distribution \(f(x) = \exp(-x)\) and then let \(h(x) = \sin(x^2) \exp(-x^2 + 1)\).

Or, suppose the integral appears to be in the proper form, but with the wrong domain, for example, \(\int_0^\infty x^2 \exp(-x)\) looks like \(h(x) = x^2\) and \(f = \exp(-x)I(x > 0)\)