Therefore, the overall expected assignment cost is at most

```
\sum_{j \in D} \sum_{i \in F} c_{ij} x_{ij}^* + \frac{3}{e} \sum_{j \in D} v_j^*,
```

and the overall expected cost is

```
\sum_{i \in F} f_i y_i^* + \sum_{j \in D} \sum_{i \in F} c_{ij} x_{ij}^* + \frac{3}{e} \sum_{j \in D} v_j^* \le \text{OPT} + \frac{3}{e} \cdot \text{OPT} = \left( 1 + \frac{3}{e} \right) \text{OPT}.
```

We can improve the algorithm to a $(1 + \frac{2}{e})$-approximation algorithm by making a small change to how client $j_k$ is selected in the $k$th iteration, and by tightening the analysis. Following our notation in Section 5.8, we let $C_j^*$ be the assignment cost incurred by $j$ in the LP solution, so that $C_j^* = \sum_{i \in F} c_{ij} x_{ij}^*$. As in our algorithm in that section, in the $k$th iteration, we choose the client $j$ that minimizes $v_j^* + C_j^*$ instead of choosing the client that minimizes $v_j^*$.

Let $p_j$ denote the probability that no neighbor of client $j$ is opened by the algorithm; we know $p_j \le \frac{1}{e}$. The analysis in the theorem above is slightly loose in the sense that in analyzing the expected assignment cost, we bounded the probability that some neighbor of $j$ is opened by 1. We can use the following lemma to make this part of the analysis slightly tighter. The proof of the lemma is quite technical, and so we omit it.

# Lemma 12.4: Let $A_j$ be the expected assignment cost for $j$ given that no neighbor of $j$ is opened. Then the expected assignment cost of client $j \in D$ is at most $(1 - p_j)C_j^* + p_j A_j$.

In the algorithm of Figure 12.1, we chose client $j_k$ in the $k$th iteration to minimize $v_j^*$, which gave us a bound $A_j \le 3v_j^*$. By choosing $j_k$ to minimize $v_j^* + C_j^*$, we have that $A_j \le 2v_j^* + C_j^*$ (as in the analysis of Theorem 5.19). Thus we get that the expected assignment cost of the modified algorithm is

```
$(1 - p_j)C_j^* + p_j(2v_j^* + C_j^*) = C_j^* + 2p_j v_j^* \le C_j^* + \frac{2}{e} v_j^*.$
```

Given that the expected facility cost is at most $\sum_{i \in F} f_i y_i^*$, we get that the overall expected cost is at most

```
$\sum_{i \in F} f_i y_i^* + \sum_{j \in D} C_j^* + \frac{2}{e} \sum_{j \in D} v_j^* \le \text{OPT} + \frac{2}{e} \text{OPT}.$
```

This yields the following theorem.

# Theorem 12.5: Algorithm 12.1, modified to choose $j_k$ to minimize $v_j^* + C_j^*$, is a $(1 + \frac{2}{e})$-approximation algorithm for the uncapacitated facility location problem, where $1 + \frac{2}{e} \approx 1.736$.

# 12.2 The single-source rent-or-buy problem

In this section, we consider the single-source rent-or-buy problem. The input for the problem is an undirected graph $G = (V, E)$ with edge costs $c_e \ge 0$ for all $e \in E$, a root vertex $r \in V$, a set of terminals $X \subseteq V$; and a parameter $M > 1$. We need to design a network connecting all terminals to the root; for each terminal we specify a path of edges from the terminal to the root. We say that a terminal uses an edge if the edge is on the terminal's path to the root. To