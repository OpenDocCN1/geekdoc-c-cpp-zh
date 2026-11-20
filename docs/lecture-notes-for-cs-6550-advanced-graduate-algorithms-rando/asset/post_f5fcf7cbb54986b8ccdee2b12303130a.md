
![](img/d08f1a80fbb331dd1e331a465c5a9238_329_0.png)

![](img/d08f1a80fbb331dd1e331a465c5a9238_329_1.png)

Figure 2.6: Illustration of lower bound on OPT. The vertices in S have white centers. If the bold edges are deleted, every potential edge for joining the resulting connected components has an endpoint in S.

### Theorem 2.20: The algorithm finds a locally optimal tree in polynomial time.

Proof. To prove that the algorithm runs in polynomial time, we will use a *potential function* argument. The idea of such an argument is that the function captures the current state of the algorithm, and that we can determine upper and lower bounds on this function for any feasible solution, as well as a lower bound on the amount that the function must decrease after each move. In this way, we can bound the number of moves possible before the algorithm must terminate, and of course, the resulting tree must therefore be locally optimal.

For a tree $T$, we let the potential of $T$, $\Phi(T)$, be $\Phi(T) = \sum_{v \in V} 3^{d_T(v)}$. Note that $\Phi(T) \le n3^{\Delta(T)}$, and so the initial potential is at most $n3^n$. On the other hand, the lowest possible potential is for a Hamiltonian path, which has potential $2 \cdot 3 + (n-2)3^2 > n$. We will show that for each move, the potential function of the resulting tree is at most $1 - \frac{2}{27n^3}$ times the potential function previously.

After $\frac{27}{2}n^4 \ln 3$ local moves, the conditions above imply that the potential of the resulting tree is at most

\(\left(1 - \frac{2}{27n^3}\right)^{\frac{27}{2}n^4 \ln 3} \cdot (n^{3n}) \le e^{-n \ln 3} \cdot (n^{3n}) = n,\)

using the fact that $1 - x \le e^{-x}$. Since the potential of a tree is greater than $n$, after \(O(n^4)\) local moves there must be no further local moves possible, and the tree must be locally optimal.

We must still prove the claimed potential reduction in each iteration. Suppose the algorithm reduces the degree of a vertex \(u\) from \(i\) to \(i-1\), where \(i \ge \Delta(T) - \ell\), and adds an edge \((v, w)\). Then the increase in the potential function due to increasing the degree of \(v\) and \(w\) is at most \(2 \cdot (3^{i-1} - 3^{i-2}) = 4 \cdot 3^{i-2}\), since the degree of \(v\) and \(w\) can be increased to at most \(i-1\). The decrease in the potential function due to decreasing the degree of \(u\) is \(3^i - 3^{i-1} = 2 \cdot 3^{i-1}\). Observe that

\(3^\ell \le 3 \cdot 3^{\log_2 n} \le 3 \cdot 2^{\log_2 n} = 3n^2.\)

Therefore, the overall decrease in the potential function is at least

\(2 \cdot 3^{i-1} - 4 \cdot 3^{i-2} = \frac{2}{9}3^i \ge \frac{2}{9}3^{\Delta(T)-\ell} \ge \frac{2}{27n^2}3^{\Delta(T)} \ge \frac{2}{27n^3}\Phi(T).\)

Thus, for the resulting tree \(T'\) we have that \(\Phi(T') \le (1 - \frac{2}{27n^3})\Phi(T)\). This completes the proof.

By slightly adjusting the parameters within the same proof outline, we can actually prove a stronger result. Given some constant \(b > 1\), suppose we perform local changes on nodes of degree at least \(\Delta(T) - \lceil \log_b n \rceil\). Then it is possible to show the following.

### Corollary 2.21: The local search algorithm runs in polynomial time and results in a spanning tree \(T\) such that \(\Delta(T) \le b \text{OPT} + \lceil \log_b n \rceil\).

In Section 9.3, we will prove still stronger result: we can give a polynomial-time algorithm that finds a spanning tree \(T\) with \(\Delta(T) \le \text{OPT} + 1\). Given that it is NP-hard to determine whether a spanning tree has degree exactly OPT, this is clearly the best possible result that can be obtained. In the next section, we give another result of this type for the edge coloring problem. In Section 11.2, we will show that there are interesting extensions of these results to the case of spanning trees with costs on the edges.

![](img/d08f1a80fbb331dd1e331a465c5a9238_331_0.png)

![](img/d08f1a80fbb331dd1e331a465c5a9238_331_1.png)

Figure 2.7: A graph with a 3-edge-coloring.

Figure 2.8: The Petersen graph. This graph is not 3-edge-colorable.

## 2.7 Edge coloring

To conclude this chapter, we give an algorithm that has the elements of both a greedy algorithm and a local search algorithm: it attempts to make progress in a greedy way, but when blocked it makes local changes until progress can be made again.

The algorithm is for the problem of finding an *edge coloring* of a graph. An undirected graph is *k-edge-colorable* if each edge can be assigned exactly one of k colors in such a way that no two edges with the same color share an endpoint. We call the assignment of colors to edges a *k-edge-coloring*. For example, Figure 2.7 shows a graph with a 3-edge-coloring. An analogous notion of *vertex coloring* will be discussed in Sections 5.12, 6.5, and 13.2.

