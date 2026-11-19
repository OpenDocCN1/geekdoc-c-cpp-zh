We can summarize these results as follows:

Either $[T]_{ST} = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ or $[T]_{ST} = \begin{bmatrix} a & b \\ b & -a \end{bmatrix}$.

Notice that a matrix of either form listed above is orthogonal (check that $A^T A = I$) and so (by Corollary 5.1) we have the complete list of all orthogonal linear operators on $\mathbb{R}^2$. Notice also that

$\left| \begin{matrix} a & -b \\ b & a \end{matrix} \right| = 1$ while $\left| \begin{matrix} a & b \\ b & -a \end{matrix} \right| = -1$,

since $a^2 + b^2 = 1$. In addition $a^2 + b^2 = 1$ implies that $[a, b]$ lies on the unit circle, and so we can find $0 \le \theta < 2\pi$ such that $a = \cos \theta$ and $b = \sin \theta$. Hence,

Either $[T]_{ST} = \begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix}$ or $[T]_{ST} = \begin{bmatrix} \cos \theta & \sin \theta \\ \sin \theta & -\cos \theta \end{bmatrix}$.

Let's call these matrices Type I and Type II (respectively). We will now obtain a geometric interpretation of each of these two operators. We show now that the Type I matrices correspond to a counter-clockwise rotation of $\mathbb{R}^2$ through an angle of $\theta$. Indeed, for any $v = [a, b] \in \mathbb{R}^2$, the smaller angle between $v$ and $T(v)$ is

\cos^{-1} \left( \frac{v \cdot T(v)}{|v| |T(v)|} \right) = \cos^{-1} \left( \frac{v \cdot T(v)}{|v|^2} \right)
= \cos^{-1} \left( \frac{[a, b] \cdot \begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix}}{|v|^2} \right)
= \cos^{-1} \left( \frac{[a, b] \cdot [a \cos \theta - b \sin \theta, a \sin \theta + b \cos \theta]}{a^2 + b^2} \right)
= \cos^{-1} \left( \frac{(a^2 + b^2) \cos \theta}{a^2 + b^2} \right) = \cos^{-1} (\cos \theta) = \begin{cases} \theta, & \text{if } 0 \le \theta \le \pi \\ 2\pi - \theta, & \text{if } \pi < \theta < 2\pi \end{cases}

We remark that in Appendix B we show that the matrix representation of any linear operator which rotates $\mathbb{R}^2$ counter-clockwise through an angle of $\theta$ has this very form

$\begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix}$.

We show now that the matrices of Type II correspond to a reflection of $\mathbb{R}^2$ across