
![](img/d08f1a80fbb331dd1e331a465c5a9238_392_0.png)

Figure 5.2: Illustration of the proof of Theorem 5.11. The “randomized rounding” line is the function \(1 - (1 - \frac{1}{k})^k\). The “flipping coins” line is the function \(1 - 2^{-k}\). The “average” line is the average of these two functions, which is at least \(\frac{3}{4}\) for all integers \(k \ge 1\).

To obtain this inequality, observe that

\(E[\max(W_1, W_2)] \ge E \left[ \frac{1}{2} W_1 + \frac{1}{2} W_2 \right]\)
\(= \frac{1}{2} E[W_1] + \frac{1}{2} E[W_2]\)
\(\ge \frac{1}{2} \sum_{j=1}^m w_j z_j^* \left[ 1 - \left( 1 - \frac{1}{l_j} \right)^{l_j} \right] + \frac{1}{2} \sum_{j=1}^m w_j \left( 1 - 2^{-l_j} \right)\)
\(\ge \sum_{j=1}^m w_j z_j^* \left[ \frac{1}{2} \left( 1 - \left( 1 - \frac{1}{l_j} \right)^{l_j} \right) + \frac{1}{2} \left( 1 - 2^{-l_j} \right) \right].\)

We claim that

\(\left[ \frac{1}{2} \left( 1 - \left( 1 - \frac{1}{l_j} \right)^{l_j} \right) + \frac{1}{2} \left( 1 - 2^{-l_j} \right) \right] \ge \frac{3}{4}\)

for all positive integers \(l_j\). We will prove this shortly, but this can be seen in Figure 5.2. Given the claim, we have that

\(E[\max(W_1, W_2)] \ge \frac{3}{4} \sum_{j=1}^m w_j z_j^* = \frac{3}{4} Z_{LP} \ge \frac{3}{4} \text{OPT}.\)

Now to prove the claim. Observe that the claim holds for \(l_j = 1\), since

\(\frac{1}{2} \cdot 1 + \frac{1}{2} \cdot \frac{1}{2} = \frac{3}{4},\)

and the claim holds for $l_j = 2$, since

$$\frac{1}{2} \cdot \left(1 - \left(\frac{1}{2}\right)^2\right) + \frac{1}{2}(1 - 2^{-2}) = \frac{3}{4}.$$

For all $l_j \ge 3, \left(1 - \left(1 - \frac{1}{l_j}\right)^{l_j}\right) \ge 1 - \frac{1}{e}$ and $(1 - 2^{-l_j}) \ge \frac{7}{8}$, and

$$\frac{1}{2} \left(1 - \frac{1}{e}\right) + \frac{1}{2} \cdot \frac{7}{8} \approx .753 \ge \frac{3}{4},$$

so the claim is proven.

Notice that taking the best solution of the two derandomized algorithms gives at least $\max(E[W_1], E[W_2]) \ge \frac{1}{2}E[W_1] + \frac{1}{2}E[W_2]$. The proof above shows that this quantity is at least $\frac{3}{4}$ OPT. Thus taking the best solution of the two derandomized algorithms is a deterministic $\frac{3}{4}$-approximation algorithm.

## 5.6 Non-linear randomized rounding

Thus far in our applications of randomized rounding, we have used the variable $y_i^*$ from the linear programming relaxation as a probability to decide whether to set $y_i$ to 1 in the integer programming formulation of the problem. In the case of the MAX SAT problem, we set $x_i$ to true with probability $y_i^*$. There is no reason, however, that we cannot use some function $f : [0, 1] \to [0, 1]$ to set $x_i$ to true with probability $f(y_i^*)$. Sometimes this yields approximation algorithms with better performance guarantees than using the identity function, as we will see in this section.

In this section we will show that a $\frac{3}{4}$-approximation algorithm for MAX SAT can be obtained directly by using randomized rounding with a non-linear function $f$. In fact, there is considerable freedom in choosing such a function $f$: let $f$ be any function such that $f : [0, 1] \to [0, 1]$ and

$$1 - 4^{-x} \le f(x) \le 4^{x-1}.$$ (5.2)

See Figure 5.3 for a plot of the bounding functions. We will see that this ensures that the probability a clause $C_j$ is satisfied is at least $1 - 4^{-z_j^*} \ge \frac{3}{4}z_j^*$, which will give the $\frac{3}{4}$-approximation algorithm.

### Theorem 5.12: Randomized rounding with the function $f$ is a randomized $\frac{3}{4}$-approximation algorithm for MAX SAT.

Proof. Once again, we only need analyze the probability that a given clause $C_j$ is satisfied. By the definition of $f$,

$$\text{Pr}[\text{clause } C_j \text{ not satisfied}] = \prod_{i \in P_j} (1 - f(y_i^*)) \prod_{i \in N_j} f(y_i^*) \le \prod_{i \in P_j} 4^{-y_i^*} \prod_{i \in N_j} 4^{y_i^* - 1}.$$

Rewriting the product and using the linear programming constraint for clause $C_j$ gives us

$$\text{Pr}[\text{clause } C_j \text{ not satisfied}] \le \prod_{i \in P_j} 4^{-y_i^*} \prod_{i \in N_j} 4^{y_i^* - 1} = 4^{-(\sum_{i \in P_j} y_i^* + \sum_{i \in N_j} (1 - y_i^*))} \le 4^{-z_j^*}.$$

![](img/d08f1a80fbb331dd1e331a465c5a9238_394_0.png)

Figure 5.3: A plot of the functions of (5.2). The upper curve is \(4^{x-1}\) and the lower curve is \(1 - 4^{-x}\).

