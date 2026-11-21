For the direction-finding map $D(x)$ described in Part (b), we obtain using this same example that

```
$D(x^k) = d^k = \frac{1}{\sqrt{5}}[-1 \ 2], \{x^k, d^k\} \to (\bar{x}, \bar{d}), \text{ where } \bar{x} = [0 \ 1]$
```

and $\bar{d} = \frac{1}{\sqrt{5}}[-1 \ 2]$, but $D(\bar{x}) = [-1 \ 0] \neq \bar{d}$. Hence, in this case as well, the direction-finding map is not closed.

+   c. For example, for Part (b), see the counterexample given in Example 10.2.3.

10.9 Let P denote the original problem and let DF denote the given direction-finding problem. First of all, note that $d = 0$ with objective value equal to zero is a feasible solution to Problem DF and that the feasible region of Problem DF is bounded since $\|d\|_\infty \le 1$. Hence, Problem DF has an optimum with a nonpositive optimal objective value. Furthermore, $d$ is an improving feasible direction at $x$ if and only if

```
$\nabla f(x)^t d < 0 \text{ and } \nabla g_i(x)^t d \le 0, \forall i \in I, \quad (1)$
```

because $\nabla f(x)^t d < 0 \Rightarrow f(x + \lambda d) < f(x), \forall 0 \le \lambda \le \delta, \text{ for some } \delta > 0, \text{ by the differentiability of } f, \text{ and because for each } i \in I, \text{ we have that}$

```
$\nabla g_i(x)^t d \le 0 \Rightarrow g_i(x + \lambda d) \le g_i(x), \forall \lambda \ge 0,$
```

by the pseudoconcavity of g at x.

Consequently, if the optimal objective value of Problem DF (denoted $v^*$) is zero, then there does not exist any improving feasible direction at x, for else, (1) would have a solution, which by scaling d so that $\|d\|_\infty \le 1$, would yield a feasible solution to DF with a negative objective value, thus contradicting that $v^* = 0$. On the other hand, if $v^* < 0$, then the optimal solution $d^*$ to Problem DF satisfies (1) and hence yields an improving feasible direction.

10.12 a. If $\hat{x}$ is a Fritz John point for the problem: $\min \{f(x) : g_i(x) \le 0, i = 1, ..., m\}$, then there exists a vector $(u_i, i \in I)$, where $I = \{i : g_i(\hat{x}) = 0\}$, and a scalar $u_0$ such that