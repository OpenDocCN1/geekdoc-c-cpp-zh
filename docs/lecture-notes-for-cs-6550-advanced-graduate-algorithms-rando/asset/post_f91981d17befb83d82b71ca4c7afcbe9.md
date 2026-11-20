
$i_\ell$ and $i_m$, that is, the total cost of the edges $(i_\ell, i_{\ell+1}), \dots, (i_{m-1}, i_m)$. In total, the cost of the tour is at most the total cost of all of the edges in the Eulerian graph, which is at most 2 OPT. Hence, we have also analyzed this *double-tree algorithm*.

### **Theorem 2.12:** The *double-tree algorithm* for the metric traveling salesman problem is a 2-approximation algorithm.

This technique of “skipping over” previously visited cities and bounding the cost of the resulting tour in terms of the total cost of all the edges is sometimes called *shortcutting*.

The bigger message of the analysis of the double-tree algorithm is also quite useful: if we can efficiently construct an Eulerian subgraph of the complete input graph, for which the total edge cost is at most \(\alpha\) times the optimal value of the TSP input, then we have derived an \(\alpha\)-approximation algorithm as well. This strategy can be carried out to yield a 3/2-approximation algorithm.

Consider the output from the minimum spanning tree computation. This graph is certainly not Eulerian, since any tree must have nodes of degree one, but it is possible that not many nodes have odd degree. Let \(O\) be the set of odd-degree nodes in the minimum spanning tree. For any graph, the sum of its node degrees must be even, since each edge in the graph contributes 2 to this total. The total degree of the even-degree nodes must also be even (since we are adding a collection of even numbers), but then the total degree of the odd-degree nodes must also be even. In other words, we must have an even number of odd-degree nodes; \(|O| = 2k\) for some positive integer \(k\).

Suppose that we pair up the nodes in \(O\): \((i_1, i_2), (i_3, i_4), \dots, (i_{2k-1}, i_{2k})\). Such a collection of edges that contain each node in \(O\) exactly once is called a *perfect matching* of \(O\). One of the classic results of combinatorial optimization is that given a complete graph (on an even number of nodes) with edge costs, it is possible to compute the perfect matching of minimum total cost in polynomial time. Given the minimum spanning tree, we identify the set \(O\) of odd-degree nodes with even cardinality, and then compute a minimum-cost perfect matching on \(O\). If we add this set of edges to our minimum spanning tree, we have constructed an Eulerian graph on our original set of cities: it is connected (since the spanning tree is connected) and has even degree (since we added a new edge incident to each node of odd degree in the spanning tree). As in the double-tree algorithm, we cannot shortcut this graph to produce a tour of no greater cost. This algorithm is known as *Christofides’ algorithm*.

### **Theorem 2.13:** Christofides’ algorithm for the metric traveling salesman problem is a 3/2-approximation algorithm.

*Proof.* We want to show that the edges in the Eulerian graph produced by the algorithm have total cost at most \(\frac{3}{2}\) OPT. We know that the minimum spanning tree edges have total cost at most OPT. So we need only show that the perfect matching on \(O\) has cost at most OPT / 2. This is surprisingly simple.

First observe that there is a tour on just the nodes in \(O\) of total cost at most OPT. This again uses the shortcutting argument. Start with the optimal tour on the entire set of cities, and if for two cities \(i\) and \(j\), the optimal tour between \(i\) and \(j\) contains only cities that are not in \(O\), then include edge \((i, j)\) in the tour on \(O\). Each edge in the tour corresponds to disjoint paths in the original tour, and hence by the triangle inequality, the total length of the tour on \(O\) is no more than the length of the original tour.

Now consider this “shortcut” tour on the node set \(O\). Color these edges red and blue, alternating colors as the tour is traversed. This partitions the edges into two sets, the red set and the blue set; each of these is a perfect matching on the node set \(O\). In total, these two

```
$S \leftarrow \emptyset$
while $|S| < k$ do
  \( i \leftarrow \arg \max_{i \in B} v(S \cup \{i\}) - v(S) \)
  \( S \leftarrow S \cup \{i\} \)
return \( S \)
```

Algorithm 2.2: A greedy approximation algorithm for the float maximization problem.

edge sets has cost at most OPT. Thus, the cheaper of these two sets has cost at most OPT / 2. Hence, there is a perfect matching on \(O\) of cost at most OPT / 2. Therefore, the algorithm to find the minimum-cost perfect matching must find a matching of cost at most OPT / 2, and this completes the proof of the theorem.

Remarkably, no better approximation algorithm for the metric traveling salesman problem is known. However, substantially better algorithms might yet be found, since the strongest negative result is as follows.

### **Theorem 2.14:** Unless P = NP, for any constant \(\alpha < \frac{220}{219} \approx 1.0045\), no \(\alpha\)-approximation algorithm for the metric TSP exists.

We can give better approximation algorithms for the problem in special cases. In Section 10.1, we will see that it is possible to obtain a polynomial-time approximation scheme in the case that cities correspond to points in the Euclidean plane and the cost of traveling between two cities is equal to the Euclidean distance between the corresponding two points.

## 2.5 Maximizing float in bank accounts