Then using Fact 5.9 and observing that the function \(g(z) = 1 - 4^{-z}\) is concave on \([0,1]\), we have

\(\Pr[\text{clause } C_j \text{ satisfied}] \ge 1 - 4^{-z_j^*} \ge (1 - 4^{-1})z_j^* = \frac{3}{4}z_j^*.\)

It follows that the expected performance of the algorithm is

\(E[W] = \sum_{j=1}^m w_j \Pr[\text{clause } C_j \text{ satisfied}] \ge \frac{3}{4} \sum_{j=1}^m w_j z_j^* \ge \frac{3}{4} \text{ OPT}.\)

Once again, the algorithm can be derandomized using the method of conditional expectations.

There are other choices of the function \(f\) that also lead to a \(\frac{3}{4}\)-approximation algorithm for MAX SAT. Some other possibilities are presented in the exercises at the end of the chapter.

Is it possible to get an algorithm with a performance guarantee better than \(\frac{3}{4}\) by using some more complicated form of randomized rounding? It turns out that the answer is no, at least for any algorithm that derives its performance guarantee by comparing its value to that of the linear programming relaxation. To see this, consider the instance of the maximum satisfiability problem with two variables \(x_1\) and \(x_2\) and four clauses of weight one each, \(x_1 \lor x_2\), \(x_1 \lor \bar{x}_2\), \(\bar{x}_1 \lor x_2\), and \(\bar{x}_1 \lor \bar{x}_2\). Any feasible solution, including the optimal solution, satisfies exactly two of the four clauses. However, if we set \(y_1 = y_2 = \frac{1}{2}\) and \(z_j = 1\) for all four clauses \(C_j\), then this solution is feasible for the linear program and has value 4. Thus the value to any solution to the MAX SAT instance can be at most \(\frac{3}{4} \sum_{j=1}^m w_j z_j^*\). We say that this integer programming formulation of the maximum satisfiability problem has an integrality gap of \(\frac{3}{4}\).

### Definition 5.13: The integrality gap of an integer program is the worst-case ratio over all instances of the problem of the value of an optimal solution to the integer programming formulation to value of an optimal solution to its linear programming relaxation.

The example above shows that the integrality gap is at most \(\frac{3}{4}\), whereas the proof of Theorem 5.12 shows that it is at least \(\frac{3}{4}\). If an integer programming formulation has integrality gap \(\rho\), then any algorithm for a maximization problem whose performance guarantee \(\alpha\) is proven by showing that the value of its solution is at least \(\alpha\) times the value of the linear programming relaxation can have performance guarantee at most \(\rho\). A similar statement holds for minimization problems.

## 5.7 The prize-collecting Steiner tree problem

We now consider other problems for which randomized techniques are useful. In particular, in the next few sections, we revisit some of the problems we studied earlier in the book and show that we can obtain improved performance guarantees by using the randomized methods that we have developed in this chapter.

We start by returning to the prize-collecting Steiner tree problem we discussed in Section 4.4. Recall that in this problem we are given an undirected graph \(G = (V, E)\), an edge cost \(c_e \ge 0\) for each \(e \in E\), a selected root vertex \(r \in V\), and a penalty \(\pi_i \ge 0\) for each \(i \in V\). The goal is to find a tree \(T\) that contains the root vertex \(r\) so as to minimize \(\sum_{e \in T} c_e + \sum_{i \in V - V(T)} \pi_i\), where \(V(T)\) is the set of vertices in the tree. We used the following linear programming relaxation of the problem:

```
minimize \(\sum_{e \in E} c_e x_e + \sum_{i \in V} \pi_i(1 - y_i)\)
subject to \(\sum_{e \in \delta(S)} x_e \ge y_i, \quad \forall S \subseteq V - r, S \neq \emptyset, \forall i \in S,\)
\(y_r = 1,\)
\(y_i \ge 0, \quad \forall i \in V,\)
\(x_e \ge 0, \quad \forall e \in E.\)
```

In the 3-approximation algorithm given in Section 4.4, we found an optimal LP solution \((x^*, y^*)\), and for a specified value of \(\alpha\), built a Steiner tree on all nodes such that \(y_i^* \ge \alpha\). We claimed that the cost of the edges in the tree is within a factor of \(2/\alpha\) of the fractional cost of the tree edges in the LP solution, while the cost of the penalties is within a factor of \(1/(1 - \alpha)\) of the cost of the penalties in the LP solution. Thus if \(\alpha\) is close to 1, the cost of the tree edges is within a factor of two of the corresponding cost of the LP, while if \(\alpha\) is close to 0, our penalty cost is close to the corresponding cost of the LP.

In the previous section we set \(\alpha = 2/3\) to trade off the costs of the tree edges and the penalties, resulting in a performance guarantee of 3. Suppose instead that we choose the value of \(\alpha\) randomly rather than considering just one value of \(\alpha\). We will see that this improves the performance guarantee from 3 to about 2.54.

Recall Lemma 4.6 from Section 4.4, which allowed us to bound the cost of the spanning tree \(T\) constructed in terms of \(\alpha\) and the LP solution \((x^*, y^*)\).

### Lemma 5.14 (Lemma 4.6):

```
\(\sum_{e \in T} c_e \le \frac{2}{\alpha} \sum_{e \in E} c_e x_e^*.\)
```

Because the bound becomes infinite as \(\alpha\) tends to zero, we don't want to choose \(\alpha\) too close to zero. Instead, we will choose \(\alpha\) uniformly from the range \([\gamma, 1]\), and will later decide
