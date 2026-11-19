# Theorem 4.4 Let $f : X \longrightarrow Y$ be a function from a set $X$ to a set $Y$.

+   i. $f$ has an inverse iff $f$ is one-to-one and maps onto $Y$.
+   ii. If $f$ has an inverse, then it has exactly one.
+   iii. If $f$ has an inverse, then the inverse is also one-to-one and maps onto $X$.
+   iv. If $f_1$ has inverse $g_1$ and $f_2$ has inverse $g_2$, then $f_1 \circ f_2$ has an inverse, namely $g_2 \circ g_1$.

Proof 4.8 To prove i, first we assume that $f$ has an inverse $g$. We show $f$ is one-to-one. We have to resort to the original definition of one-to-one, since $f$ is not assumed to be a linear transformation. For $x_1, x_2 \in X$, if $f(x_1) = f(x_2)$, then $g(f(x_1)) = g(f(x_2))$, i.e. $(g \circ f)(x_1) = (g \circ f)(x_2)$. By definition of inverse, this equation reduces to $x_1 = x_2$, and we have proved that $f$ is one-to-one. To show that $f$ maps onto $Y$, take any $y \in Y$. We have to find an $x \in X$ such that $f(x) = y$. The element $x = g(y)$ does the trick, since $f(g(y)) = (f \circ g)(y) = y$.

Now assume that $f$ is one-to-one and maps onto $Y$. Define a function $g : Y \longrightarrow X$ as follows: For $y \in Y$ find the unique $x \in X$ such that $f(x) = y$ (such an $x$ exists, since $f$ maps onto $Y$, and it is unique, since $f$ is one-to-one). We then define $g(y) = x$ (i.e. the $x$ that we found above). We prove that this $g$ is the inverse of $f$. First, for any $y \in Y$, we have $(f \circ g)(y) = f(g(y)) = f(x) = y$. Second, take any $x \in X$. Set $y = f(x)$. Note that by definition of $g$, we have that $g(y) = x$. Hence, $(g \circ f)(x) = g(f(x)) = g(y) = x$.

To prove ii, suppose that $g_1$ and $g_2$ are inverses of $f$. We will show that $g_1 = g_2$ and so $f$ has only one inverse (if it exists). For any $y \in Y$, since $f$ is one-to-one and maps onto $Y$ there is a unique $x \in X$ such that $f(x) = y$. Then

$g_1(y) = g_1(f(x)) = (g_1 \circ f)(x) = x = (g_2 \circ f)(x) = g_2(f(x)) = g_2(y).$

We leave the proof of iii and iv as exercises.

Because of the fact that when an inverse exists there is only one, we can assign it notation without any confusion. The inverse of $f$ will be denoted by $f^{-1}$. Take note that this is simply notation and should not be taken literally as $1/f$.

# 4.4.2 Inverse

We now restate the definition of inverse in the context of linear transformations.

# Definition 4.7 Let $V$ and $W$ be vector spaces with $T \in L(V, W)$. The function $T^{-1} : W \longrightarrow V$ is the inverse of $T$, if $T^{-1} \circ T = 1_V$ and $T \circ T^{-1} = 1_W$. If $T$ is one-to-one and maps onto $W$ (or equivalently has an inverse), we say that $T$ is invertible.