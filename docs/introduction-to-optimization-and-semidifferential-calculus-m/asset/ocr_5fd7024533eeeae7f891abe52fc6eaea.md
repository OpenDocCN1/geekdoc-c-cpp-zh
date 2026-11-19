and the Fenchel-Legendre bitransform is the function

```
$x^{**} \mapsto f^{**}(x^{**}) \stackrel{\text{def}}{=} (f^*)^*(x^{**}) = \sup_{x^* \in \mathbb{R}^n} \{x^* \cdot x^{**} - f^*(x^*)\} : \mathbb{R}^n \to \overline{\mathbb{R}}.$ (9.20)
```

R. T. ROCKAFELLAR [1, Chapter 5] uses the terminology *conjugate function* for the transform $f^*$ of a convex function $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$.

By Theorem 9.2, it is readily seen that $f = f^{**}$ when $f$ is convex lsc.

It is useful to review some of the main properties of the transform and the bitransform of functions that are not necessarily convex and lsc.

# **Theorem 9.4.** Let $f : \mathbb{R}^n \to \overline{\mathbb{R}}$.

+   (i) If $f \equiv +\infty$, then $f^* \equiv -\infty$ 18 and $f^{**} \equiv +\infty$.

+   (ii) If there exists $\hat{x} \in \mathbb{R}^n$ such that $f(\hat{x}) < +\infty$, then $f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ and $f^*$ is *convex lsc*.

+   (iii) If there exists $\hat{y} \in \mathbb{R}^n$ such that $f(\hat{y}) = -\infty$, then $f^* \equiv +\infty$ and $f^{**} \equiv -\infty$.

+   (iv) If $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ is convex lsc, then $f^{**} = f$. $f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ is convex lsc, and

```
$\text{ri}(\text{dom } f) \neq \emptyset \Leftrightarrow \text{dom } f \neq \emptyset \Leftrightarrow \text{dom } f^* \neq \emptyset \Leftrightarrow \text{ri}(\text{dom } f^*) \neq \emptyset.$
```

Proof. If $f$ is convex lsc, then, by Theorem 9.2, $f^{**} = f$ and $\text{dom } f^{**} = \text{dom } f$.

+   (i) By definition.

+   (ii) Since there exists $\hat{x} \in \mathbb{R}^n$ such that $f(\hat{x}) < +\infty$, we have

```
$\forall p \in \mathbb{R}^n, \quad f^*(p) = \sup_{x \in \mathbb{R}^n} p \cdot x - f(x) \ge p \cdot \hat{x} - f(\hat{x}) > -\infty$
```

and $f^* : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$. As for the convexity, by definition, for all $\lambda \in ]0, 1[$

```
$(\lambda x_1^* + (1-\lambda)x_2^*) \cdot x - f(x) = \lambda \left(x_1^* \cdot x - f(x)\right) + (1-\lambda) \left(x_2^* \cdot x - f(x)\right)$
$\le \lambda f^*(x_1^*) + (1-\lambda) f^*(x_2^*)$
$\Rightarrow f^*(\lambda x_1^* + (1-\lambda)x_2^*) \le \lambda f^*(x_1^*) + (1-\lambda) f^*(x_2^*)$
```

since $f^*(x^*)$ either is finite or $+\infty$. Therefore $f^*$ is convex.

To establish the lower semicontinuity at $p \in \mathbb{R}^n$ let $h < f^*(p)$. As $f^*(p) > -\infty$, by definition of the supremum, there exists $\hat{x} \in \mathbb{R}^n$ such that

```
$f^*(p) \ge \hat{x} \cdot p - f(\hat{x}) > h.$
```

If $\hat{x} \neq 0$, then

```
$f^*(q) \ge \hat{x} \cdot q - f(\hat{x}) = \hat{x} \cdot (q-p) + \hat{x} \cdot p - f(\hat{x}) \ge -\|q-p\| \|\hat{x}\| + \hat{x} \cdot p - f(\hat{x}) > h$
```