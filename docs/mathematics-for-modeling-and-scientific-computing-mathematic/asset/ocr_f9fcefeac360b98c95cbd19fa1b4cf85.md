# 1.2.3. Analysis of explicit and implicit Euler schemes

Consistency analysis involves successive derivatives of the solution $t \to y(t)$ of [1.1] and uses Taylor developments taken up to convenient order. Recall that given a second member $f$ that is Lipschitz continuous in the state variable, the Picard-Lindelöf theorem ensures that the maximal solution has only $C^1$ regularity. Therefore, consistency analysis should be accompanied by additional regularity assumptions.

**THEOREM 1.10 (Taylor's Formula With Integral Remainder).-** Let $t \mapsto y(t)$ be a $C^n$ function, with $n \ge 1$. Then, for every $k \in \{1, ..., n\}$, we have

$y(t+h) = \sum_{k=0}^{k-1} \frac{y^{(k)}(t) h^k}{k!} + \int_0^1 y^{(k)}(t+sh) h^k \frac{(1-s)^{k-1}}{(k-1)!} \, ds.$

**PROOF-** This theorem can be proved very easily using induction and integration by parts. Indeed, for $k=1$, it is true that

$y(t+h) - y(t) = \int_0^1 \frac{d}{ds} (y(t+sh)) \, ds = \int_0^1 y'(t+sh) h \, ds.$

Suppose that the relation holds for all $k \in \{1, ..., n-1\}$. We integrate the remainder term using integration by parts

$$\int_0^1 \frac{y^{(k)}(t+sh) h^k}{(k-1)!} \frac{(1-s)^{k-1}}{1} \, ds = \left[ \frac{y^{(k)}(t+sh) h^k}{(k-1)!} \frac{(1-s)^k}{k} \right]_0^1 = :F(s) \dots = F(s)$$ $$+ \int_0^1 y^{(k+1)}(t+sh) h^{k+1} \frac{(1-s)^k}{k!} \, ds = :F(s) E(s) \dots = -G(s)$$ $$= y^{(k)}(t) \frac{h^k}{k!} + \int_0^1 y^{(k+1)}(t+sh) h^{k+1} \frac{(1-s)^k}{k!} \, ds,$$

This enables us to extend the formula to $k+1$.

**LEMMA 1.2 -** Suppose that the solution $y$ of [1.1] is a function of class $C^2$ on $[0, T]$. The explicit and implicit Euler schemes are consistent of order 1.

**PROOF -** For the explicit Euler scheme, by manipulating Taylor's formula, we obtain

$|y(t_n + \Delta t) - y(t_n) - \Delta t f(t_n, y(t_n))|$$= |y'(t_n) \Delta t + \int_0^1 y''(t_n + s \Delta t) \Delta t^2 (1-s) \, ds - \Delta t f(t_n, y(t_n))| \le \frac{\|y''\|_\infty}{2} \Delta t^2.$