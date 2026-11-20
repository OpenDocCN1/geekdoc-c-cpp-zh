(b) Now we suppose that edge costs do not obey the triangle inequality, and that the input graph $G$ is connected but not necessarily complete. Let $c'_{ij}$ be the cost of the shortest path from $i$ to $j$ in $G$ using input edge costs $c$. Consider running the algorithm above on the complete graph $G'$ on $V$ with edge costs $c'$ to obtain a tree $T'$. To compute a tree $T$ in the original graph $G$, for each edge $(i, j) \in T'$, we add to $T$ all edges in a shortest path from $i$ to $j$ in $G$ using input edge costs $c$. Show that this is still a 2-approximation algorithm for the minimum-cost Steiner tree problem on the original (incomplete) input graph $G$. $G'$ is sometimes called the *metric completion* of $G$.

+   **2.6** Prove that there can be no $\alpha$-approximation algorithm for the minimum-degree spanning tree problem for $\alpha < 3/2$ unless P = NP.

+   **2.7** Suppose that an undirected graph $G$ has a Hamiltonian path. Give a polynomial-time algorithm to find a path of length at least $\Omega(\log n / (\log \log n))$.

+   **2.8** Consider the local search algorithm of Section 2.6 for finding a minimum-degree spanning tree, and suppose we apply a local move to a node whenever it is possible to do so; that is, we don't restrict local moves to nodes with degrees between $\Delta(T) - \ell$ and $\Delta(T)$. What kind of performance guarantee can you obtain for a locally optimal tree in this case?

+   **2.9** As given in Exercise 2.5, in the Steiner tree problem we are given an undirected graph $G = (V, E)$ and a set of terminals $R \subseteq V$. A Steiner tree is a tree in $G$ in which all the terminals are connected; a nonterminal need not be spanned. Show that the local search algorithm of Section 2.6 can be adapted to find a Steiner tree whose maximum degree is at most $2\text{OPT} + \lceil \log_2 n \rceil$, where OPT is the maximum degree of a minimum-degree Steiner tree.

+   **2.10** Let $E$ be a set of items, and for $S \subseteq E$, let $f(S)$ give the value of the subset $S$. Suppose we wish to find a maximum value subset of $E$ of at most $k$ items. Furthermore, suppose that $f(\emptyset) = 0$, and that $f$ is *monotone* and *submodular*. We say that $f$ is *monotone* if for any $S$ and $T$ with $S \subseteq T \subseteq E$, then $f(S) \le f(T)$. We say that $f$ is *submodular* if for any $S, T \subseteq E$, then
+   $$f(S) + f(T) \ge f(S \cup T) + f(S \cap T).$$

Show that the greedy $(1 - \frac{1}{e})$-approximation algorithm of Section 2.5 extends to this problem.

+   **2.11** In the *maximum coverage problem*, we have a set of elements $E$, and $m$ subsets of elements $S_1, \dots, S_m \subseteq E$, each with a nonnegative weight $w_j \ge 0$. The goal is to choose $k$ elements such that we maximize the weight of the subsets that are covered. We say that a subset is covered if we have chosen some element from it. Thus we want to find $S \subseteq E$ such that $|S| = k$ and that we maximize the total weight of the subsets $j$ such that $S \cap S_j \neq \emptyset$.

+   (a) Give a $(1 - \frac{1}{e})$-approximation algorithm for this problem.

+   (b) Show that if an approximation algorithm with performance guarantee better than $1 - \frac{1}{e} + \epsilon$ exists for the maximum coverage problem for some constant $\epsilon > 0$, then every NP-complete problem has an $O(n^{O(\log \log n)})$ time algorithm. (Hint: Recall Theorem 1.13.)