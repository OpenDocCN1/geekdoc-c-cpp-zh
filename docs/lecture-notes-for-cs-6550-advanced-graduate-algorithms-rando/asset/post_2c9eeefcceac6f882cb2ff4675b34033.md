
Now we can prove the Lovász Local Lemma using the lemma we just proved.
We want to prove Pr(A) > 0 :

Pr(A) = Pr(∩_{i=1} A_i)
(by the chain rule)
= Pr(A_1) x Pr(A_2 | A_1) x Pr(A_3 | A_1, A_2) x ... x Pr(A_n | A_1, ..., A_{n-1})
= ∏_{i=1} Pr(A_i | ∩_{j<i} A_j)
= ∏_{i=1} (1 - Pr(B_i | ∩_{j<i} A_j))
≥ (1 - 1/(d+1))^n (by the Lemma)
> 0.

but note that this is exp small so it's unclear how to find such a solution.

## Asymmetric Lovász Local Lemma:

For event $B_i$, let $D_i \subseteq \{B_1, ..., B_n\}$ denote its dependencies for $B_i$: (i.e., $B_i$ is independent of $\{B_1, ..., B_n\} \setminus D_i$)

Note, the original form of LLL required that $|D_i| \le Q$.

### Theorem:

If there exists $x_1, ..., x_n \in [0,1)$ s.t. for all $i$, $\Pr(B_i) \le x_i \cdot \prod_{j \in D_i} (1-x_j)$ then, $\Pr(\cap B_i) = \Pr(\cap B_i) \ge \prod (1-x_i) > 0$.

### Proof:

Same proof as the original one except for in the lemma replace $1/(d+1)$ in the RHS by $x_i$

Note, the original form follows from the asymmetric one by setting $x_i = 1/(d+1)$

Disclaimer: These notes have not been subjected to the usual scrutiny according to formal publications. They may be distributed outside this class only with the permission of the Instructor.

## 24.1 Random Walks

Given an undirected graph \( G = (V, E) \), with \( n = |V| \) and \( m = |E| \), a random walk is a stochastic process that starts from a given vertex, and then selects one of its neighbors uniformly at random to visit next.

```
start at v := s
repeat
  pick neighbor u of v u.a.r
  v := u
```

Random walks have many properties that are useful in designing and analyzing algorithms. Most of them are based on the following quantities.

### Definition 24.1

For any two vertices \( u, v \), the **hitting time** from \( u \) to \( v \) is defined as

