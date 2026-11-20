
## 11.3 Survivable network design and iterated rounding

In this section, we turn to a generalization of the generalized Steiner tree problem which was introduced in Section 7.4. This problem is called the *survivable network design problem*. In this problem, we are given as input an undirected graph \(G = (V, E)\), costs \(c_e \ge 0\) for all \(e \in E\), and connectivity requirements \(r_{ij}\) for all pairs of vertices \(i, j \in V\), where \(i \neq j\). The connectivity requirements are nonnegative integers. The goal is to find a minimum-cost set of edges \(F \subseteq E\) such that for all pairs of vertices \(i, j\) with \(i \neq j\), there are at least \(r_{ij}\) edge-disjoint paths connecting \(i\) and \(j\) in \((V, F)\). The generalized Steiner tree problem is a special case of the survivable network design problem in which all \(r_{ij} \in \{0, 1\}\).

The survivable network design problem is motivated by the telecommunications industry. We wish to design low-cost networks that can survive failures of the edges. In the case of \(r_{ij}=1\) edge failures, vertices \(i\) and \(j\) will still be connected in the resulting set of edges. We may wish to have certain pairs of vertices to be highly connected, with others with connectivity requirement 1 if it is not as crucial that they be connected in case of failures.

The problem can be modelled by the following integer program:

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge \max_{i \in S, j \notin S} r_{ij}, \quad \forall S \subseteq V,\)
\(x_e \in \{0, 1\}, \quad \forall e \in E.\)
```

Consider any pair of vertices \(i, j\) with \(i \neq j\), and a set of edges \(F\). By the maxflow/mincut theorem, there are at least \(r_{ij}\) edge-disjoint paths connecting \(i\) and \(j\) in \((V, F)\) if and only if every cut \(S\) separating \(i\) and \(j\) contains at least \(r_{ij}\) edges of \(F\); that is, \(|\delta(S) \cap F| \ge r_{ij}\). Hence, a set of edges \(F\) is feasible if and only if \(|\delta(S) \cap F| \ge \max_{i \in S, j \notin S} r_{ij}\) for all \(S \subseteq V\), which is exactly the constraint imposed by the integer program.

Note that this insight can be used to solve the following linear programming relaxation in polynomial time:

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge \max_{i \in S, j \notin S} r_{ij}, \quad \forall S \subseteq V,\)
\(0 \le x_e \le 1, \quad \forall e \in E.\)
```

We use the ellipsoid method introduced in Section 4.3 with the following separation oracle. Given a solution \(x\), we first check that \(0 \le x_e \le 1\) for all edges \(e \in E\). We then create a max-flow instance for each pair of vertices \(i, j, i \neq j\), with the capacity of each edge set to \(x_e\). If the maximum flow that can be sent from \(i\) to \(j\) is at least \(r_{ij}\) for each \(i, j \in V\), then by the argument above, we know that all the constraints are satisfied. If for some \(i, j\), the maximum flow is less than \(r_{ij}\), then there must be some cut \(S\) with \(i \in S, j \notin S\), such that \(\sum_{e \in \delta(S)} x_e < r_{ij}\), giving a violated constraint.

It will be useful to consider a more general form of the linear program above. We will consider the following linear program with functions \(f\) on the vertex set such that \(f(S)\) is an integer for all \( S \subseteq V \):

\(\text{minimize} \sum_{e \in E} c_e x_e\)
\(\text{subject to} \sum_{e \in \delta(S)} x_e \ge f(S), \quad \forall S \subseteq V,\)
\(0 \le x_e \le 1 \quad \forall e \in E.\) (11.17)

Clearly the linear programming relaxation of the survivable network design problem corresponds to the case \(f(S) = \max_{i \in S, j \notin S} r_{ij}\).

We will consider functions \(f\) that are *weakly supermodular*.

### Definition 11.19: A function \(f : 2^V \to \mathbb{Z}\) is weakly supermodular if \(f(\emptyset) = f(V) = 0\), and for each two sets \(A, B \subseteq V\), one of the following two statements holds:

\(f(A) + f(B) \le f(A \cap B) + f(A \cup B),\) (11.18)
\(f(A) + f(B) \le f(A - B) + f(B - A).\) (11.19)

The function \(f\) that we use for the survivable network design problem falls into this class.

### Lemma 11.20: The function \(f(S) = \max_{i \in S, j \notin S} r_{ij}\) is weakly supermodular.

Proof. Trivially \(f(\emptyset) = f(V) = 0\). We observe that \(f(S) = f(V - S)\) for any \(S \subseteq V\). Also, for any disjoint \(A, B\), \(f(A \cup B) \le \max\{f(A), f(B)\}\): choose \(i \in A \cup B\) and \(j \notin A \cup B\) attaining the maximum \(\max_{i \in A \cup B, j \notin A \cup B} r_{ij}\) that defines \(f(A \cup B)\). Then either \(i \in A\) and \(j \notin A\) or \(i \in B\) and \(j \notin B\), so that \(\max\{f(A), f(B)\} \ge r_{ij} = f(A \cup B)\). We then observe that \(f\) obeys the following four inequalities:

\(f(A) \le \max(f(A - B), f(A \cap B));\)
\(f(A) = f(V - A) \le \max(f(B - A), f(V - (A \cup B))) = \max(f(B - A), f(A \cup B));\)
\(f(B) \le \max(f(B - A), f(A \cap B));\)
\(f(B) = f(V - B) \le \max(f(A - B), f(V - (A \cup B))) = \max(f(A - B), f(A \cup B)).\)

Then summing together the two inequalities involving the minimum of \(f(A - B)\), \(f(B - A)\), \(f(A \cup B)\), and \(f(A \cap B)\) gives the desired result; so, for instance, if \(f(A - B)\) achieves the minimum of the four values, then we sum the first and last inequalities, which then implies \(f(A) + f(B) \le f(A \cup B) + f(A \cap B)\). \(\square\)

We now state a remarkable theorem that will allow us to obtain a 2-approximation algorithm for the survivable network design problem. We will first show how the theorem gives the approximation algorithm, then turn to the proof of the theorem.

### Theorem 11.21: For any basic feasible solution \(x\) to the linear program (11.17) such that \(f\) is a weakly supermodular function, there exists some edge \(e \in E\) such that \(x_e \ge 1/2\).

Given the theorem, we have the following rather simple idea for an approximation algorithm for the survivable network design problem: we solve the linear programming relaxation, find all edges whose LP value is at least 1/2, and include them in our solution. We fix the value of these variables to 1, resolve the linear program, and repeat the process until we have a feasible solution to the problem. Intuitively, we are always rounding variables up by at most a factor

```
$F \leftarrow \emptyset$
$i \leftarrow 1$
while $F$ is not a feasible solution do
  Solve LP (11.17) on edge set $E - F$ with function $f_i$, where
  $f_i(S) = f(S) - |\delta(S) \cap F|$, to obtain basic optimal solution $x$
  $F_i \leftarrow \{e \in E - F : x_e \ge 1/2\}$
  $F \leftarrow F \cup F_i\)
  $i \leftarrow i + 1\)
return \(F\)
```

### Algorithm 11.4: Deterministic rounding algorithm for the survivable network design problem.

of 2, which will lead to the performance guarantee of 2. There are a number of details to be taken care of, but this is the main idea.

We state the algorithm more formally in Algorithm 11.4. We let $F$ be the set of edges in the solution; $F$ is initially empty. In the $i$th iteration of the algorithm, we solve the linear program (11.17) on edge set $E - F$ with the function \(f_i\), where \(f_i(S) = f(S) - |\delta(S) \cap F|\). Given a basic optimal solution to this linear program, we set \(F_i = \{e \in E - F : x_e \ge 1/2\}\), and add \(F_i\) to \(F\). Because we iteratively round up the LP solution to create the final feasible solution, this technique is called *iterated rounding*.

To show that the algorithm works, we must show that each function \(f_i\) is again weakly supermodular, so that Theorem 11.21 applies; this will imply that \(F_i \neq \emptyset\) in each iteration, and thus there are at most \(|E|\) iterations before the algorithm terminates. We will also need to show that we can solve the linear program in each iteration. We start with the following lemma, which will be useful in showing that the \(f_i\) are weakly supermodular.

### Lemma 11.22: Pick any \(z_e \ge 0\) for all \(e \in E\), and let \(z(E') = \sum_{e \in E'} z_e\) for any \(E' \subseteq E\). Then for any subsets \(A, B \subseteq V\),

\(z(\delta(A)) + z(\delta(B)) \ge z(\delta(A \cup B)) + z(\delta(A \cap B))\)

and

\(z(\delta(A)) + z(\delta(B)) \ge z(\delta(A - B)) + z(\delta(B - A))\).

Proof. The proof is a simple counting argument; to prove each inequality, we show that an edge included in the sums on the right-hand side of the inequalities appears at least as many times on the left-hand side. See Figure 11.4 for an illustration. For instance, any edge whose two endpoints are in \(A - B\) and \(V - (A \cup B)\) appears in \(\delta(A \cup B)\), \(\delta(A - B)\), and \(\delta(A)\), but not \(\delta(A \cap B)\), \(\delta(B - A)\), or \(\delta(B)\). Thus it is included once in the right-hand side and left-hand side of the first inequality, and once in the right-hand side and left-hand side of the second inequality. We simply need to check all possible cases for the four different places in which the two different endpoints of an edge can be. We note that an edge whose two endpoints are in \(A - B\) and \(B - A\) appears twice on the left-hand side of the first inequality, but not at all on the right-hand side; similarly, an edge whose two endpoints are in \(A \cap B\) and \(V - (A \cup B)\) appears twice on the left-hand side of the second inequality, but not on the right-hand side; thus the inequalities can be strict.

### Lemma 11.23: For any \(F \subseteq E\), the function \(f_i(S) = f(S) - |\delta(S) \cap F|\) is weakly supermodular if \(f\) is weakly supermodular.
