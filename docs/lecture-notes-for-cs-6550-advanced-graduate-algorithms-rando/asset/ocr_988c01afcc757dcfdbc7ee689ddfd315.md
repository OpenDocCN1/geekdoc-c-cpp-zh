To construct the infeasible dual solution $y$, suppose we choose to add subset $S_j$ to our solution in iteration $k$. Then for each $e_i \in \hat{S}_j$, we set $y_i = w_j / |\hat{S}_j|$. Since each $e_i \in \hat{S}_j$ is uncovered in iteration $k$, and is then covered for the remaining iterations of the algorithm (because we added subset $S_j$ to the solution), the dual variable $y_i$ is set to a value exactly once; in particular, it is set in the iteration in which element $e_i$ is covered. Furthermore, $w_j = \sum_{i \in e_i \in \hat{S}_j} y_i$; that is, the weight of the subset $S_j$ chosen in the $k$th iteration is equal to the sum of the duals $y_i$ of the uncovered elements that are covered in the $k$th iteration. This immediately implies that $\sum_{j \in J} w_j = \sum_{i=1}^n y_i$.

It remains to prove that the dual solution $y' = \frac{1}{H_g} y$ is feasible. We must show that for each subset $S_j$, $\sum_{i \in e_i \in S_j} y'_i \le w_j$. Pick an arbitrary subset $S_j$. Let $a_k$ be the number of elements in this subset that are still uncovered at the beginning of the $k$th iteration, so that $a_1 = |S_j|$, and $a_{\ell+1} = 0$. Let $A_k$ be the uncovered elements of $S_j$ covered in the $k$th iteration, so that $|A_k| = a_k - a_{k+1}$. If subset $S_p$ is chosen in the $k$th iteration, then for each element $e_i \in A_k$ covered in the $k$th iteration,

```
$y'_i = \frac{w_p}{H_g |\hat{S}_p|} \le \frac{w_j}{H_g a_k},$
```

where $\hat{S}_p$ is the set of uncovered elements of $S_p$ at the beginning of the $k$th iteration. The inequality follows because if $S_p$ is chosen in the $k$th iteration, it must minimize the ratio of its weight to the number of uncovered elements it contains. Thus,

```
\begin{aligned}
\sum_{i \in a_i \in S_j} y'_i &= \sum_{k=1}^\ell \sum_{i \in e_i \in A_k} y'_i \\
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

**Theorem 1.13:** If there exists a $c \ln n$-approximation algorithm for the unweighted set cover problem for some constant $c < 1$, then there is an $O(n^{c \log \log n})$-time deterministic algorithm for each NP-complete problem.