![](bbox=[0.31, 0.12, 0.69, 0.3])

FIGURE 7.49 Sinc function.

By selecting the size of the window \( s \) and the weighting function \( w \), we can attenuate high-frequency components in the image, and thus we can reduce aliasing. Fortunately, real scanners must take measurements over a finite region, called the **sampling aperture**; thus, some antialiasing takes place even if the user has no understanding of the aliasing problem.

# 7.12.2 Reconstruction

Suppose that we have an (infinite) set of samples, the members of which have been sampled at a rate greater than the Nyquist frequency. The reconstruction of a continuous function from the samples is based on part 2 of the Nyquist sampling theorem.

**Nyquist sampling theorem (part 2):** We can reconstruct a continuous function \( f(x) \) from its samples \( \{f_i\} \) by the formula

```
f(x) = \sum_{i=-\infty}^{\infty} f_i \text{sinc}(x - x_i).
```

The function sinc(x) (see Figure 7.49) is defined as

```
\text{sinc}(x) = \frac{\sin \pi x}{\pi x}.
```

The two-dimensional version of the reconstruction formula for a function \( f(x, y) \) with ideal samples \(\{f_{ij}\}\) is

```
f(x, y) = \sum_{i=-\infty}^{\infty} \sum_{j=-\infty}^{\infty} f_{ij} \text{sinc}(x - x_i) \text{sinc}(y - y_j).
```

These formulas follow from the fact that we can recover an unaliased function in the frequency domain by using a filter that is zero except in the interval \((-\xi_s/2, \xi_s/2)\)—a low-pass filter—to obtain a single replica from the infinite number