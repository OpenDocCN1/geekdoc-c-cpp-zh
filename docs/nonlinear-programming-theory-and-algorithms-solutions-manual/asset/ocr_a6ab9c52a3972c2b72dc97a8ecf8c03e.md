$S_1 - S_2 = \{(x_1, x_2) : -1 \le x_1 \le 0, -2 \le x_2 \le -1\}.$

**2.1.2** Let $S = S_1 + S_2$. Consider any $y, z \in S$, and any $\lambda \in (0, 1)$ such that $y = y_1 + y_2$ and $z = z_1 + z_2$, with $\{y_1, z_1\} \subseteq S_1$ and $\{y_2, z_2\} \subseteq S_2$. Then $\lambda y + (1 - \lambda)z = \lambda y_1 + \lambda y_2 + (1 - \lambda)z_1 + (1 - \lambda)z_2$. Since both sets $S_1$ and $S_2$ are convex, we have $\lambda y_i + (1 - \lambda)z_i \in S_i, i = 1, 2$. Therefore, $\lambda y + (1 - \lambda)z$ is still a sum of a vector from $S_1$ and a vector from $S_2$, and so it is in $S$. Thus $S$ is a convex set.

Consider the following example, where $S_1$ and $S_2$ are closed, and convex.

![](bbox=[0.3, 0.34, 0.7, 0.52])

Let $x_n = y_n + z_n$, for the sequences $\{y_n\}$ and $\{z_n\}$ shown in the figure, where $\{y_n\} \subseteq S_1$, and $\{z_n\} \subseteq S_2$. Then $\{x_n\} \to 0$ where $x_n \in S, \forall n$, but $0 \notin S$. Thus $S$ is not closed.

Next, we show that if $S_1$ is compact and $S_2$ is closed, then $S$ is closed. Consider a convergent sequence $\{x_n\}$ of points from $S$, and let $x$ denote its limit. By definition, $x_n = y_n + z_n$, where for each $n, y_n \in S_1$ and $z_n \in S_2$. Since $\{y_n\}$ is a sequence of points from a compact set, it must be bounded, and hence it has a convergent subsequence. For notational simplicity and without loss of generality, assume that the sequence $\{y_n\}$ itself is convergent, and let $y$ denote its limit. Hence, $y \in S_1$. This result taken together with the convergence of the sequence $\{x_n\}$ implies that $\{z_n\}$ is convergent to $z$, say. The limit, $z$, of $\{z_n\}$ must be in $S_2$, since $S_2$ is a closed set. Thus, $x = y + z$, where $y \in S_1$ and $z \in S_2$, and therefore, $x \in S$. This completes the proof. $\square$