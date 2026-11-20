

```
I <- ∅
Ŝ_j <- S_j  ∀j
while I is not a set cover do
  ℓ <- arg min_{j: S_j ≠ ∅} w_j / |S_j|
  I <- I ∪ {ℓ}
  Ŝ_j <- Ŝ_j - S_ℓ  ∀j
```

## Algorithm 1.2: A greedy algorithm for the set cover problem.

in a sequence of rounds. In each round, we choose the set that gives us the most bang for the buck; that is, the set that minimizes the ratio of its weight to the number of currently uncovered elements it contains. In the event of a tie, we pick an arbitrary set that achieves the minimum ratio. We continue choosing sets until all elements are covered. Obviously, this will yield a polynomial-time algorithm, since there can be no more than m rounds, and in each we compute O(m) ratios, each in constant time. A formal description is given in Algorithm 1.2.

Before we state the theorem, we need some notation and a useful mathematical fact. Let H_k denote the kth harmonic number: that is, H_k = 1 + 1/2 + 1/3 + ... + 1/k. Note that H_k ≈ ln k. The following fact is one that we will use many times in the course of this book. It can be proven with simple algebraic manipulations.

### Fact 1.10: Given positive numbers a_1, ..., a_k and b_1, ..., b_k, then

min_{i=1,...,k} a_i / b_i <= (sum_{i=1}^k a_i) / (sum_{i=1}^k b_i) <= max_{i=1,...,k} a_i / b_i.

## Theorem 1.11: Algorithm 1.2 is an H_n-approximation algorithm for the set cover problem.

**Proof.** The basic intuition for the analysis of the algorithm is as follows. Let OPT denote the value of an optimal solution to the set cover problem. We know that an optimal solution covers all n elements with a solution of weight OPT; therefore, there must be some subset that covers its elements with an average weight of at most OPT / n. Similarly, after k elements have been covered, the optimal solution can cover the remaining n - k elements with a solution of weight OPT, which implies that there is some subset that covers its remaining uncovered elements with an average weight of at most OPT / (n - k). So in general the greedy algorithm pays about OPT / (n - k + 1) to cover the kth uncovered element, giving a performance guarantee of sum_{k=1}^n 1 / (n - k + 1) = H_n.

We now formalize this intuition. Let n_k denote the number of elements that remain uncovered at the start of the kth iteration. If the algorithm takes ℓ iterations, then n_1 = n, and we set n_{ℓ+1} = 0. Pick an arbitrary iteration k. Let I_k denote the indices of the sets chosen in iterations 1 through k - 1, and for each j = 1, ..., m, let Ŝ_j denote the set of uncovered elements in S_j at the start of this iteration; that is, Ŝ_j = S_j - Union_{p in I_k} S_p. Then we claim that for the set j chosen in the kth iteration,

w_j <= (n_k - n_{k+1}) / n_k * OPT . (1.5)

Given the claimed inequality (1.5), we can prove the theorem. Let I contain the indices of the sets in our final solution. Then

```
$$ \sum_{j \in I} w_j \le \sum_{k=1}^{\ell} \frac{n_k - n_{k+1}}{n_k} \text{OPT} \\ \le \text{OPT} \cdot \sum_{k=1}^{\ell} \left( \frac{1}{n_k} + \frac{1}{n_k - 1} + \cdots + \frac{1}{n_{k+1} + 1} \right) \\ = \text{OPT} \cdot \sum_{i=1}^{n} \frac{1}{i} \\ = H_n \cdot \text{OPT}, $$ (1.6)
```

where the inequality (1.6) follows from the fact that $\frac{1}{n_k} \le \frac{1}{n_k - i}$ for each $0 \le i < n_k$.

To prove the claimed inequality (1.5), we shall first argue that in the $k$th iteration,

```
$$ \min_{j: S_j \neq \emptyset} \frac{w_j}{|\hat{S}_j|} \le \frac{\text{OPT}}{n_k}. $$ (1.7)
```

If we let $O$ contain the indices of the sets in an optimal solution, then inequality (1.7) follows from Fact 1.10, by observing that

```
$$ \min_{j: S_j \neq \emptyset} \frac{w_j}{|\hat{S}_j|} \le \frac{\sum_{j \in O} w_j}{\sum_{j \in O} |\hat{S}_j|} = \frac{\text{OPT}}{\sum_{j \in O} |\hat{S}_j|} \le \frac{\text{OPT}}{n_k}, $$
```

where the last inequality follows from the fact that since $O$ is a set cover, the set $\bigcup_{j \in O} \hat{S}_j$ must include all remaining $n_k$ uncovered elements. Let $j$ index a subset that minimizes this ratio, so that $\frac{w_j}{|\hat{S}_j|} \le \frac{\text{OPT}}{n_k}$. If we add the subset $\hat{S}_j$ to our solution, then there will be $|\hat{S}_j|$ fewer uncovered elements, so that $n_{k+1} = n_k - |\hat{S}_j|$. Thus,

