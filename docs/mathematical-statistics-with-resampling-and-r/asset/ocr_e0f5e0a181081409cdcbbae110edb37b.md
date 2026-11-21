Thus, the mean of $X$ is its first moment, and the variance of $X$ is its second central moment. In many situations, it is often easier to characterize distributions using moment generating functions (mgf).

# **Definition A.10** Let $X$ be a random variable with cdf $F$. The moment generating function (mgf) of $X$ is defined by
$$M(t) = E \left[ e^{tX} \right],$$
provided the expected value exists in a neighborhood of 0.

# **Example A.6** Let $X \sim \text{Binom}(n, p)$. Then
$$
\begin{aligned}
M(t) &= E \left[ e^{tX} \right] \\
&= \sum_{x=0}^n e^{tx} \binom{n}{x} p^x (1-p)^{n-x} \\
&= \sum_{x=0}^n \binom{n}{x} (e^t p)^x (1-p)^{n-x} \\
&= (e^t p + 1 - p)^n,
\end{aligned}
$$
which holds for all $t$.

# **Example A.7** Let $X \sim \text{Exp}(\lambda)$, with $\lambda > 0$. Then
$$
\begin{aligned}
M(t) &= E \left[ e^{tX} \right] \\
&= \int_0^\infty e^{tx} \lambda e^{-\lambda x} dx \\
&= \int_0^\infty \lambda e^{(t-\lambda)x} dx \\
&= \int_0^\infty \lambda e^{-u} \frac{1}{\lambda - t} du \quad \text{where } u = (t - \lambda)x \\
&= \frac{\lambda}{\lambda - t}.
\end{aligned}
$$
where $t < \lambda$.

We now state the result that explains the name given to $M(t)$.

# **Theorem A.12** Let $X$ be a random variable with mgf $M(t)$. Then
$$
\frac{d^n}{dt^n} M(t)|_{t=0} = E \left[ X^n \right].$$
That is, the $n$th moment of $X$ is the $n$th derivative of $M(t)$ evaluated at $t = 0$.