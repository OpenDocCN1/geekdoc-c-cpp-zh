Hence,

\([T]_{ST_1}^{T_2} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}\)

Notice that since $[T]_{ST_1}^{T_2} = -2 \neq 0$, we know that $[T]_{ST_1}^{T_2}$ is invertible, and so by Theorem 4.5.iii, $T$ is invertible. Thus we have the assurance that $T^{-1}$ does indeed exist. By Theorem 4.5.ii,

\([T^{-1}]_{ST_2}^{ST_1} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}^{-1} = \begin{bmatrix} -1/-2 & -1/-2 \\ -1/-2 & 1/-2 \end{bmatrix} = \begin{bmatrix} 1/2 & 1/2 \\ 1/2 & -1/2 \end{bmatrix}\)

Since now we have a matrix representation for $T^{-1}$, we can find the formula for $T^{-1}$. This matrix tells us that

\(T^{-1} \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} = (1/2)(1) + (1/2)(x) = \frac{1}{2} + \frac{1}{2}x\)
\(T^{-1} \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} = (1/2)(1) + (-1/2)(x) = \frac{1}{2} - \frac{1}{2}x.\)

Therefore,

\(T^{-1} \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = a(\frac{1}{2} + \frac{1}{2}x) + b(\frac{1}{2} - \frac{1}{2}x) = (\frac{a+b}{2}) + (\frac{a-b}{2})x.\)

Observe that having used standard bases, we avoided the step of finding the coordinates of an arbitrary vector in $D_2$ with respect to $B_2$.

# 4.4.3 Isomorphism

We now introduce the notion of isomorphism, a topic found in a discussion of any algebraic structure. Informally, two vector spaces are isomorphic if they are in a sense identical in the way they behave. In other words, give or take a relabelling of the names of the vectors, they both act in the same way with regards to their two operations.

Example 4.23 Let's compare $\mathbb{R}^2$ and $P_1$. The vector $[a, b]$ in $\mathbb{R}^2$ looks a lot like the vector $a + bx$ in $P_1$. Furthermore, addition in both vector spaces look very similar.

\([a_1, b_1] + [a_2, b_2] = [a_1 + a_2, b_1 + b_2].\)
\((a_1 + b_1 x) + (a_2 + b_2 x) = (a_1 + a_2) + (b_1 + b_2)x.\)