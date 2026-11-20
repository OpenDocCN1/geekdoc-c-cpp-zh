
- linear programming relaxation, 168
- primal-dual algorithm, 168–170
- shortest remaining processing time rule, 82
- simplex method, 86, 87
- single-source rent-or-buy problem, 313–316
- sample-and-augment algorithm, 314–316
- Slater conditions, 158
- Smith's rule, 101
- SONET ring loading problem, 101
- soundness, 421
- spanning tree, 44
- sparsest cut problem, 226–227, 371–373, 385–405
  - cut-tree packing algorithm, 405
  - deterministic rounding algorithm, 227
  - hardness, 376
  - LP relaxation, 227, 371
  - metric embedding algorithm, 371–373
  - uniform, 385–404
    - integer programming formulation, 387
    - randomized rounding via SDP, 388–404
    - vector programming relaxation, 388
- spreading constraint, 221
- spreading metric, 220, 221
- SRPT, see shortest remaining processing time
- standard primal-dual analysis, 163
- Steiner k-cut problem, 225–226
- Steiner forest problem, see generalized Steiner tree problem
- Steiner tree problem, 59, 60, 88, 89, 192, 252, 277, 314, 316–322, 415–417
  - k-restricted, 318
  - bidirected cut formulation, 316–317
  - definition, 59
  - directed, 31
  - Euclidean
    - polynomial-time approximation scheme, 277
  - full components, 316, 330
  - hardness, 33, 417
  - integer programming formulation, 317
  - L-reduction from vertex cover problem, 415–416
  - linear programming relaxation, 316–319, 330
  - minimum degree, 60, 252
  - node-weighted, 33
  - prize-collecting, see prize-collecting Steiner tree problem
  - randomized rounding algorithm, 319–322
  - Steiner vertices, 59
- strict vector chromatic number, 157
- strong duality
  - linear programming, 21
  - semidefinite programming, 158
- strongly NP-complete, 459
- subadditive function, 217
- submodular function, 49, 60
- survivable network design problem, 297–304, 449–450
  - application to telecommunications, 297
  - definition, 297
  - deterministic rounding algorithm, 298–303
  - integer programming formulation, 297
  - linear programming relaxation, 297–298
  - vertex-connectivity version, 434–437
  - hardness, 434–437
- tight
  - constraint, 162, 290
  - set, 290
- tour, 31, 43
- traveling salesman problem, 43–47, 305, 447–448
  - asymmetric, 31, 43, 329–330, 448
  - Christofides' algorithm, 46
  - definition, 43
  - double-tree algorithm, 45–46
  - Euclidean
    - definition, 257–258
    - dynamic programming algorithm, 258–269
    - polynomial-time approximation scheme, 258–269
  - graphical, 278
  - in low branchwidth graphs, 278
  - greedy algorithm, 44–45
  - hardness, 43, 47
  - linear programming relaxation, 305, 447
  - metric, 44–47, 447–448
  - nearest addition algorithm, 44–45
  - universal, 227
- traversal
  - of Eulerian graph, 45

- tree decomposition, 272
- tree metric, 195, 211–212, 221–222, 227, 404
  - and $l_1$-embeddable metrics, 404
  - and buy-at-bulk network design problem, 217–220
  - and cut-tree packing, 405
  - and linear arrangement problem, 221–223
  - definition, 212
  - lower bound on distortion, 227
- treewidth, 272
  - of k-outerplanar graphs, 274–277
- triangle inequality, 31, 38, 195
- TSP, see traveling salesman problem
- UGC, see unique games conjecture
- uncapacitated facility location problem, 32, 91–95, 120–123, 180–184, 193, 234–239, 247–252, 310–313, 328, 418–420
  - and k-median problem, 185–186
  - and set cover problem, 32
  - capacitated version, 449
  - definition, 91
  - deterministic rounding algorithm, 93–95
  - dual fitting algorithm, 247–252
  - dual of LP relaxation, 92–93, 121, 181, 247–248, 310
  - greedy algorithm, 247–252
  - hardness, 32, 95, 418–420
  - integer programming formulation, 91–92
  - linear programming relaxation, 92, 121, 181, 310
  - local search algorithm, 234–239
  - locality gap, 252
  - maximal dual solution, 181
  - metric, 91
  - nonmetric, 32
  - online variant, 253–254
  - primal-dual algorithm, 181–184
  - randomized rounding algorithm, 120–123, 310–313
- uniform labeling problem, 138, 252–253
  - integer programming formulation, 138
  - local search algorithm, 252–253
  - randomized rounding algorithm, 138
- unique games conjecture, 28, 345, 437–445, 447
  - bipartite, 440
  - definition, 345
  - hardness of maximum cut problem, 147, 440–444
  - hardness of multicut problem, 207–208, 438–440
  - hardness of sparsest cut problem, 376
  - hardness of vertex covering problem, 134
  - hardness of vertex cover problem, 28
  - linear, 437
- unique games problem, 344–351, 437–445
  - as graph problem, 345
  - definition, 344–345
  - hardness, 351
  - integer programming formulation, 346
  - randomized rounding via SDP, 347–351
  - reduction to multicut problem, 438–440
  - vector programming relaxation, 346–347
- unit clause, see clause, unit
- universal traveling salesman problem, 227
- vector chromatic number, 157
  - strict, 157
- vector programming, 142
- vector programming relaxation
  - for coloring, 153, 157
  - for maximum cut problem, 143
  - for quadratic programming, 147
  - for quadratic programming problem, 336
  - for uniform sparsest cut problem, 388
  - for unique games problem, 346–347
