But

```
\( f(\hat{x}) + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x) \n= \mu + \frac{\|f(\hat{x}) - \mu\|^2 + \|\hat{x} - y\|^2}{f(\hat{x}) - \mu} + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x). \) (9.10)
```

By choosing

```
\( \ell(x) \stackrel{\text{def}}{=} \mu + \frac{1}{f(\hat{x}) - \mu} (\hat{x} - y) \cdot (\hat{x} - x) \) (9.11)
```

we get \( f(y) = \mu, \ell(x) \ge \ell(x) \) for all \( x \in \text{dom } f \), and, a fortiori, for all \( x \in \mathbb{R}^n \setminus \text{dom } f \) since \( f(x) = +\infty \).

The second case is \( \hat{x} = \mu \). If \( y \in \text{dom } f \), then \( f(y) < +\infty \) and, from (9.8), we get

```
\( (\hat{x} - y) \cdot (y - \hat{x}) \ge 0 \) (9.12)
```

and hence \( \hat{x} = y \) that yields the contradiction \( (\hat{x}, y) = (y, y) \). Therefore \( f(y) = +\infty \). In this case the variational inequality (9.12) does not directly give the function \( \ell \). Getting it requires the auxiliary construction on the right-hand side of Figure 2.8. Associate with each \( \alpha < f(\hat{x}) \), the point \( (y, \alpha) \notin \text{epi } f \) for which there exists a unique point \( (\hat{x}_\alpha, \hat{\alpha}_\alpha) \in \text{epi } f \) such that \( \hat{\lambda}_\alpha \ge f(\hat{x}_\alpha) \) and

```
\( (\hat{x}_\alpha - y) \cdot (x - \hat{x}_\alpha) + (\hat{x}_\alpha - \alpha)(x - \hat{x}_\alpha) \ge 0, \quad \forall (x, \lambda) \in \text{epi } f. \) (9.13)
```

As before, choosing \( (x, \lambda) = (\hat{x}_\alpha, \lambda_\alpha + 1) \) yields \( \hat{\lambda}_\alpha \ge \alpha \). If \( \hat{x}_\alpha = x \), then from (9.13) and inequality (9.12) with \( x = \hat{x}_\alpha \), we get

```
\(\begin{aligned} 0 \le (\hat{x}_\alpha - y) \cdot (\hat{x} - \hat{x}_\alpha) &= -\|\hat{x}_\alpha - \hat{x}\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \\ \Rightarrow \|\hat{x}_\alpha - \hat{x}\|^2 \le (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \le 0 \Rightarrow \hat{x}_\alpha = \hat{x}. \end\aligned}\)
```

We then get the contradiction \( (\hat{x}, \alpha) = (\hat{x}_\alpha, \hat{\alpha}_\alpha) \in \text{epi } f \) since \( \alpha < f(\hat{x}) \).

In summary. For \( \hat{x} = \mu \), we have \( f(y) = +\infty \) and for all \( \alpha < f(\hat{x}) \) we get the strict inequality \( \hat{\lambda}_\alpha > \alpha \). By an argument similar to the previous one, \( \hat{x}_\alpha = f(\hat{x}_\alpha) \). Moreover, we get \( f(\hat{x}) \ge f(\hat{x}_\alpha) \) by choosing \( (x, \lambda) = (\hat{x}, f(\hat{x})) \) in (9.13) since

```
\(\begin{aligned} 0 \le (\hat{x}_\alpha - y) \cdot (\hat{x} - \hat{x}_\alpha) + (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \\ = -\|\hat{x} - \hat{x}_\alpha\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) + (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \\ \Rightarrow (f(\hat{x}_\alpha) - \alpha)(f(\hat{x}) - f(\hat{x}_\alpha)) \ge \|\hat{x} - \hat{x}_\alpha\|^2 + (\hat{x} - y) \cdot (\hat{x} - \hat{x}_\alpha) \ge 0 \\ \Rightarrow f(\hat{x}) - f(\hat{x}_\alpha) \ge 0 \end\aligned}\)
```

from inequality (9.12) with \( x = \hat{x}_\alpha \). Then, from (9.13) for all \( x \in \text{dom } f \),

```
\( f(x) \ge f(\hat{x}_\alpha) + \frac{(\hat{x}_\alpha - y) \cdot (\hat{x}_\alpha - x)}{f(\hat{x}_\alpha) - \alpha} = f(\hat{x}_\alpha) + \frac{\|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}. \)
```