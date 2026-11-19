But

```
f(\hat{x}_\alpha) + \frac{\|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}
= \alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} + \frac{(\hat{x}_\alpha - y) \cdot (y - x)}{f(\hat{x}_\alpha) - \alpha}.
```

If there exists \(\alpha < f(\hat{x})\) such that

```
\alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} \ge \mu,
```

choose

```
\ell(x) \stackrel{\text{def}}{=} \mu + \frac{(\hat{x}_\alpha - y) \cdot y - x}{f(\hat{x}_\alpha) - \alpha}
```

to get \(f(x) \ge \ell(x)\) for all \(x\) and \(\ell(y) = \mu\).

Finally, proceed by contradiction. Assume that for all \(\alpha < f(\hat{x})\), we have

```
\alpha + \frac{|f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2}{f(\hat{x}_\alpha) - \alpha} < \mu.
```

Recalling that \(f(\hat{x}) \ge f(\hat{x}_\alpha)\), we get the following inequality:

```
0 \le |f(\hat{x}_\alpha) - \alpha|^2 + \|\hat{x}_\alpha - y\|^2 < (\mu - \alpha)(f(\hat{x}_\alpha) - \alpha) \le (\mu - \alpha)(f(\hat{x}) - \alpha)
```

since \(\mu - \alpha = (\mu - \hat{\lambda}) + (\hat{\lambda} - f(\hat{x})) + (f(\hat{x}) - \alpha) > 0\). As \(\alpha \to f(\hat{x})\), this yields

```
(\hat{x}_\alpha, f(\hat{x}_\alpha)) \to (y, f(\hat{x})) \notin \text{epi } f.
```

Since \((\hat{x}_\alpha, f(\hat{x}_\alpha)) \in \text{epi } f\), this contradicts the fact that epi \(f\) is closed.

# 9.2 Fenchel-Legendre Transform

Expression (9.5) in Theorem 9.2 exhibits a famous transform in physics and mechanics that is related to duality in optimization.

# Definition 9.1.

The Fenchel-Legendre transform 16 17 of \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) is the function

```
x^* \mapsto f^*(x^*) \stackrel{\text{def}}{=} \sup_{y \in \mathbb{R}^n} \{ y \cdot x^* - f(y) \} : \mathbb{R}^n \to \overline{\mathbb{R}}
```