- verifier, 421
- vertex covering, 54
- vertex cover problem, 16, 32
  - and set cover, 16, 20
  - definition, 16
  - deterministic rounding algorithm, 20
  - hardness, 28
  - in planar graphs, 32, 277
  - polynomial-time approximation scheme, 277
  - L-reduction to Steiner tree problem, 415–416
  - linear programming relaxation, 32
  - unweighted, 17
  - violated constraints, 169
- weak duality
  - linear programming, 21
  - semidefinite programming, 158

- weakly NP-complete, 459
- weakly supermodular functions, 298
- with high probability, see high probability

Disclaimer: These notes have not been subjected to the usual scrutiny reserved for formal publications.

## 10.1 Polynomial identity testing

### 10.1.1 Matrix multiplication

We want to check matrix multiplication. We have $n \times n$ matrices A, B and C, and we want to check if $A \times B = C$.

Naïve approach: Compute $A \times B$ in time of $O(n^{2.36\cdots})$ (matrix multiplication)

Randomized approach: Choose a random vector $r = [r_1, r_2, \dots, r_n]^T$

where each $r_i$ is independently and uniformly at random from $S = \{1, 2, \dots, k\}$

Compute $(AB)r$ and $Cr$ and check if both are equal. Time complexity for this method is $O(n^2)$

Claim : $\Pr_r((AB)r = Cr \mid AB \neq C) \le 1/k$

If we run $t$ trials, we can boost this probability to $k^{-t}$

Proof: Assume $AB \neq C$. So $D = AB - C \neq 0$. Assume $d_{11} \neq 0$ (if it's not, we can relabel rows and columns to make it true)

```
Pr(Dr = 0) <= Pr((Dr)_1 = 0) <= Pr(r_1 = S*) <= 1/k
```

```
(Dr)_1 = sum_{i=1}^n d_{1i} r_i = 0 => r_1 = -(1/d_{11})(d_{12} r_2 + d_{13} r_3 + ... + d_{1n} r_n) = S*
```

### 10.1.2 Polynomial Equality Testing

Now, let's consider two polynomials $P$ and $Q$ over $n$ variables $X_1, \dots, X_n$. We want to know if $P = Q$. We assume "oracle" access to $P$ and $Q$, i.e., for a given $X = X_1, \dots, X_n$, we can evaluate $P$ and $Q$ at $X$ efficiently.

Proof: Assume $R \neq 0$. Induct on $n$. Base case: $n = 1$, $R(x_1)$ univariate polynomial of degree $\le d \Rightarrow \le d$ roots. General: Take $x_1$ and term of max degree in $x$, say $j$. Factor out $x_1^j$: $R(x_1, \dots, x_n) = x_1^j (M(x_2, \dots, x_n) + N(x_1, \dots, x_n))$

```
Algorithm 1: Schwartz-Zippel algorithm
1 Consider R = P - Q. Check if R = 0?;
2 Choose x_i uniformly at random from S = {1, ..., k};
3 if R(x_1, ..., x_n) = 0 then
4     output YES;
5 else
6     output NO;
7 Pr(R(x_1, ..., x_n) = 0 | R != 0) <= d/k (d = # of roots);
8 if k >= 2d then
9     False positive probability <= 1/2;
10    and with t trials ===> 2^-t
```

Using Principle of Deferred Decisions, fix $x_2, \dots, x_n$ and consider $x_1$.
Let event $\xi$ be $M(x_2, \dots, x_n) = 0$
Now:

$\Pr(R(x_1, \dots, x_n) = 0) = \Pr(R(x_1, \dots, x_n) = 0 \mid \xi) \Pr(\xi) + \Pr(R(x_1, \dots, x_n) = 0 \mid \bar{\xi}) \Pr(\bar{\xi})$

Taking the bigger value for both, we get:

$\Pr(R(x_1, \dots, x_n) = 0) = \Pr(\xi) + \Pr(R(x_1, \dots, x_n) = 0 \mid \bar{\xi})$

Now,

$\Pr_\xi = \Pr(M(x_2, \dots, x_n) = 0) \le \frac{d - j}{k}$

where $d$ = original degree, $j$ degree when $x_1^k$ factored out
Using Principle of Deferred Decisions, plug in $x_2, \dots, x_n$ in the $R$ equation. $R$ remains univariate now with just one unknown $x_1$. Thus we can apply base case here.

$\deg(R(x_1)) \le j \Rightarrow \Pr(R(x_1, \dots, x_n) = 0 \mid \xi) = \Pr(R(x_1) = 0 \mid x_2, \dots, x_n, \bar{\xi}) \le \frac{j}{k}$

Using these values in the original equation,

$\Pr(R(x_1, \dots, x_n) = 0) \le \frac{d - j}{k} + \frac{j}{k} = \frac{d}{k}$

Note: It is not necessary to choose from $\{1, \dots, k\}$. It is important to choose from $k'$ different numbers.

### 10.1.3 Perfect Matching

Bipartite graph $G = (L \cup R, E)$. Does $G$ have a perfect matching?

For any edge $(i, j)$ in $E$: $M_G = \begin{cases} x_{ij} & \text{if } (i,j) \in E \\ 0 & \text{otherwise} \end{cases}$.

Claim: $\det(M) \Leftrightarrow G$ has a perfect matching.

Proof: Test if $\det(M) \neq 0$: choose $x_{ij}$ uniformly at random from $\{1, \dots, 2n\}$
