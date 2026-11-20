```
y \leftarrow 0
S \leftarrow \emptyset
Repeatedly remove vertices of degree one from G
while there exists a cycle in G do
    Find cycle C with at most 2\lceil \log_2 n \rceil vertices of degree three or more
    Increase y_C until there is some \ell \in C such that \sum_{C': \ell \in C'} y_{C'} = w_\ell
    S \leftarrow S \cup \{\ell\}
    Remove \ell from G
    Repeatedly remove vertices of degree one from G
return S
```

# Algorithm 7.3: Primal-dual algorithm for the feedback vertex set problem (second attempt).

# Theorem 7.4: Algorithm 7.3 is a \((4\lceil \log_2 n \rceil)\)-approximation algorithm for the feedback vertex set problem in undirected graphs.

Proof. As we showed above, the cost of our final solution \(S\) is

```
\(\sum_{i \in S} w_i = \sum_{i \in S} \sum_{C: i \in C} y_C = \sum_{C \in \mathcal{C}} |S \cap C| y_C.\)
```

By construction, \(y_C > 0\) only when \(C\) contains at most \(2\lceil \log_2 n \rceil\) vertices of degree three or more in the graph at the time we increased \(y_C\). Note that at this time \(S \cap C = \emptyset\). By Observation 7.2, each path of vertices of degree two joining two vertices of degree three or more in \(C\) can contain at most one vertex of \(S\). Thus if \(C\) has at most \(2\lceil \log_2 n \rceil\) vertices of degree three or more, it can have at most \(4\lceil \log_2 n \rceil\) vertices of \(S\) overall: possibly each vertex of degree 3 or more is in \(S\), and then at most one of the vertices in the path joining adjacent vertices of degree three or more can be in \(S\). Since as the algorithm proceeds, the degree of a vertex can only go down, we obtain that whenever \(y_C > 0\), \(|S \cap C| \le 4\lceil \log_2 n \rceil\). Thus we have that

```
\(\sum_{i \in S} w_i = \sum_{C \in \mathcal{C}} |S \cap C| y_C \le (4\lceil \log_2 n \rceil) \sum_{C \in \mathcal{C}} y_C \le (4\lceil \log_2 n \rceil) \text{OPT}.\)
```

The important observation of this section is that in order to get a good performance guarantee, one must choose carefully the dual variable to increase, and it is frequently useful to choose a dual variable that is small or minimal in some sense.

The integrality gap of the integer programming formulation (7.4) is known to be \(\Omega(\log n)\), and so a performance guarantee of \(O(\log n)\) is the best we can hope for from a primal-dual algorithm using this formulation. However, this does not rule out obtaining a better performance guarantee by a primal-dual algorithm using a different integer programming formulation of the problem. In Section 14.2, we will show that we can obtain a primal-dual 2-approximation algorithm for the feedback vertex set problem in undirected graphs by considering a more sophisticated integer programming formulation of the problem.