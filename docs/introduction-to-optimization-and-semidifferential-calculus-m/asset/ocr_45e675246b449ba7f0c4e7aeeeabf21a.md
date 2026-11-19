# ## 5.3 Growth Property at Infinity

A simple condition to ensure that a function has a bounded lower section in an unbounded $U$ is that the function goes to $+\infty$ as the norm of $\|x\|$ tends to infinity.

# ### Definition 5.2

Let $U, \varnothing \neq U \subset \mathbb{R}^n$, be unbounded in $\mathbb{R}^n$. The function $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ has the *growth property* in $U$ if

\(\lim_{x \in U, \|x\| \to \infty} f(x) = +\infty.\)

# ### Theorem 5.4

Let $U, \varnothing \neq U \subset \mathbb{R}^n$, be unbounded. If $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ has *the growth property* in $U$, then it has a nonempty lower section in $U$.

Proof. We show that there exists a $k \in \mathbb{R}$ such that the lower section $F_k = \{x \in U : f(x) \le k\}$ is nonempty and bounded. By definition, $U = \cup_{k \in \mathbb{R}} F_k$ and as $U \neq \varnothing$, $\exists k \in \mathbb{R}$ such that $F_k \neq \varnothing$. By the growth property,

\(\exists R(k) > 0 \text{ such that } \forall x \in U \text{ and } \|x\| > R(k), \quad f(x) > k.\)

As a result,

\(F_k = \{x \in U : f(x) \le k\} \subset \{x \in U : \|x\| \le R(k)\}\)

and $F_k$ is nonempty and bounded.

Consider a few generic examples.

# ### Example 5.4

The functions $f(x) = |x|$ and $f(x) = x^2$ have the growth property in $\mathbb{R}$.

# ### Example 5.5

The function $f(x) = x - b$ does not have the growth property in $\mathbb{R}$. Pick a sequence $x_n = -n$ of positive integers $n$ going to infinity.

# ### Example 5.6

The function $f(x) = \sin x + (1+x)^2$ has the growth property in $\mathbb{R}$. Indeed

\(f(x) \ge -1 + (1+x)^2 = x^2 - 2x \to +\infty\)

as $|x| \to \infty$.

# ### Example 5.7

Consider the function

\(f(x_1, x_2) = (x_1 + x_2)^2.\)

$f$ does not have the growth property in $\mathbb{R}^2$: pick the sequence $((n, -n)), n \ge 1$,

\(f(n, -n) = (n - n)^2 = 0 \neq +\infty.\)

However, $f$ has the growth property in

\(U = \{(x_1, 0) : x_1 \in \mathbb{R}\}\)