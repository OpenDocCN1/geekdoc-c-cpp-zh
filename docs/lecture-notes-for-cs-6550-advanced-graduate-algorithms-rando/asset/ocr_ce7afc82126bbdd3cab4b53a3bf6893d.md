```
$F \leftarrow \emptyset$
$i \leftarrow 1$
while $F$ is not a feasible solution do
  Solve LP (11.17) on edge set $E - F$ with function $f_i$, where
  $f_i(S) = f(S) - |\delta(S) \cap F|$, to obtain basic optimal solution $x$
  $F_i \leftarrow \{e \in E - F : x_e \ge 1/2\}$
  $F \leftarrow F \cup F_i$
  $i \leftarrow i + 1$
return $F$
```

# Algorithm 11.4: Deterministic rounding algorithm for the survivable network design problem.

of 2, which will lead to the performance guarantee of 2. There are a number of details to be taken care of, but this is the main idea.

We state the algorithm more formally in Algorithm 11.4. We let $F$ be the set of edges in the solution; $F$ is initially empty. In the $i$th iteration of the algorithm, we solve the linear program (11.17) on edge set $E - F$ with the function $f_i$, where $f_i(S) = f(S) - |\delta(S) \cap F|$. Given a basic optimal solution to this linear program, we set $F_i = \{e \in E - F : x_e \ge 1/2\}$, and add $F_i$ to $F$. Because we iteratively round up the LP solution to create the final feasible solution, this technique is called *iterated rounding*.

To show that the algorithm works, we must show that each function $f_i$ is again weakly supermodular, so that Theorem 11.21 applies; this will imply that $F_i \neq \emptyset$ in each iteration, and thus there are at most $|E|$ iterations before the algorithm terminates. We will also need to show that we can solve the linear program in each iteration. We start with the following lemma, which will be useful in showing that the $f_i$ are weakly supermodular.

**Lemma 11.22:** Pick any $z_e \ge 0$ for all $e \in E$, and let $z(E') = \sum_{e \in E'} z_e$ for any $E' \subseteq E$. Then for any subsets $A, B \subseteq V$,

$z(\delta(A)) + z(\delta(B)) \ge z(\delta(A \cup B)) + z(\delta(A \cap B))$

and

$z(\delta(A)) + z(\delta(B)) \ge z(\delta(A - B)) + z(\delta(B - A))$.

Proof. The proof is a simple counting argument; to prove each inequality, we show that an edge included in the sums on the right-hand side of the inequalities appears at least as many times on the left-hand side. See Figure 11.4 for an illustration. For instance, any edge whose two endpoints are in $A - B$ and $V - (A \cup B)$ appears in $\delta(A \cup B)$, $\delta(A - B)$, and $\delta(A)$, but not $\delta(A \cap B)$, $\delta(B - A)$, or $\delta(B)$. Thus it is included once in the right-hand side and left-hand side of the first inequality, and once in the right-hand side and left-hand side of the second inequality. We simply need to check all possible cases for the four different places in which the two different endpoints of an edge can be. We note that an edge whose two endpoints are in $A - B$ and $B - A$ appears twice on the left-hand side of the first inequality, but not at all on the right-hand side; similarly, an edge whose two endpoints are in $A \cap B$ and $V - (A \cup B)$ appears twice on the left-hand side of the second inequality, but not on the right-hand side; thus the inequalities can be strict.

**Lemma 11.23:** For any $F \subseteq E$, the function $f_i(S) = f(S) - |\delta(S) \cap F|$ is weakly supermodular if $f$ is weakly supermodular.