In the days before quick electronic check clearing, it was often advantageous for large corporations to maintain checking accounts in various locations in order to maximize float. The float is the time between making a payment by check and the time that the funds for that payment are deducted from the company's banking account. During that time, the company can continue to accrue interest on the money. Float can also be used by scam artists for check kiting: covering a deficit in the checking account in one bank by writing a check against another account in another bank that also has insufficient funds — then a few days later covering this deficit with a check written against the first account.

We can model the problem of maximizing float as follows. Suppose we wish to open up to \( k \) bank accounts so as to maximize our float. Let \( B \) be the set of banks where we can potentially open accounts, and let \( P \) be the set of payees to whom we regularly make payments. Let \( v_{ij} \ge 0 \) be the value of the float created by paying payee \( j \in P \) from bank account \( i \in B \); this may take into account the amount of time it takes for a check written to \( j \) to clear at \( i \), the interest rate at bank \( i \), and other factors. Then we wish to find a set \( S \subseteq B \) of banks at which to open accounts such that \( |S| \le k \). Clearly we will pay payee \( j \in P \) from the account \( i \in S \) that maximizes \( v_{ij} \). So we wish to find \( S \subseteq B, |S| \le k \), that maximizes \(\sum_{j \in P} \max_{i \in S} v_{ij} \). We define \( v(S) \) to be the value of this objective function for \( S \subseteq B \).

A natural greedy algorithm is as follows: we start with \( S = \emptyset \), and while \( |S| < k \), find the bank \( i \in B \) that most increases the objective function, and add it to \( S \). This algorithm is summarized in Algorithm 2.2.

We will show that this algorithm has a performance guarantee of \( 1 - \frac{1}{e} \). To do this, we require the following lemma. We let \( O \) denote an optimal solution, so that \( O \subseteq B \) and \( |O| \le k \).

### **Lemma 2.15:** Let $S$ be the set of banks at the start of some iteration of Algorithm 2.2, and let $i \in B$ be the bank chosen in the iteration. Then

$$v(S \cup \{i\}) - v(S) \ge \frac{1}{k}(v(O) - v(S)).$$

To get some intuition of why this is true, consider the optimal solution $O$. We can allocate shares of the value of the objective function $v(O)$ to each bank $i \in O$: the value $v_{ij}$ for each $j \in P$ can be allocated to a bank $i \in O$ that attains the maximum of $\max_{i \in O} v_{ij}$. Since $|O| \le k$, some bank $i \in O$ is allocated at least $v(O)/k$. So after choosing the first bank $i$ to add to $S$, we have $v(\{i\}) \ge v(O)/k$. Intuitively speaking, there is also another bank $i' \in O$ that is allocated at least a $1/k$ fraction of whatever wasn't allocated to the first bank, so that there is an $i'$ such that $v(S \cup \{i'\}) - v(S) \ge \frac{1}{k}(v(O) - v(S))$, and so on.

Given the lemma, we can prove the performance guarantee of the algorithm.

### **Theorem 2.16:** Algorithm 2.2 gives a $(1 - \frac{1}{e})$-approximation algorithm for the float maximization problem.

*Proof.* Let $S^t$ be our greedy solution after $t$ iterations of the algorithm, so that $S^0 = \emptyset$ and $S = S^k$. Let $O$ be an optimal solution. We set $v(\emptyset) = 0$. Note that Lemma 2.15 implies that $v(S^t) \ge \frac{1}{k}v(O) + (1 - \frac{1}{k})v(S^{t-1})$. By applying this inequality repeatedly, we have

$$
\begin{aligned}
v(S) &= v(S^k) \\
&\ge \frac{1}{k}v(O) + \left(1 - \frac{1}{k}\right) v(S^{k-1}) \\
&\ge \frac{1}{k}v(O) + \left(1 - \frac{1}{k}\right) \left(\frac{1}{k}v(O) + \left(1 - \frac{1}{k}\right) v(S^{k-2})\right) \\
&\ge \frac{v(O)}{k} \left(1 + \left(1 - \frac{1}{k}\right) + \left(1 - \frac{1}{k}\right)^2 + \cdots + \left(1 - \frac{1}{k}\right)^{k-1}\right) \\
&= \frac{v(O)}{k} \cdot \frac{1 - (1 - \frac{1}{k})^k}{1 - (1 - \frac{1}{k})} \\
&= v(O) \left(1 - \left(1 - \frac{1}{k}\right)^k\right) \\
&\ge v(O) \left(1 - \frac{1}{e}\right),
\end{aligned}
$$

where in the final inequality we use the fact that $1 - x \le e^{-x}$, setting $x = 1/k$.

To prove Lemma 2.15, we first prove the following.

### **Lemma 2.17:** For the objective function $v$, for any $X \subseteq Y$ and any $\ell \notin Y$,

$$v(Y \cup \{\ell\}) - v(Y) \le v(X \cup \{\ell\}) - v(X).$$

*Proof.* Consider any payee $j \in P$. Either $j$ is paid from the same bank account in both $X \cup \{\ell\}$ and $X$, or it is paid by $\ell$ from $X \cup \{\ell\}$ and some other bank in $X$. Consequently,

$$v(X \cup \{\ell\}) - v(X) = \sum_{j \in P} \left( \max_{i \in X \cup \{\ell\}} v_{ij} - \max_{i \in X} v_{ij} \right) = \sum_{j \in P} \max \left\{ 0, \left( v_{\ell j} - \max_{i \in X} v_{ij} \right) \right\}. \tag{2.6}$$
