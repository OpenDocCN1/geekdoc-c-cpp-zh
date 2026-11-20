```
Solve LP, get optimal primal solution \((x^*, y^*)\)
\(U \leftarrow \{i \in V : y_i^* \ge \alpha\}\)
Use algorithm of Exercise 7.6 to build tree \(T\) on \(U\)
return \(T\)
```

# **Algorithm 4.1:** Deterministic rounding algorithm for the prize-collecting Steiner tree problem.

algorithm. We will analyze the cost of the constructed tree \(T\) and the penalties on the vertices not in \(T\) separately, comparing them to their contribution to the objective function of the linear programming relaxation. We use the result of Exercise 7.6 to analyze the cost of the tree \(T\).

# **Lemma 4.6 (Exercise 7.6):** The tree \(T\) returned by the algorithm of Exercise 7.6 has cost

```
\(\sum_{e \in T} c_e \le \frac{2}{\alpha} \sum_{e \in E} c_e x_e^*.\)
```

The analysis for the penalties is simple.

# **Lemma 4.7:**

```
\(\sum_{i \in V - V(T)} \pi_i \le \frac{1}{1-\alpha} \sum_{i \in V} \pi_i(1 - y_i^*)\)
```

Proof. If \(i\) is not in the tree \(T\), then clearly it was not in the set of vertices \(U\), and so \(y_i^* < \alpha\). Thus, \(1 - y_i^* > 1 - \alpha\), and \(\frac{1-y_i^*}{1-\alpha} > 1\). The lemma statement follows.

Combining the two lemmas immediately gives the following theorem and corollary.

# **Theorem 4.8:** The cost of the solution produced by Algorithm 4.1 is

```
\(\sum_{e \in T} c_e + \sum_{i \in V - V(T)} \pi_i \le \frac{2}{\alpha} \sum_{e \in E} c_e x_e^* + \frac{1}{1-\alpha} \sum_{i \in V} \pi_i(1 - y_i^*).\)
```

# **Corollary 4.9:** Using Algorithm 4.1 with \(\alpha = \frac{2}{3}\) gives a 3-approximation algorithm for the prize-collecting Steiner tree problem.

Proof. Clearly the algorithm runs in polynomial time. We can bound the performance guarantee by the \(\max\{2/\alpha, 1/(1 - \alpha)\}\). We can minimize this maximum by setting \(\frac{2}{\alpha} = \frac{1}{1-\alpha}\); thus, we obtain \(\alpha = \frac{2}{3}\). Then by Theorem 4.8, the cost of the tree obtained is

```
\(\sum_{e \in T} c_e + \sum_{i \in V - V(T)} \pi_i \le 3 \left( \sum_{e \in E} c_e x_e^* + \sum_{i \in V} \pi_i (1 - y_i^*) \right) \le 3 \text{ OPT},\)
```

since \(\sum_{e \in E} c_e x_e^* + \sum_{i \in V} \pi_i(1 - y_i^*)\) is the objective function of the linear programming relaxation of the problem.

In Algorithm 4.1, we choose a set of vertices \(U\) such that \(y_i^* \ge \alpha = 2/3\) and construct a Steiner tree on that set of vertices. A very natural value is to try all possible values \(\alpha\): since there are \(|V|\) variables \(y_i^*\), there are at most \(|V|\) distinct values of \(y_i^*\). Thus, we can construct \(|V|\) sets \(U_j = \left\{i \in V : y_i^* \ge y_j^*\right\}\). For each \(j \in V\), construct a Steiner tree \(T_j\) on the vertices \(U_j\), and return the best overall solution out of the \(|V|\) solutions constructed. Unfortunately, we do