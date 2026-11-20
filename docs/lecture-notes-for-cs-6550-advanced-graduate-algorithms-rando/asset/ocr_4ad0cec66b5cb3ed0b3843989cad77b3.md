![](bbox=[0.32, 0.1, 0.68, 0.33])

Figure 4.4: A representation of the neighborhoods \(N(j)\) and \(N^2(j)\). The circles represent clients, the squares represent facilities, and the edges are drawn between facilities \(i\) and clients \(k\) such that \(x_{ik} > 0\). The central client is \(j\). The surrounding facilities are the facilities \(N(j)\). The shaded clients are in \(N^2(j)\).

of the facilities into sets \(F_k\) such that each \(F_k = N(j_k)\) for some client \(j_k\). Then if we open the cheapest facility \(i_k\) in \(N(j_k)\), we can bound the cost of \(i_k\) by

\(f_{i_k} = f_{i_k} \sum_{i \in N(j_k)} x_{j_k i}^* \le \sum_{i \in N(j_k)} f_i x_{j_k i}^*,\)

where the equality follows from constraint (4.7) of the linear program, and the inequality follows from the choice of \(i_k\) as the cheapest facility in \(F_k\). Using the LP constraints (4.8) that \(x_{ij} \le y_i\), we see that

\(f_{i_k} \le \sum_{i \in N(j_k)} f_i x_{j_k i}^* \le \sum_{i \in N(j_k)} f_i y_i^*.\)

If we sum this inequality over all facilities that we open, then we have

\(\sum_k f_{i_k} \le \sum_k \sum_{i \in N(j_k)} f_i y_i^* = \sum_{i \in F'} f_i y_i^* \le \sum_{i \in F} f_i y_i^*,\)

where the equality follows since the \(N(j_k)\) partition \(F'\). This scheme bounds the facility costs of open facilities by the facility cost of the linear programming solution.

Opening facilities in this way does not guarantee us that every client will be a neighbor of an open facility. However, we can take advantage of the fact that assignment costs obey the triangle inequality and make sure that clients are not too far away from an open facility. We first define an augmented version of neighborhood (see also Figure 4.4).

**Definition 4.12:** Let \(N^2(j)\) denote all neighboring clients of the neighboring facilities of client \(j\); that is, \(N^2(j) = \{k \in D : \text{client } k \text{ neighbors some facility } i \in N(j)\}\).

Consider Algorithm 4.2. The algorithm loops until all clients are assigned to some facility. In each loop it picks the client \(j_k\) that minimizes \(v_k^*\); we will see in a little bit why this is helpful. It then opens the cheapest facility \(i_k\) in the neighborhood of \(N(j_k)\), and assigns \(j_k\) and