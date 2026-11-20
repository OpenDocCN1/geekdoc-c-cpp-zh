![](bbox=[0.265, 0.105, 0.725, 0.345])

Figure 7.7: Proof of Lemma 7.7. On the left is the current set of connected components, with the edges in H shown in dashed lines. The right side shows the contracted graph.

in terms of this forest. The right-hand side is 2|R|. Since \(F' \subseteq F_i \cup H\) and no edge of \(F_i\) can appear in \(\delta(C)\) for \(C \in \mathcal{C}\) (since \(C\) is a connected component of \(F_i\)), the left-hand side is no greater than \(\sum_{v \in R} \deg(v)\). So we wish to prove that \(\sum_{v \in R} \deg(v) \le 2|R|\).

To prove this, we claim that no blue vertex can have degree exactly one. If this is true, then we have that \(\sum_{v \in R} \deg(v) = \sum_{v \in R \cup B} \deg(v) - \sum_{v \in B} \deg(v)\).

Then since the total degree of a forest is no more than twice the number of vertices in it, and since all blue vertices of non-zero degree have degree at least two by the claim, we have that \(\sum_{v \in R} \deg(v) \le 2(|R| + |B|) - 2|B| = 2|R|,\)

as desired.

It remains to prove that no blue vertex can have degree one. Suppose otherwise, and let \(v \in V'\) be a blue vertex of degree one, let \(C\) be the connected component of the uncontracted graph corresponding to \(v\), and let \(e \in H\) be the incident edge. By our initial discussion, \(e\) must be necessary for the feasibility of the solution. Thus it must be on some path between \(s_j\) and \(t_j\) for some \(j\), and \(|C \cap \{s_j, t_j\}| = 1\). But in this case, \(C\) must be in \(\mathcal{C}\), and \(v\) must be red, which is a contradiction.

Since the proof shows that the algorithm finds a solution to the integer programming formulation (7.5) of cost at most twice the value of a dual solution to the dual of the linear programming relaxation, the proof implies that the integrality gap of the formulation is at most 2. We can use the integrality gap instance for the prize-collecting Steiner tree problem in Section 5.7 (see Figure 5.4) to show that the integrality gap for this formulation is essentially 2, so that no better performance guarantee can be obtained by using a primal-dual algorithm with this formulation.

In Section 16.4, we will consider a directed version of the generalized Steiner tree problem, and we will show that it is substantially more difficult to approximate the directed version of the problem.