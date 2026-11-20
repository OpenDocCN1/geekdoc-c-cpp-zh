
## 22.3 The Dual

The dual$^2$ of the above LP is:

max \(\sum_{(S \text{ separating } T)} y_S\) subject to
\(\sum_{e \in \delta(S)} y_S \le c_e \quad \forall e \in E\)
\(y_S \in \{0, 1\} \quad \forall S \text{ separating } T\)
(Dual)

Can we give an interpretation to this ILP? In the previous lecture we saw that the dual of a linear programming formulation for Vertex Cover was an ILP formulation for Maximum Matching (given a constant cost function).

Assume \(c_e = 1\) for all edges. Since each set \(S\) separates \(T\) in the graph, we are looking for a maximum collection of separating sets. However the constraint \(\sum_{e \in \delta(S)} y_S \le c_e = 1\) tells us that we only consider edge-disjoint separating sets. Hence we are simply looking for a largest collection of edge-disjoint cuts.

We relax this LP dropping the constraints \(x_e \in \{0, 1\}\) and only require \(y_S \ge 0\).

## 22.4 Motivation for the algorithm

By complementary slackness conditions we are interested in having some or all of the constraints be tight. Hence we can imagine growing some of the \(y_S\)’s evenly until one of the constraints is tight (herein _complains_). Then at this point we could choose the edge \(e\) corresponding to the complaining constraint, and for all \(S\) containing edge \(e\) we fix \(y_S\) at its current value. We then could keep going and pick some more edges when the corresponding constraint complains, until we’re done.

However, initially the easiest way to separate \(T\) is separating one of the terminals from the rest...

## 22.5 The algorithm

We initialize a set of components \(\mathcal{C} = \{(M_C(x), T_C(x)) : x \in T\}\), where we \(M_C(x) = \{y_{\{x\}}\}\) and \(T_C(x) = (\{x\}, \emptyset)\) for each terminal \(x\). That is, \(T_C\) is initialized to the tree consisting of terminal \(x\) and no edges. Also, \(M_C\), referred to as the _moat_ of the component, will always be a set of dual variables \(y_S\) such that \(x \in S\) for each terminal \(x\) in \(C\) (later on the components will contain more than one terminal, as we will see). It will always be the case that \(C \in M_C\).

Throughout the algorithm we maintain the invariant that if \(C \in \mathcal{C}\), then the vertices of \(T_C\) separate \(T\).

Initialize a forest \( F = (T, o) \). At the end of the algorithm \( F \) will be our Steiner tree. Another invariant will be that the forest \( F \) will always be a subgraph of the union of the \( T_C \)’s, and that the restriction of \( F \) to a particular \( C \) is a tree.

Initialize all dual variables \( y_S = 0 \) and initialize a "time" variable \( t = 0 \).

We gradually increase \( t \), and for all \( C \in \mathcal{C} \) we increase \( y_C \) at the same rate as \( t \). That is, for every time interval \( (t, t + \Delta t) \) in which we don't alter \( \mathcal{C} \), we increase each \( y_C \) by \( \Delta t \). Notice that in any time interval we are growing exactly one of the variables in the moat of each component \( C \), namely \( y_C \). And \( M_C \setminus \{y_C\} \) is nothing but the set of variables that we have grown in the "history" of \( C \), which we will later use for our analysis.

Every once in a while, at time \( t \) one of the constraints \( \sum_{e \in \delta(S)} y_S \le c_e \) becomes tight for some edge \( e \). By construction, we know that one of the endpoints of this edge is in one of the components \( C_i \) of \( \mathcal{C} \). Let \( u \) be this endpoint and let \( v \) be the endpoint which is not in \( C_i \).

