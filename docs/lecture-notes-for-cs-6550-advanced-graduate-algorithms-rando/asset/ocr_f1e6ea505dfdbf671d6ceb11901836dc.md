# 4. The collection $\mathcal{L}$ is laminar.

The proof of this theorem is almost identical to the proof of Theorem 11.12 in Section 11.2, and so we leave it as an exercise (Exercise 11.2).

We now turn to our proof of Theorem 11.21. We restate the theorem here for convenience. The proof is similar to the fractional charging argument used for the minimum-cost bounded-degree spanning tree problem in Lemma 11.16.

# Theorem 11.21: For any basic feasible solution $x$ to the linear program $(11.17)$ such that $f$ is a weakly supermodular function, there exists some edge $e \in E$ such that $x_e \ge 1/2$.

Proof. We give a proof by contradiction. Suppose that for all $e \in E, 0 < x_e < \frac{1}{2}$. Given this hypothesis, we will give a charging scheme in which we distribute charge to the sets $S \in \mathcal{L}$ whose total is strictly less than $|E|$. However, we will also show that each $S \in \mathcal{L}$ receives a charge of at least one, for a total charge of at least $|\mathcal{L}| = |E|$. This will give us our contradiction.

For each edge $e \in E$ we will distribute a charge of $1 - 2x_e > 0$ to the smallest set $S \in \mathcal{L}$ that contains both endpoints of $e$, if such a set exists, and for each endpoint $v$ of $e$ we distribute a charge of $x_e > 0$ to the smallest set $S \in \mathcal{L}$ containing $v$, if such a set exists. Both $1 - 2x_e$ and $x_e$ are positive since we assume that $0 < x_e < 1/2$. Thus the total charge distributed is at most $1 - 2x_e + 2x_e = 1$ per edge. However, notice that for any set $S \in \mathcal{L}$ not contained in any other set of $\mathcal{L}$, there must be edges $e \in \delta(S)$. These edges will not have both endpoints contained in some set $S' \in \mathcal{L}$ and for these edges we distribute charge strictly less than 1 since the charge $1 - 2x_e > 0$ for the edge is not distributed. Thus the total charge distributed is strictly less than $|E|$.

Now we show that each $S \in \mathcal{L}$ receives a charge of at least one. We say a set $C \in \mathcal{L}$ is a child of $S$ if it is strictly contained in $S$, and no other set $C' \in \mathcal{L}$ that contains $C$ is also strictly contained in $S$. Let $C_1, \dots, C_k$ be the children of $S$ (if any exist). Since $S$ and the $C_i$ are in $\mathcal{L}$, they are all tight sets so that $x(\delta(S)) = f(S)$ and $x(\delta(C_i)) = f(C_i)$ for all $i$. Let $C = \bigcup_i C_i$. We now divide the edges in $E_S = \delta(S) \cup \bigcup_i \delta(C_i)$ into four sets (see Figure 11.15 for an illustration):

+   - $E_{cc}$ is the set of edges $e \in E_S$ that have one endpoint in some $C_i$ and the other in $C_j$ for $j \neq i$ (“child-child edges”). By the charging scheme such edges contribute a charge of $1 - 2x_e$ to $S$ since $S$ is the smallest set to contain both endpoints.

+   - $E_{cp}$ is the set of edges $e \in E_S$ that have one endpoint in $C_i$ and the other in $S - C$ (“child-parent edges”). By the charging scheme such edges contribute a charge of $x_e$ to $S$ for the one endpoint in $S - C$, and a charge of $1 - 2x_e$ since $S$ is the smallest set containing both endpoints of $S$. So the total charge given to $S$ is $1 - x_e$ for each edge $e \in E_{cp}$.

+   - $E_{po}$ is the set of edges $e \in E_S$ that have one endpoint in $S - C$ and the other outside $S$ (“parent-out edges”). By the charging scheme such edges contribute a charge of $x_e$ to $S$ for the one endpoint in $S - C$.

+   - $E_{co}$ is the set of edges of $E_S$ in both $\delta(S)$ and $\delta(C_i)$ for some $i$ (“child-out edges”). Such edges contribute no charge to $S$.

We claim that it cannot be the case that all edges of $E_S$ are in $E_{co}$. If this were the case, then an edge is in $\delta(S)$ if and only if it is in $\delta(C_i)$ for some $i$, which implies $\chi_{\delta(S)} = \sum_{k=1}^k \chi_{\delta(C_i)}$. This contradicts Theorem 11.27, which states that the $\chi_{\delta(T)}$ are linearly independent for $T \in \mathcal{L}$.