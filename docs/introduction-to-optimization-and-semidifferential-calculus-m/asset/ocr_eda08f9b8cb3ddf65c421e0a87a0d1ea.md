# Example 2.4 (Piecewise polynomial approximation of functions).

This is a simple example of a large system where conditions (2.3) of Theorem 2.1 are difficult to check. Let $0 = x_0 < x_1 < \cdots < x_i < x_{i+1} < \cdots < x_n = 1$ be a partition of the interval [0,1]. For simplicity, consider the uniform partition $x_i = x_0 + i/n, 0 \le i \le n$. Denote by $I_i = [x_{i-1}, x_i]$ the subintervals created by this partition. Denote by $P^1(I_i)$ the set of all polynomials of order less than or equal to one on $I_i, 1 \le i \le n$, and by

```
P_n^1(0, 1) \stackrel{\text{def}}{=} \{f \in C^0([0, 1]) : f(x)|_{I_i} \in P^1(I_i), i = 1, \dots, n\}
```

the space of continuous functions on [0, 1] that are $P^1(I_i)$ on each subinterval of the partition $\{x_i\}$ of [0, 1].

Consider the following approximation problem: find $p \in P_n^1(0, 1)$ that minimizes

```
\frac{1}{2} \int_0^1 |p(x) - g(x)|^2 dx
```

for a large $n$ (for instance $n > 1000$) and a function $g \in C^0([0, 1])$.

![](bbox=[0.2, 0.42, 0.8, 0.54])

Figure 4.2. Basis functions $(\phi_0, \dots, \phi_i, \dots, \phi_n)$ of $P_n^1(0, 1)$.

Associate with $P_n^1(0, 1)$ the basis functions $(\phi_i)$ associated with each point $x_i, 0 \le i \le n$, of the partition $\{I_i\}$ of the interval [0, 1] (see Figure 4.2):

```
\phi_0(x) \stackrel{\text{def}}{=} \begin{cases} 1 - n(x - x_0), & \text{if } x \in [x_0, x_1] \\ 0, & \text{otherwise} \end{cases}
\phi_i(x) \stackrel{\text{def}}{=} \begin{cases} 1 + n(x - x_i), & \text{if } x \in [x_{i-1}, x_i] \\ 1 - n(x - x_i), & \text{if } x \in [x_i, x_{i+1}] \\ 0, & \text{otherwise} \end{cases}, 1 < i < n,
\phi_n(x) \stackrel{\text{def}}{=} \begin{cases} 1 + n(x - x_n), & \text{if } x \in [x_{n-1}, x_n] \\ 0, & \text{otherwise.} \end{cases}
```

At any point $x \in [0, 1],

```
\sum_{i=0}^n \phi_i(x) = 1
```