Case 1: \( v \) belongs to some other component \( C_j \). Then we combine \( C_i \) and \( C_j \) into a new component \( C' \). We set \( T_{C'} = T_{C_i} \cup T_{C_j} + e \). That is, we combine the two trees into a larger tree. By invariant, the restriction of \( F \) to each of these two components is a tree, so the combined tree \( T_{C'} \) contains a path \( p \) connecting \( F \cap C_i \) and \( F \cap C_j \). We add \( p \) (its vertices and edges) to our forest \( F \), which now has one less component (and so does \( \mathcal{C} \)).

We also combine the moats by setting \( M_{C'} = M_{C_i} \cup M_{C_j} \)

Case 2: \( v \) does not belong to any component in \( \mathcal{C} \). Then we simply add \( v \) to \( V(T_C) \) and \( e \) to \( E(T_C) \). We also add variable \( y_{C \cup \{v\}} \) to \( M_{C_i} \)

We stop when there is only one component. By construction, at this point \( F \) is a tree connecting all the terminals. The moat of each component keeps track of all the dual variables that we have increased for that component. So the moat of the one component left at the end contains all the dual variables which have been charged throughout the algorithm.

## 22.6 Performance analysis

Define \( F_C \) to be the restriction of \( F \) to component \( C \), and define \( y(C) = \sum_{S \in M_C} y_S \) and \( cost(C) = \sum_{e \in E(F_C)} c_e \)

Claim: At any time \( t \), for any component \( C \) we have \( cost(C) \le 2(y(C) - t) \)

This holds at t = 0 since y(C) = cost(C) = 0 for any component C.

Now we assume that it holds at time t, and show that it holds at time t + Δt for some Δt > 0.

Case 1: There is a collision at time t (case 1 of the algorithm).

Let C1 and C2 be the two components that collide.

Then by construction y(C) = y(C1) + y(C2) and cost(C) = cost(C1) + cost(C2) + 2t

But by the inductive hypothesis we have: cost(C1) ≤ 2(y(C1) − t) cost(C2) ≤ 2(y(C2) − t) so cost(C) = cost(C1) + cost(C2) + 2t ≤ 2(y(C1) + y(C2) − t) = 2(y(C) − t)

Case 2: There is no collision in time interval [t, t + Δt) (case 2 of the algorithm).

Then by construction y_new(C) = y_old(C) + Δt and cost_new(C) = cost_old(C)

But by the inductive hypothesis we have cost_old(C) ≤ 2(y_old(C) − t) so cost_new(C) = cost_old(C) ≤ 2(y_old(C) + Δt − (t + Δt)) = 2(y_new(C) − (t + Δt)) ■(Claim)

We can think of each of the components as a company making money. Each company always has 2t money in its bank account, where t is the time since the company was founded, and all of these companies are founded at the same time.

Companies make money Δt for every interval of time Δt that goes by, unless there is a merge. Every once in a while, at some time t, two companies will merge. Merging costs them 2t, and since each of them has then a savings of 2t, they combined have 4t money, so they spend 2t in the merge and still have 2t to put in the bank.

For the final analysis, note that y_final(C) ≤ |T| * t_final since there are at most |T| components at any point in the course of the algorithm, so for every interval of time of length Δt, the total value being added to the moats is at most |T| * Δt.

Hence by this observation we have:

```
cost_{final}(\mathcal{C}) \le 2(y_{final}(C) - t_{final})
\le 2(y_{final}(C) - \frac{y_{final}(C)}{|T|})
\le 2(1 - \frac{1}{|T|})y_{final}(C)
```

so we have a \(2(1 - \frac{1}{|T|})\)-approximation.

Disclaimer: These notes have not been subjected to the usual scrutiny reserved for formal publications.

## 15.1 Lovasz Local Lemma

Definition 15.1 For events $\mathcal{E}$ and $\mathcal{F}$, $\mathcal{E}$ is mutually independent of $\mathcal{F}$ if:

Pr($\mathcal{E}|\mathcal{F}$) = Pr($\mathcal{E}$).

Moreover, for a set of events $(\mathcal{F}_i) = \{\mathcal{F}_1, \mathcal{F}_2, \cdots, \mathcal{F}_l\}$, then $\mathcal{E}$ is mutually independent of the set $(\mathcal{F}_i)$ if for all subsets $\mathcal{F} \subset (\mathcal{F}_i) = \{\mathcal{F}_1, \mathcal{F}_2, \cdots, \mathcal{F}_l\}$,

Pr($\mathcal{E}|\mathcal{F}$) = Pr($\mathcal{E}$).

Definition 15.2 We denote good event as $\mathcal{G}$, for example, in k-SAT problem f, $\mathcal{G}$ is event that f is satisfied by random assignment. If Pr($\mathcal{G}$) > 0, then f is satisfiable. In k-SAT, $\mathcal{G} = \cap_{i=1}^m \mathcal{G}_i$, where $\mathcal{G}_i$ is clause i is satisfied. Given that Pr($\mathcal{B}_i$) $\le p < 1$, where $\mathcal{B}_i = \overline{\mathcal{G}_i}$, and $\mathcal{G}_i$'s are independent, we have that

Pr($\mathcal{G}_i$) $\ge 1 - p$

### 15.1.1 Lemma 15.3

Lemma 15.3 For Ek-SAT (=CNF) problem f, where clause has size k. With random assignment ($p = \frac{1}{2}$, and $e(d+1)p \le 1$ where $d \ge e$), if no variable appears in more than $\frac{2^{k-3}}{k}$ clauses, then $\mathcal{F}$ is satisfiable.

Observation: Let $\mathcal{G}_i$ be the i-th clause being satisfied, and $\mathcal{B}_i = \overline{\mathcal{G}_i}$ be the i-th clause not being satisfied. We have

Pr($\mathcal{B}_i$) = $2^{-k}$

and

$d \le k \times \frac{2^{k-2}}{k} = 2^{k-2}$

therefore, we have

Pr($\mathcal{B}_i$) = $2^{-k} = \frac{1}{4d} \le p \le \frac{1}{e(d+1)}$.

### 15.1.2 Lemma 15.4

Lemma 15.4 $\forall S \subset \{1, 2, \cdots, n\}$, if $e(d+1)p \le 1$, then Pr($\mathcal{B}_i | \cap_{j \in S} \mathcal{G}_j$) $\le \frac{1}{d+1}$. That is, Pr($\mathcal{G}_i | \cap_{j \in S} \mathcal{G}_j$) $\ge 1 - \frac{1}{d+1}$.

Proof: We prove this lemma by using the principle of mathematical induction. The induction here is applied on the size (cardinality) of the set S. Let m = |S|. Base case m = 0: Obviously, we have that Pr($\mathcal{B}_i$) $\le p \le \frac{1}{e(d+1)} \le \frac{1}{d+1}$.
