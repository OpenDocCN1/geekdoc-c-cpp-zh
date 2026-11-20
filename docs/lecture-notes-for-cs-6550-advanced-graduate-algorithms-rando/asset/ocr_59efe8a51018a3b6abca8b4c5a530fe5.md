# 7.3 Cleaning up the primal solution: the shortest s-t path problem

In the shortest s-t path problem, we are given an undirected graph G = (V, E), nonnegative costs c_e \ge 0 on all edges e \in E, and a pair of distinguished vertices s and t. The goal is to find the minimum-cost path from s to t. It is well-known that the optimal solution can be found in polynomial time; for instance, Dijkstra's algorithm finds an optimal solution in polynomial time. However, it is instructive to think about applying the primal-dual method to this problem, in part because it gives us insight into using the primal-dual method for related problems that are NP-hard; we will see this in the next section. Additionally, the algorithm we find using the primal-dual method turns out to be equivalent to Dijkstra's algorithm.

Let \mathcal{S} = \{S \subset V : s \in S, t \notin S\}; that is, \mathcal{S} is the set of all s-t cuts in the graph. Then we can model the shortest s-t path problem with the following integer program:

```
minimize \sum_{e \in E} c_e x_e
subject to \sum_{e \in \delta(S)} x_e \ge 1, \quad \forall S \in \mathcal{S},
       x_e \in \{0, 1\}, \quad \forall e \in E,
```

where \delta(S) is the set of all edges that have one endpoint in S and the other endpoint not in S. To see that this integer program models the shortest s-t path problem, take any feasible solution x and consider the graph G' = (V, E') with E' = \{e \in E : x_e = 1\}. The constraints ensure that for any s-t cut S, there must be at least one edge of E' in \delta(S); that is, the size of the minimum s-t cut in G' must be at least one. Thus by the max-flow min-cut theorem the maximum s-t flow in G' is at least one, which implies that there is a path from s to t in G'. Similarly, if x is not feasible, then there is some s-t cut S for which there are no edges of E' in \delta(S), which implies that the size of minimum s-t cut is zero, and thus the maximum s-t flow is zero. Hence there is no path from s to t in G'.

Once again the number of constraints in the integer program is exponential in the size of the problem, and as with the feedback vertex set problem in Section 7.2, this is not problematic since we only use the formulation to guide the algorithm and its analysis.

If we replace the constraints x_e \in \{0, 1\} with x_e \ge 0 to obtain a linear programming relaxation and take the dual of this linear program, we obtain:

```
maximize \sum_{S \in \mathcal{S}} y_S
subject to \sum_{S: S \in \mathcal{S}, e \in \delta(S)} y_S \le c_e, \quad \forall e \in E,
       y_S \ge 0 \quad \forall S \in \mathcal{S}.
```

The dual variables y_S have a nice geometric interpretation; they can be interpreted as "moats" surrounding the set S of width y_S; see Figure 7.1 for an illustration. Any path from s to t must cross this moat, and hence must have cost at least y_S. Moats must be nonoverlapping, and thus for any edge e, we cannot have edge e crossing moats of total width more than c_e; thus the dual constraint that \sum_{S: e \in \delta(S)} y_S \le c_e. We can have many moats, and any s-t path must cross them all, and have total length at most \sum_{S \in \mathcal{S}} y_S.