For a given graph, we would like to obtain a k-edge-coloring with k as small as possible. Let \(\Delta\) be the maximum degree of a vertex in the given graph. Clearly, we cannot hope to find a k-edge-coloring with \(k < \Delta\), since at least \(\Delta\) different colors must be incident to any vertex of maximum degree. Note that this shows that the coloring given in Figure 2.7 is optimal. On the other hand, consider the example in Figure 2.8, which is called the *Petersen graph*; it is not too hard to show that this graph is not 3-edge-colorable, and yet it is easy to color it with four colors. Furthermore, the following has been shown.

### Theorem 2.22: For graphs with \(\Delta = 3\), it is NP-complete to decide whether the graph is 3-edge-colorable or not.

In this section, we give a polynomial-time algorithm that will find a $(\Delta + 1)$-edge-coloring for any graph. Given the NP-completeness result, it is clearly the best we can hope to do unless P = NP.

We give the algorithm and its analysis in the proof of the theorem below. We repeatedly find an uncolored edge $(u, v)$ and attempt to color it with one of the $\Delta + 1$ colors. If no color is available such that coloring $(u, v)$ would result in a $(\Delta + 1)$-edge-coloring, then we show that it is possible to locally change some of the edge colors in such a way that we can correctly color $(u, v)$. 

### Theorem 2.23: There is a polynomial-time algorithm to find a $(\Delta + 1)$-edge-coloring of a graph.

Proof. Our algorithm will start with a completely uncolored graph. In each iteration of the algorithm we will take some uncolored edge and color it. This will be done in such a way that the algorithm maintains a *legal* coloring of the graph at the beginning of each iteration of the main loop; that is, for any vertex $v$ in the graph, no two colored edges incident on $v$ have the same color, and at most $\Delta + 1$ distinct colors have been used. Clearly this is true initially, when the entire graph is uncolored. We show that this invariant is maintained throughout the course of each iteration. In the argument that follows, we say that a vertex $v$ lacks color $c$ if an edge of color $c$ is not incident on $v$.

We summarize the algorithm in Algorithm 2.3, and now explain it in detail. Let $(u, v_0)$ be the selected uncolored edge. We then construct a sequence of edges $(u, v_0), (u, v_1), \dots$ and colors $c_0, c_1 \dots$. We will use this sequence to do some local recoloring of edges so that we can correctly color the uncolored edge. Note that since we are maintaining a legal coloring of $\Delta + 1$ colors, and the maximum degree is $\Delta$, each vertex must lack at least one of the $\Delta + 1$ colors. To build this sequence of edges, consider the current vertex $v_i$, starting initially with $v_0$: if $v_i$ lacks a color that $u$ also lacks, then we let $c_i$ be this color, and the sequence is complete. If not, then choose the color $c_i$ arbitrarily from among those that $v_i$ lacks; note that $u$ will not lack this color. If this color has not appeared in the sequence $c_0, c_1, \dots$ to this point, then we let $v_{i+1}$ be the vertex such that $(u, v_{i+1})$ is the edge incident to $u$ of color $c_i$, and this extends our sequence (sometimes called a *fan sequence*) one edge further. If we have that $c_i = c_j$, where $j < i$, then we also stop building our sequence. (See Figure 2.9 for an example of this construction.)

We need to argue that this process terminates either in the case that $u$ and $v_i$ lack the same color $c_i$, or that we have $c_i = c_j$ for some $j < i$. Let $d$ be the number of edges incident to $u$ that are currently colored. Suppose the sequence reaches vertex $v_d$ without terminating. If there is no color $c_d$ that both $u$ and $v_d$ lack, then any color that $v_d$ lacks is one that $u$ does not lack, which must be one of the colors on the edges $(u, v_1), \dots, (u, v_{d-1})$. Hence, the color we choose for $c_d$ must be the same as one of the previous colors $c_0, \dots, c_{d-1}$. 

Suppose we complete the sequence because we find some $c_i$ that both $u$ and $v_i$ lack. This case is easy: we recolor edges $(u, v_j)$ with color $c_j$ for $j = 0, \dots, i$; call this *shifting recoloring*. This situation and the resulting recoloring are depicted in Figure 2.10. In effect, we shift the uncolored edge to $(u, v_i)$ and color it with $c_i$ since both $u$ and $v_i$ lack $c_i$. The recoloring is correct since we know that each $v_j$ lacks $c_j$ and for $j < i$, $c_j$ was incident on $u$ previously via the edge $(u, v_{j+1})$, which we now give another color.

Now consider the remaining case, where we complete the sequence because $c_i = c_j$ for some $j < i$. This situation and its recoloring are given in Figure 2.11. We shift the uncolored edge to $(u, v_j)$ by recoloring edges $(u, v_k)$ with color $c_k$ for $0 \le k < j$ and uncoloring edge $(u, v_j)$; this is correct by the same argument as above. Now $v_i$ and $v_j$ lack the same color $c = c_i = c_j$.
