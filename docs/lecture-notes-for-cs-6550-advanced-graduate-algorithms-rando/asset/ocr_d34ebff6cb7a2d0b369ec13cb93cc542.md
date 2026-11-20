constraints. Thus the cost of the optimal LP solution on the input $(V, E')$ and $W'$ is no greater than that on the input $(V, E)$ and $W$.

Since we remove a vertex $v$ from $W$ in each iteration, eventually $W = \emptyset$, and the algorithm computes a minimum spanning tree $F$ on the final set of edges. By Theorem 11.14, this cost is at most the cost of the final linear programming solution. Since the value of the linear program never increases as we modify $E$ and $W$, the cost of the minimum spanning tree is at most the value of initial linear program (11.12).

Furthermore, we removed $v$ from $W$ only if there were at most $b_v + 1$ edges remaining in $E$ incident on $v$. Thus the computed spanning tree can have at most degree $b_v + 1$ for each vertex $v$ in the initial set $W$.

We now turn to the proof of Lemma 11.16. As before, for the basic feasible solution $x$, we use the existence of a laminar collection $\mathcal{L}$ and a set of vertices $Z$ as given in Theorem 11.12. We also need the following lemma.

# Lemma 11.18: For any $e \in E$ such that $x_e = 1$, $\chi_e \in span(\mathcal{L})$.

Proof. By the proof of Theorem 11.12, the laminar collection $\mathcal{L}$ is such that $span(\mathcal{L}) \supseteq span(\mathcal{T})$, where $\mathcal{T}$ is the collection of all tight sets. Notice that if $x_e = 1$ for $e = (u, v)$, then the set $S = \{u, v\}$ is tight, since $x_e = x(E(S)) = |S| - 1 = 1$. Thus $\chi_e = \chi_{E(S)} \in span(\mathcal{T}) \subseteq span(\mathcal{L})$.

We now restate Lemma 11.16 and give its proof.

# Lemma 11.16: For any basic feasible solution $x$ to the linear program (11.12) in which $W \neq \emptyset$, there is some $v \in W$ such that there are at most $b_v + 1$ edges incident on $v$ in $E(x)$.

Proof. Assume the statement of the lemma is false, so that there are at least $b_v + 2$ edges in $E$ incident on every $v \in Z$, with $W \neq \emptyset$. We derive the contradiction via a charging scheme, in which we assign each $v \in Z$ and each $S \in \mathcal{L}$ a certain nonnegative charge, possibly fractional. We will then show by the falsity of the lemma statement, each $v \in Z$ and each $S \in \mathcal{L}$ receives a charge of at least one. This will imply that the total charge is at least $|Z| + |\mathcal{L}| = |E|$. However, we will also show that the total charge assigned must have been strictly less than $|E|$, giving the contradiction. Thus there must exist some $v \in W \neq \emptyset$ such that there are at most $b_v + 1$ edges of $E$ incident on $v$.

To carry out our charging scheme, for each $e \in E$ we assign a charge of $\frac{1}{2}(1 - x_e)$ to each endpoint of $e$ that is in $Z$, and we assign a charge of $x_e$ to the smallest $S \in \mathcal{L}$ that contains both endpoints of $e$, if such an $S$ exists. Note then that have assigned a total charge of at most $(1 - x_e) + x_e = 1$ per edge $e \in E$.

Now we show that each $v \in Z$ and each $S \in \mathcal{L}$ receives a charge of at least one. Each $v \in Z$ receives a charge of $\frac{1}{2}(1 - x_e)$ from each edge of $E$ incident on it. By hypothesis, there are at least $b_v + 2$ edges incident on $v$. Since $v \in Z$ implies $v$ is tight, we know that $\sum_{e \in \delta(v)} x_e = b_v$. Thus the total charge received by $v$ is at least one, since

```
\(\sum_{e \in \delta(v)} \frac{1}{2}(1 - x_e) = \frac{1}{2} \left( |\delta(v)| - \sum_{e \in \delta(v)} x_e \right)\)
\(\ge \frac{1}{2} [(b_v + 2) - b_v]\)
\(= 1.\)
```