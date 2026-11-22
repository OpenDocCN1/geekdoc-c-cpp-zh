where, for equally spaced data, the coefficients can be evaluated by

```
A_0 = \frac{\Sigma y}{N}

A_j = \frac{2}{N} \Sigma y \cos(j \omega_0 t)
B_j = \frac{2}{N} \Sigma y \sin(j \omega_0 t)
\} \quad j = 1, 2, ..., m
```

Although these relationships can be used to fit data in the regression sense (that is, \(N > 2m + 1\)), an alternative application is to employ them for interpolation or collocation—that is, to use them for the case where the number of unknowns, \(2m + 1\), is equal to the number of data points, \(N\). This is the approach used in the continuous Fourier series, as described next.

# 19.2 CONTINUOUS FOURIER SERIES

In the course of studying heat-flow problems, Fourier showed that an arbitrary periodic function can be represented by an infinite series of sinusoids of harmonically related frequencies. For a function with period \(T\), a continuous Fourier series can be written¹

```
f(t) = a_0 + a_1 \cos(\omega_0 t) + b_1 \sin(\omega_0 t) + a_2 \cos(2\omega_0 t) + b_2 \sin(2\omega_0 t) + \cdots
```

or more concisely,

```
f(t) = a_0 + \sum_{k=1}^{\infty} [a_k \cos(k\omega_0 t) + b_k \sin(k\omega_0 t)] \quad \text{(19.17)}
```

where \(\omega_0 = 2\pi/T\) is called the fundamental frequency and its constant multiples \(2\omega_0, 3\omega_0\), etc., are called harmonics. Thus, Eq. (19.17) expresses \(f(t)\) as a linear combination of the basis functions: 1, \(\cos(\omega_0 t)\), \(\sin(\omega_0 t)\), \(\cos(2\omega_0 t)\), \(\sin(2\omega_0 t)\), \(\cdots\).

As described in Box 19.1, the coefficients of Eq. (19.17) can be computed via

```
a_k = \frac{2}{T} \int_0^T f(t) \cos(k\omega_0 t) \, dt \quad \text{(19.18)}
```

and

```
b_k = \frac{2}{T} \int_0^T f(t) \sin(k\omega_0 t) \, dt \quad \text{(19.19)}
```

for \(k = 1, 2, \dots\) and

```
a_0 = \frac{1}{T} \int_0^T f(t) \, dt \quad \text{(19.20)}
```

¹The existence of the Fourier series is predicated on the Dirichlet conditions. These specify that the periodic function have a finite number of maxima and minima and that there be a finite number of jump discontinuities. In general, all physically derived periodic functions satisfy these conditions.