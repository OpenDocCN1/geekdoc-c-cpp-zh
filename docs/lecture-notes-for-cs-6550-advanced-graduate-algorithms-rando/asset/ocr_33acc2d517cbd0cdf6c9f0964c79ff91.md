![](bbox=[0.35, 0.1, 0.65, 0.2])

Figure 24.5: Traversal of a spanning tree

$R_{x,y} \le 1$, we have

$$C(G) = \max_{u \in V} C(u) \le \sum_{(x,y) \in T} (H_{xy} + H_{yx})$$ 
$$= 2m \sum_{(x,y) \in T} R_{xy} \quad \text{(using Lemma 24.7)}$$ 
$$\le 2|E||V| \quad \text{(as each } R_{xy} \le 1\text{).}$$

This completes the proof.

Let us examine the bounds given by the above theorem for a few graphs.

+   1. **The line graph**
+   For the line graph with $n+1$ vertices and $n$ edges, we get
+   $$C(G) \le 2 \times n \times (n+1) \approx 2n^2$$
+   Also, we know that $C(G) \ge H_{on} = n^2$. Thus, the bound is tight up to constants in this case.

+   2. **The lollipop graph**
+   Application of the theorem to the lollipop graph gives
+   $$C(G) \le 2 \times \Theta(n^2) \times n = \Theta(n^3)$$.

Again, one can see that it is tight in this case as $C(G) \ge H_{cu} = \Theta(n^3)$. In fact, a result by Feige [F95:1] shows that the lollipop graph is extremal for cover times, i.e., it has the highest cover time amongst all graphs with $n$ vertices. The value of its cover time is shown to be $C(G) = \frac{4}{27}n^3 + o(n^3)$.

+   3. **The complete graph**
+   For the complete graph on $n$ vertices, we get $C(G) \le 2|E||V| = \Theta(n^3)$. However, in this case we can easily derive a better bound. At each step, the random walk has a $1/(n-1)$ chance of visiting every vertex other than the current one. If we add self-loops, this can only increase the cover time. Now the problem becomes the same as coupon collecting, with the probability of visiting any vertex being $1/n$ at each step. Thus the cover time is $C(G) = (1+o(1))n \ln n$, which is dramatically less than the above estimate. Incidentally, it has been shown in [F95:2] that this is asymptotically the smallest possible cover time for any $n$-vertex graph, though the complete graph is not quite extremal here.

The above examples illustrate a possibly counter-intuitive property of cover times (and hitting times): they are not monotonic w.r.t. adding edges to the graph. Starting with the line graph, whose cover time is $\Theta(n^2)$, we can add edges to obtain the lollipop, with larger cover time $\Theta(n^3)$; adding further edges we obtain the complete graph, whose cover time is less than both of these.

Our final theorem gives upper and lower bounds on the cover time of a graph that are within a logarithmic factor of one another. The bounds are in terms of the resistance of the graph, defined as $R = \max_{u,v \in V} R_{uv}$.