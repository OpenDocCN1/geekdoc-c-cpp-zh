of measurements of this signal. Can we hope to recover $x$ from the measurements we made if we make sparsity assumptions on $x$? We use the term $r$-sparse signal for a vector with at most $r$ nonzero entries.

Formally, $x$ is a $n$-dimensional vector, and a measurement of $x$ with respect to a vector $a$ is a real number given by $\langle x, a \rangle$. And the question we want to answer is how to reconstruct $x$ with $r$ nonzero entries satisfying $Ax = b$ if we are given $k \times n$ matrix $A$ and $n$ dimensional vector $b$.

Unfortunately, it turns out that the problem as formulated is NP-hard: but this is only assuming $A$ and $b$ are contrived by an adversary. Our setting is a bit different. $x$ is some $r$-sparse signal out there and we want to determine. We have handle over $A$ and can choose it to be any matrix we like, and we are provided with appropriate $b = Ax$, from which we attempt to reconstruct $x$.

Consider the following similar looking problem called the basis pursuit (BP) problem: minimize $\|x\|_1$ subject to $Ax = b$. This problem can be formulated as a linear problem as follows, and hence can be efficiently solved.

Introduce $n$ new variables $y_1, y_2, \dots, y_n$ under the constraints

```
-y_i \le x_i \le y_i
Ax = b
```

and objective $\min \sum_i y_i$.

**Definition 19.9.** We call a matrix $A$ as BP-exact if for all $b = Ax$ such that $x^*$ is an $r$-sparse solution, $x^*$ is also the unique solution to basis pursuit.

**Theorem 19.10.** _[Donoho, Candes-Tao]_ If we pick $A \in \mathbb{R}^{k \times D}$ from a distributional JL family with $k \ge \Omega(r \log(\frac{D}{r}))$, then with high probability $A$ is BP-exact.

We note that the $r \log(\frac{D}{r})$ comes from $\log \binom{D}{r} \approx (\frac{D}{r})^r = r \log(\frac{D}{r})$.

The last ingredient that one would use to show 19.10 is the Restricted Isometry Property (RIP) of such a matrix $A$.

**Definition 19.11.** A matrix $A$ is $(t, \epsilon)$-RIP if for all unit vectors $x$ with $\|x\|_0 \le t$, we have $\|Ax\|_2^2 \in [1 \pm \epsilon]$.

**Citations:** See Chapter 4 of Ankur Moitra's book for more on compressed sensing, sparse recovery and basis pursuit. 19.10 comes from this paper by Emmanuel Candes and Terry Tao.