\( H_{uv} = \text{E}[\# \text{ of steps to reach } v \text{ from } u] \).

### Definition 24.2

For any vertex \( u \), the **cover time** from \( u \) is defined as

\( C_u = \text{E}[\# \text{ steps to visit all vertices starting from } u] \).

\( C(G) \), the cover time of the graph, is defined as \( \max_u C_u \) over all vertices \( u \).

### Definition 24.3

The **mixing time** is (roughly) the number of steps for a random walk to reach its stationary distribution (details in the next class).

### Simple example: (Graph searching)

One motivation for studying cover time is graph searching. Several standard deterministic graph search algorithms exist, such as Depth-First Search (DFS). On a connected undirected graph \( G = (V, E) \), these algorithms run in linear time \( O(|E|) \) and space \( O(|V|) \) (in DFS, this is the space needed to maintain the stack of visited nodes).

On the other hand, random walk provides a very simple randomized algorithm that runs in (expected) time \( O(|V||E|) \) and space \( O(1) \); this algorithm simply performs random walk from some arbitrary vertex \( u \). The expected time until the walk visits all vertices is just the cover time \( C(G) \), which (as we shall see later) is bounded above by \( 2|V||E| \). The space requirement is \( O(1) \) because the algorithm just needs to keep track of the current vertex. Note that this algorithm can be used to test if \( G \) is connected, since if a vertex \( v \) is not visited after \( O(|V||E|) \) steps we can conclude that \( v \) is unlikely to be reachable from \( u \).

## Notes

- The above two algorithms demonstrate a *time-space tradeoff*, in that the product of space and time remains constant. In fact, it turns out that there is a whole spectrum of randomized algorithms spanning this tradeoff [F97].

  \(\forall s \exists \text{algorithm using space } s \text{ and time } \tilde{O}(\frac{|V||E|}{s}) \text{ that visits all (reachable) vertices w.h.p.}\)

  (The notation \(\tilde{O}\) hides logarithmic as well as constant factors.)

- In an important breakthrough, Reingold [R05] showed that the above random walk algorithm could be *derandomized*, thus obtaining a deterministic O(1) space algorithm for graph searching (phrased more precisely as testing whether there is a path between a given pair of vertices u, v. More correctly this is a O(log n) space algorithm, since O(log n) space is needed to record the label of a vertex in an n-vertex graph, and to keep track of the number of steps taken so far.). Since the connectivity problem is a canonical problem solvable in randomized log-space, this seems like a major step towards proving that every randomized log-space algorithm can be derandomized with only a constant factor penalty in space. However, this question remains open (see, e.g., [RTV06] for some interesting approaches). We should also observe that the analogous question for *directed* graphs is much more challenging, since testing connectivity in this case is a complete problem for non-deterministic log-space. Thus a deterministic (or even randomized) log-space algorithm for it would show that even non-determinism buys us nothing in the world of log-space algorithms. Note that the naive random walk approach breaks down here because the cover time on directed graphs can be exponentially large.

The bound on the cover time comes from the following theorem, originally due to Aleliunas et al. [AKLLR79].

### Theorem 24.4

For any connected graph G, C(G) <= 2|E||V|.

We will follow a different route due to Chandra et al. [CRRST89], which is based on an intriguing connection between random walks and electrical networks. Along the way, we will also obtain bounds on hitting times.

## 24.2 Hitting time and commute time

To prove theorem 24.4, we start by proving some properties of the hitting time for a vertex. To do this, we will view the graph as an electrical network, where each edge has unit resistance. (For a detailed treatment of the relationship between random walks and electrical networks, see the classic book by Doyle and Snell [DS84].) When a potential difference is applied between nodes of this network from an external source, current flows in the network in accordance with Kirchhoff's Laws and Ohm's Law:

- **K1:** The total current into and out of a vertex is equal to zero.
- **K2:** The sum of potential differences around any cycle is zero.
- **Ohm's Law:** The current flowing along any edge is equal to \(\frac{\text{pot. difference}}{\text{resistance}}\).

### Definition 24.5

The *effective resistance* R(u, v) between two nodes u and v is the *potential difference* between u and v that is required to send one unit of current from u to v.

![](img/d08f1a80fbb331dd1e331a465c5a9238_887_0.png)

Figure 24.1: Graph as an electrical network

![](img/d08f1a80fbb331dd1e331a465c5a9238_887_1.png)

Figure 24.2: Scenario A

Now we prove a few useful lemmas about hitting times.

Consider first **Scenario A**, in which we inject \(d(x)\) units of current into each node \(x\), and remove all \(2m = \sum_x d(x)\) units of current from node \(v\), where \(d(x)\) denotes the degree of \(x\). (See Figure 24.2.)

### Lemma 24.6

The potential difference \(\phi_{u,v}\) between v and any other node u in Scenario A satisfies \(\phi_{u,v} = H_{u,v}\).

**Proof:** Consider any vertex \(u \in V\). Using Kirchhoff's Laws and Ohm's Law, we have

```
\( d(u) = \sum_{(u,x) \in E} \text{(current } u \to x) \quad \text{(K1)}\)
\( = \sum_{(u,x) \in E} \phi_{u,x} \quad \text{(Ohm)}\)
\( = \sum_{(u,x) \in E} (\phi_{u,v} - \phi_{x,v}) \quad \text{(K2)}\)
\( = d(u)\phi_{u,v} - \sum_{(u,x) \in E} \phi_{x,v}.\)
```

Rearranging thus gives

```
\(\phi_{u,v} + 1 + \frac{1}{d(u)} \sum_{(u,x) \in E} \phi_{x,v}.\) (24.1)
```

In addition, we of course have \(\phi_{u,u} = 0\).

On the other hand, consider the random walk starting from \(u\). Thinking of just the first step of this walk, we see that the hitting time \(H_{u,v}\) satisfies

```
\(H_{u,v} = 1 + \frac{1}{d(u)} \sum_{(u,x) \in E} H_{x,v},\)
```
and again \( H_{u,u} = 0 \). But this is exactly the same system of linear equations as (24.1), satisfied by \( \phi_{u,v} \). Since we know that this system has a unique solution (the potentials are uniquely determined by the current flows), we deduce that \( H_{u,v} = \phi_{u,v} \quad \forall u \in V \).

We now use Lemma 24.6 to deduce a more useful result that expresses the *commute time* \( H_{u,v} + H_{v,u} \) precisely in terms of the effective resistance. (Note that the commute time, unlike the hitting time, is a symmetric quantity.)

### Lemma 24.7

For all \( u,v \), the commute time \( H_{u,v} + H_{v,u} = 2mR_{u,v} \).

**Proof:** The proof makes use of **Scenario B**, which is like Scenario A except that we remove the \( 2m \) units of current from node \( u \) instead of from node \( v \). Denoting potential differences in Scenario B by \( \phi' \), we have, by Lemma 24.6, \( \phi'_{v,u} = H_{v,u} \).

Now consider **Scenario C**, which is like Scenario B but with all the currents reversed. Denoting potential differences in this scenario by \( \phi'' \), we thus have \( \phi''_{u,v} = \phi'_{v,u} = H_{v,u} \).

![](img/d08f1a80fbb331dd1e331a465c5a9238_888_0.png)

Figure 24.3: Scenarios B, C and D

Finally, consider **Scenario D**, which is just the sum of Scenarios A and C. By linearity, and denoting potential differences in Scenario D by \( \phi''' \), we have \( \phi'''_{u,v} = \phi_{u,v} + \phi''_{u,v} = H_{u,v} + H_{v,u} \).

But note that \( \phi'''_{u,v} \) is the potential difference required to move \( 2m \) units of current from \( u \) to \( v \), so by definition it is equal to \( 2mR_{u,v} \). This completes the proof.

## Examples

- **The line graph** Consider \( n+1 \) points on a line. By symmetry, \( H_{0n} = H_{n0} \). Also, \( H_{0n} + H_{n0} = 2mR_{0n} = 2 \times n \times n = 2n^2 \). Thus, \( H_{0n} = H_{n0} = n^2 \). (This is in accordance with the result we obtained earlier using the martingale optional stopping theorem.)