```
$$ w_j \le \frac{|\hat{S}_j| \text{OPT}}{n_k} = \frac{n_k - n_{k+1}}{n_k} \text{OPT}. $$
```

We can improve the performance guarantee of the algorithm slightly by using the dual of the linear programming relaxation in the analysis. Let $g$ be the maximum size of any subset $S_j$; that is, $g = \max_j |S_j|$. Recall that $Z^*_{LP}$ is the optimum value of the linear programming relaxation for the set cover problem. The following theorem immediately implies that the greedy algorithm is an $H_g$-approximation algorithm, since $Z^*_{LP} \le \text{OPT}$.

## Theorem 1.12: Algorithm 1.2 returns a solution indexed by $I$ such that $\sum_{j \in I} w_j \le H_g \cdot Z^*_{LP}$.

Proof. To prove the theorem, we will construct an infeasible dual solution $y$ such that $\sum_{j \in I} w_j = \sum_{i=1}^n y_i$. We will then show that $y' = \frac{1}{H_g} y$ is a feasible dual solution. By the weak duality theorem, $\sum_{i=1}^n y'_i \le Z^*_{LP}$, so that $\sum_{j \in I} w_j = \sum_{i=1}^n y_i = H_g \sum_{i=1}^n y'_i \le H_g \cdot \text{OPT}$. We will see at the end of the proof the reason we choose to divide the infeasible dual solution $y$ by $H_g$.

The name _dual fitting_ has been given to this technique of constructing an infeasible dual solution whose value is equal to the value of the primal solution constructed, and such that scaling the dual solution by a single value makes it feasible. We will return to this technique in Section 9.4.

To construct the infeasible dual solution $y$, suppose we choose to add subset $S_j$ to our solution in iteration $k$. Then for each $e_i \in \hat{S}_j$, we set $y_i = w_j / |\hat{S}_j|$. Since each $e_i \in \hat{S}_j$ is uncovered in iteration $k$, and is then covered for the remaining iterations of the algorithm (because we added subset $S_j$ to the solution), the dual variable $y_i$ is set to a value exactly once; in particular, it is set in the iteration in which element $e_i$ is covered. Furthermore, $w_j = \sum_{i \in e_i \in \hat{S}_j} y_i$; that is, the weight of the subset $S_j$ chosen in the $k$th iteration is equal to the sum of the duals $y_i$ of the uncovered elements that are covered in the $k$th iteration. This immediately implies that $\sum_{j \in I} w_j = \sum_{i=1}^n y_i$.

It remains to prove that the dual solution $y' = \frac{1}{H_g} y$ is feasible. We must show that for each subset $S_j$, $\sum_{i \in e_i \in S_j} y'_i \le w_j$. Pick an arbitrary subset $S_j$. Let $a_k$ be the number of elements in this subset that are still uncovered at the beginning of the $k$th iteration, so that $a_1 = |S_j|$, and $a_{\ell+1} = 0$. Let $A_k$ be the uncovered elements of $S_j$ covered in the $k$th iteration, so that $|A_k| = a_k - a_{k+1}$. If subset $S_p$ is chosen in the $k$th iteration, then for each element $e_i \in A_k$ covered in the $k$th iteration,

```
$y'_i = \frac{w_p}{H_g |\hat{S}_p|} \le \frac{w_j}{H_g a_k},$
```

where $\hat{S}_p$ is the set of uncovered elements of $S_p$ at the beginning of the $k$th iteration. The inequality follows because if $S_p$ is chosen in the $k$th iteration, it must minimize the ratio of its weight to the number of uncovered elements it contains. Thus,

```
\begin{aligned}
\sum_{i \in e_i \in S_j} y'_i &= \sum_{k=1}^\ell \sum_{i \in e_i \in A_k} y'_i \\
\le \sum_{k=1}^\ell (a_k - a_{k+1}) \frac{w_j}{H_g a_k} \\
\le \frac{w_j}{H_g} \sum_{k=1}^\ell \frac{a_k - a_{k+1}}{a_k} \\
\le \frac{w_j}{H_g} \sum_{k=1}^\ell \left( \frac{1}{a_k} + \frac{1}{a_k - 1} + \cdots + \frac{1}{a_{k+1} + 1} \right) \\
\le \frac{w_j}{H_g} \sum_{i=1}^{|S_j|} \frac{1}{i} \\
= \frac{w_j}{H_g} H_{|S_j|} \\
\le w_j,
\end{aligned}
```

where the final inequality follows because $|S_j| \le g$. Here we see the reason for scaling the dual solution by $H_g$, since we know that $H_{|S_j|} \le H_g$ for all sets $j$.

It turns out that no approximation algorithm for the set cover problem with performance guarantee better than $H_n$ is possible, under an assumption slightly stronger than P $\neq$ NP.

## Theorem 1.13: If there exists a $c \ln n$-approximation algorithm for the unweighted set cover problem for some constant $c < 1$, then there is an $O(n^{c \log \log n})$-time deterministic algorithm for each NP-complete problem.

