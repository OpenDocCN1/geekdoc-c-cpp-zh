
![](img/d08f1a80fbb331dd1e331a465c5a9238_577_0.png)

Figure 11.4: Proof of Lemma 11.22.

Proof. Set \(z_e = 1\) if \(e \in F\) and \(z_e = 0\) otherwise. Then it is equivalent to show that \(f_i\) is weakly supermodular when \(f_i(S) = f(S) - z(\delta(S))\). It is clear that \(f_i(\emptyset) = f_i(V) = 0\). Now pick any two subsets \(A, B \subseteq V\). We note that for the function \(f\), it is the case that either \(f(A) + f(B) \le f(A \cup B) + f(A \cap B)\) or \(f(A) + f(B) \le f(A - B) + f(B - A)\). Suppose the former holds. Then

```
\begin{aligned}
f_i(A) + f_i(B) &= f(A) + f(B) - z(\delta(A)) - z(\delta(B)) \\
\le f(A \cup B) + f(A \cap B) - z(\delta(A \cup B)) - z(\delta(A \cap B)) \\
&= f_i(A \cup B) + f_i(A \cap B)
\end{aligned}
```

where the inequality follows by hypothesis and by Lemma 11.22. The other case is identical. \(\square\)

## Lemma 11.24: For any \(F \subseteq E\), we can solve the linear program (11.17) in polynomial time with edge set \(E - F\) and function \(g(S) = f(S) - |\delta(S) \cap F|\) when \(f(S) = \max_{i \in S, j \notin S} r_{ij}\).

Proof. We use the ellipsoid method with a separation oracle similar to the one given to solve the LP with the original function \(f\). For a solution \(x\), we first check that \(0 \le x_e \le 1\) for all \(e \in E - F\). Then for each pair of vertices \(i, j\), with \(i \neq j\), we create a maximum flow instance with the capacity of each edge \(e \in E - F\) set to \(x_e\) and the capacity of each edge \(e \in F\) set to 1. We then check that the flow between \(i\) and \(j\) is at least \(r_{ij}\). If it is, then for any \(i, j \in V\) and any cut \(S\) with \(i \in S\) and \(j \notin S\), it must be the case that the capacity is at least \(r_{ij}\), which implies that \(x(\delta(S)) + |\delta(S) \cap F| \ge r_{ij}\), which implies \(x(\delta(S)) \ge r_{ij} - |\delta(S) \cap F|\). Since this holds for all pairs \(i, j \in V\), then \(x(\delta(S)) \ge g(S)\). Similarly, if for some pair \(i, j \in V\), the maximum flow is less than \(r_{ij}\), then the capacity of the minimum cut \(S\) with \(i \in S\) and \(j \notin S\) is less than \(r_{ij}\). Then \(x(\delta(S)) + |\delta(S) \cap F| < r_{ij}\), or \(x(\delta(S)) < r_{ij} - |\delta(S) \cap F| \le g(S)\), and this is a violated constraint. \(\square\)

We can now prove that Theorem 11.21 implies that the algorithm is a 2-approximation algorithm.

## Theorem 11.25: Given Theorem 11.21, Algorithm 11.4 is a 2-approximation algorithm for the survivable network design problem.

Proof. We prove a slightly stronger statement by induction on the number of iterations of the algorithm; in particular, we will show that the algorithm has a performance guarantee of 2 for any weakly supermodular function $f$. We only need that the function $f$ is for the survivable network design problem in order to solve the linear programming relaxations in polynomial time.

