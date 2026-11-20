The central result of this section is to show that there are relatively low-distortion embeddings into \(\ell_1\) for any metric.

# **Theorem 15.4:** Any metric \((V, d)\) embeds into \(\ell_1\) with distortion \(O(\log n)\), where \(n = |V|\). Furthermore, the embedding \(f : V \to \mathbb{R}^{O(\log^2 n)}\) is computable with high probability in randomized polynomial time.

This result is in some sense the best possible. In Exercise 15.2, the reader is asked to show that there exist distance metrics that cannot be embedded into \(\ell_1\) with distortion less than \(\Omega(\log n)\).

To show an application of Theorem 15.4, we recall the *sparsest cut problem*, introduced earlier in Exercise 8.6. In the sparsest cut problem, we are given an undirected graph \(G = (V, E)\), costs \(c_e \ge 0\) for all \(e \in E\), and \(k\) pairs of vertices \(s_i, t_i\) with associated positive integer demands \(d_i\). We want to find a set of vertices \(S\) that minimizes

\(\rho(S) \equiv \frac{\sum_{e \in \delta(S)} c_e}{\sum_{i: |S \cap \{s_i, t_i\}| = 1} d_i}.\)

That is, the sparsest cut problem finds a cut that minimizes the ratio of the cost of the edges in the cut to the sum of the demands separated by the cut. In the exercise, the reader is asked to show that the following is an LP relaxation of the problem and is solvable in polynomial time, where \(\mathcal{P}_i\) is the set of all \(s_i-t_i\) paths:

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{i=1}^k d_i y_i = 1,\)
\(\sum_{e \in P} x_e \ge y_i, \quad \forall P \in \mathcal{P}_i, 1 \le i \le k,\)
\(y_i \ge 0, \quad 1 \le i \le k,\)
\(x_e \ge 0, \quad \forall e \in E.\)
```

Using this LP relaxation, we show below that we can obtain an \(O(\log n)\)-approximation algorithm for the sparsest cut problem via Theorem 15.4.

# **Theorem 15.5:** There is a randomized \(O(\log n)\)-approximation algorithm for the sparsest cut problem.

Proof. To see this, suppose that we have an optimal solution \((x, y)\) to the LP relaxation of the sparsest cut problem. Let \(d_u(u, v)\) be the shortest path from \(u\) to \(v\) in the graph \(G\) using \(x_e\) as the length of edge \(e\). By Theorem 15.4, we can obtain in randomized polynomial time an embedding \(f : V \to \mathbb{R}^{O(\log^2 n)}\) such that for some \(r\), \(\|f(u) - f(v)\|_1 \le r \cdot O(\log n) \cdot d_u(u, v)\) and \(\|f(u) - f(v)\|_1 \ge r \cdot d_u(u, v)\) for all \(u, v \in V\). By Lemma 15.2, given the embedding \(f\), we can find in polynomial time at most \(O(n^2 \log n)\) nonzero \(\lambda_S\) such that \(\|f(u) - f(v)\|_1 = \sum_{S \subseteq V} \lambda_S \delta_S(u, v)\) for all \(u, v \in V\). Let \(S^*\) be the minimum of \(\rho(S)\) over all \(S \subseteq V\) such that \(\lambda_S > 0\); that is,

\(\rho(S^*) = \min_{S: \lambda_S > 0} \rho(S) = \min_{S: \lambda_S > 0} \frac{\sum_{e \in \delta(S)} c_e}{\sum_{i: |S \cap \{s_i, t_i\}| = 1} d_i}.\)