Let $x$ be the solution to the original linear programming relaxation with function $f_1 = f$ for any weakly supermodular function $f$. For any subset $E' \subseteq E$ of edges, let $c(E') = \sum_{e \in E'} c_e$. The base case is straightforward: if after one iteration, $F = F_1$ is a feasible solution, then since $F_1 = \{e \in E : x_e \ge 1/2\}$, it is clear that $c(F) \le 2 \sum_{e \in E} c_e x_e \le 2 \text{OPT}$.

Now suppose that the statement holds if the algorithm takes $k$ iterations; we show that it holds if the algorithm takes $k + 1$ iterations. By induction, the cost of all the edges added from the second iteration onwards is no more than twice the value of the LP solution for the weakly supermodular function $f_2$; that is, if $x'$ is the solution found in the second iteration for the LP with function $f_2$, then $c(F - F_1) \le 2 \sum_{e \in E - F_1} c_e x'_e$ since the algorithm finds a solution for function $f_2$ in $k$ iterations. For $e \in F_1$, we know that $c(F_1) \le 2 \sum_{e \in F_1} c_e x_e$, since $x_e \ge 1/2$ for all $e \in F_1$. To complete the proof, we will show that $x$ is a feasible solution on the edges $E - F_1$ for the function $f_2$. Thus

$$\sum_{e \in E - F_1} c_e x'_e \le \sum_{e \in E - F_1} c_e x_e,$$

so that

$$\begin{aligned} c(F) &= c(F - F_1) + c(F_1) \le 2 \sum_{e \in E - F_1} c_e x'_e + 2 \sum_{e \in F_1} c_e x_e \ \le 2 \sum_{e \in E - F_1} c_e x_e + 2 \sum_{e \in F_1} c_e x_e \ &= 2 \sum_{e \in E} c_e x_e \le 2 \text{OPT}. \end{aligned}$$

To see that $x$ is feasible for the LP for the function $f_2$ on edges $E - F_1$, we note that for any $S \subseteq V$, $x(\delta(S)) \ge f_1(S)$ implies that

$x(\delta(S) \cap (E - F_1)) = x(\delta(S)) - x(\delta(S) \cap F_1) \ge f_1(S) - x(\delta(S) \cap F_1) \ge f_1(S) - |\delta(S) \cap F_1| = f_2(S),$

where for the second inequality we use that $x_e \le 1$. \(\square\)

We now turn to the proof of Theorem 11.21, and show that for any basic feasible solution $x$, $x_e \ge 1/2$ for some edge $e \in E$. We assume without loss of generality that $0 < x_e < 1$ for all $e \in E$; we can do this since if $x_e = 1$, then we are done, while if for some edge $e \in E$, $x_e = 0$, we can simply remove it from the graph. We will now need a definition.

## Definition 11.26: For the given solution $x$ to LP (11.17), we say that a set $S \subseteq V$ is tight if $x(\delta(S)) = f(S)$.

We are now able to state the following theorem, which we will need to prove Theorem 11.21.

## Theorem 11.27: For any basic feasible solution $x$ to the linear program (11.17) with $f$ a weakly supermodular function, there is a collection $\mathcal{L}$ of subsets of vertices with the following properties:

- 1. For all $S \in \mathcal{L}$, $S$ is tight.
- 2. The vectors $\chi_{\delta(S)}$ for $S \in \mathcal{L}$ are linearly independent.
- 3. $|\mathcal{L}| = |E|$.
- 4. The collection $\mathcal{L}$ is laminar.

The proof of this theorem is almost identical to the proof of Theorem 11.12 in Section 11.2, and so we leave it as an exercise (Exercise 11.2).

We now turn to our proof of Theorem 11.21. We restate the theorem here for convenience. The proof is similar to the fractional charging argument used for the minimum-cost bounded-degree spanning tree problem in Lemma 11.16.

## Theorem 11.21: For any basic feasible solution $x$ to the linear program $(11.17)$ such that $f$ is a weakly supermodular function, there exists some edge $e \in E$ such that $x_e \ge 1/2$.

Proof. We give a proof by contradiction. Suppose that for all $e \in E, 0 < x_e < \frac{1}{2}$. Given this hypothesis, we will give a charging scheme in which we distribute charge to the sets $S \in \mathcal{L}$ whose total is strictly less than $|E|$. However, we will also show that each $S \in \mathcal{L}$ receives a charge of at least one, for a total charge of at least $|\mathcal{L}| = |E|$. This will give us our contradiction.

For each edge $e \in E$ we will distribute a charge of $1 - 2x_e > 0$ to the smallest set $S \in \mathcal{L}$ that contains both endpoints of $e$, if such a set exists, and for each endpoint $v$ of $e$ we distribute a charge of $x_e > 0$ to the smallest set $S \in \mathcal{L}$ containing $v$, if such a set exists. Both $1 - 2x_e$ and $x_e$ are positive since we assume that $0 < x_e < 1/2$. Thus the total charge distributed is at most $1 - 2x_e + 2x_e = 1$ per edge. However, notice that for any set $S \in \mathcal{L}$ not contained in any other set of $\mathcal{L}$, there must be edges $e \in \delta(S)$. These edges will not have both endpoints contained in some set $S' \in \mathcal{L}$ and for these edges we distribute charge strictly less than 1 since the charge $1 - 2x_e > 0$ for the edge is not distributed. Thus the total charge distributed is strictly less than $|E|$.

Now we show that each $S \in \mathcal{L}$ receives a charge of at least one. We say a set $C \in \mathcal{L}$ is a child of $S$ if it is strictly contained in $S$, and no other set $C' \in \mathcal{L}$ that contains $C$ is also strictly contained in $S$. Let $C_1, \dots, C_k$ be the children of $S$ (if any exist). Since $S$ and the $C_i$ are in $\mathcal{L}$, they are all tight sets so that $x(\delta(S)) = f(S)$ and $x(\delta(C_i)) = f(C_i)$ for all $i$. Let $C = \bigcup_i C_i$. We now divide the edges in $E_S = \delta(S) \cup \bigcup_i \delta(C_i)$ into four sets (see Figure 11.15 for an illustration):

- $E_{cc}$ is the set of edges $e \in E_S$ that have one endpoint in some $C_i$ and the other in $C_j$ for $j \neq i$ (“child-child edges”). By the charging scheme such edges contribute a charge of $1 - 2x_e$ to $S$ since $S$ is the smallest set to contain both endpoints.
- $E_{cp}$ is the set of edges $e \in E_S$ that have one endpoint in $C_i$ and the other in $S - C$ (“child-parent edges”). By the charging scheme such edges contribute a charge of $x_e$ to $S$ for the one endpoint in $S - C$, and a charge of $1 - 2x_e$ since $S$ is the smallest set containing both endpoints of $S$. So the total charge given to $S$ is $1 - x_e$ for each edge $e \in E_{cp}$.
- $E_{po}$ is the set of edges $e \in E_S$ that have one endpoint in $S - C$ and the other outside $S$ (“parent-out edges”). By the charging scheme such edges contribute a charge of \(x_e\) to \(S\) for the one endpoint in \(S - C\).
- $E_{co}$ is the set of edges of $E_S$ in both $\delta(S)$ and $\delta(C_i)$ for some $i$ (“child-out edges”). Such edges contribute no charge to $S$.

We claim that it cannot be the case that all edges of $E_S$ are in $E_{co}$. If this were the case, then an edge is in $\delta(S)$ if and only if it is in $\delta(C_i)$ for some $i$, which implies $\chi_{\delta(S)} = \sum_{k=1}^k \chi_{\delta(C_i)}$. This contradicts Theorem 11.27, which states that the $\chi_{\delta(T)}$ are linearly independent for $T \in \mathcal{L}$.
