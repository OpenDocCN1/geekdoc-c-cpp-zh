
### Algorithm 7 Rural Postperson Problem

- 1. Input: s (start vertex), G=(C,T) (graph where each edge has a label and a cost value), C is the subset of coverage edges, T is a subset of travel edges, OTP is a subset of optimal travel paths.
- 2. Output : P (tour found)
- 3. Begin
- 4. PQ = []
- 5. G' = [G, OTP] where ∀OTP, cost(p_ij) = 0
- 6. P = CPP(s, G'), add to PQ (PQ, [G', P])
- 7. While not Empty (PQ) do
- 8. [G', P] = PopLowestCost(PQ);
- 9. P_ij = FindMaxOTP(G')
- 10. If P_ij = [], then return P;
- 11. G" = IncludeEdge (G', P_ij)
- 12. P1 = CPP(s, G")
- 13. AddToPQ(PQ, [G", P])
- 14. RemoveEdge e(G', P_ij)
- 15. P2 = CPP(s, G")
- 16. AddToPQ(PQ, [G", P2])
- 17. end
- 18. Return P

- 2. The second branch omits $P_{ij}$ from the solution.

A solution to each branch is found using the CPP algorithm. Because each solution is generated with a cost of 0 assigned to the unlabeled OTP in the sub-problem, the costs of the inclusion and exclusion CPP solutions are lower bounds on the cost of the RPP problem with and without using $P_{ij}$ for travel respectively. These new sub-problems are added to the priority queue and the algorithm iterates until the lowest cost problem in the queue contains no optimal travel path. The solution to this problem is the optimal solution to the rural postperson problem since it has either included or excluded every single optimal travel path in the solution and has a path cost that is equal to or lower than the lower bounds of the other branches. The branch and bound algorithm for the RPP is an exponential algorithm with a complexity $O\left(|V|^3 2^i\right)$ where $i$ is the number of optimal travel paths and $|V|$ is the number of vertices in the graph.

While most research on arc routing problems focuses on the static environment, there has been work that address dynamic graphs such as the **dynamic rural postperson problem** (DRPP). Dynamic changes occur when the environment differs from the original map. There are two categories of planners that handle these differences [67].

- 1. Contingency planners model the uncertainty in the environment and plan for all possible scenarios.
- 2. Assumptive planners presume the perceived world state is correct and plan based on this assumption.

If disparities arise, the perceived state is corrected and replanning occurs. The lower complexity assumptive planning is used in order to generate solutions quickly. In the presented planner, an initial plan is found based on the graph of the environment. As the UAV uncovers differences between the map and environment during traversal the algorithm propagates them into the graph structure. This may require a simple graph modification such as adding, removing or changing the cost of an edge. But it can also result in more significant graph restructuring. These changes may convert the initial planning problem into an entirely different problem. For the coverage problems, most changes in the environment are discovered when the UAV is actively traversing the space. These online changes are typically detected when the UAV is not at the starting location, but at a middle location along the coverage path. At this point, some of the edges have already been visited. Because it is not necessary to revisit the edges that are already traversed, the visited edges in the previous plan are converted to travel edges.

## Cluster Algorithm

The algorithm is based on the cluster first, route second. In the first step, the edge set E is divided into k clusters and then a tour for each cluster is computed. This algorithm pseudo-code can be represented as a constructive heuristic method and described by Algorithm 8.

### Algorithm 8 Cluster Algorithm

- 1. Determine the set of k representative edges \(f_1, ..., f_k\) of cluster \(F_i\) for each vehicle. Let \(f_1\) be the edge having the maximum distance from the depot and \(f_2\) be the edge having maximum distance from \(f_1\). The rest of successive edges are successively determined by maximizing the minimum distance to the already existing representatives. Then, the remaining edges are assigned to the cluster according to the weighted distance between e and \(f_i\). Consider the distance between representative edges and depot, number of assigned edge to the cluster \(F_i\) and cost of the cluster.

- 2. Include edges for connectivity. Add edges between every vertex and depot and determine minimum spanning tree which includes original edges in each cluster for connection between the edges.

- 3. The rural Chinese postperson problem: Compute Chinese postperson problem route of required subset of edges out of total edges by using the conventional CPP.

### Rural Chinese Postperson Problem

Unlike the cluster algorithm, the first route algorithm follows a route first, cluster second. In a first step, postperson tour which cover all edges is computed, and then this tour is divided by k tour segments which have the similar length. This method is described in Algorithm 9.

## 3.2.4 Knapsack problem

Differently from ground vehicles, the UAV has to fly along the road only to cover a certain edge which is not connected. This modified search problem can be formulated as a **multi-choice multi-dimensional knapsack problem** which is to find an optimal solution minimizing flight time. Classical multidimensional knapsack problem is to pick up items for knapsacks for maximum total values so that the total resource required does not exceed the resource constraint of knapsacks. For applying multi-dimensional knapsack problem to the road network search, UAVs are assumed as the knapsacks, the roads to be searched are resources and limited flight time or energy of each UAV is capacity of knapsacks. Multi-dimensional knapsack problem formulation allows to consider the limitations of each UAV flight time and different types of roads, vehicles and minimum turning radius and get the sub-optimal solution of the coordinated road search assignment. Moreover, for fixed-wing UAVs, the Dubins path planning produces the shortest and flyable paths taking into consideration their dynamical constraints, thus the Dubins path is used to calculate the cost function of the modified search problem [6]. The classical knapsack problem is defined as follows:

### Algorithm 9 Rural Chinese Postperson Algorithm

- 1. Compute an optimal postperson route C* using the conventional CPP.

- 2. Compute splitting nodes: (k-1) splitting nodes v_p1, ..., v_pk-1 on C* are determined in such a way that they mark tour segments of C* approximately having the same length. Approximated tour segment length, L_j is computed by using the shortest path tour lower bounded s_max,

```
s_{max} = \frac{1}{2} \max_{e=u,v \in E} w(SP(v_1, u)) + w(e) + w(SP(v_1, v_1)) (3.6)
```

```
L_j = \frac{j}{k} (w(C^* - 2s_{max})) + s_{max}, 1 \le k \le N - 1 (3.7)
```

where N denotes the number of UAVs, w(a) represents the distance of the sub-tour a and SP represents the shortest path between nodes considering road network. Then, the splitting node v_pj is determined as being the last node such that w(C_pj,v_in) \le L_j, C_pj,v_in is the sub-tour of C* starting at the depot node and ending at v_in.

- 3. k-postmen tours: construct k tours C = (C1, ..., Ck) by connecting tour segments with shortest paths to the depot node.

### Problem 81 Knapsack problem

Given a knapsack capacity C > 0 and a set I = {1, ..., n} of items, with profits P_i \ge 0 and weights w_i \ge 0, the knapsack problem asks for a maximum profit subset of items whose total weight does not exceed the capacity. The problem can be formulated using the following mixed-integer linear program (MILP):

```
\max \left\{ \sum_{i \in I} p_i x_i : \sum_{i \in I} w_i x_i \le C, x_i \in \{0, 1\}, i \in I \right\} (3.8)
```

where each variable x_i takes the value 1 if and only if item i is inserted in the knapsack.

The two classic approaches for solving this problem exactly are branch and bound and dynamic programming [34]. These algorithms work in two phases: in the forward phase, the optimal value of the profit function is calculated and in the backtracking phase, an actual solution is determined using this optimal profit. Similar to the TSP, the knapsack problem has online and offline versions. Assuming the weights are identical among items, the offline version of the knapsack problem becomes trivial: a greedy algorithm can be used that selects the items with the maximal value one by one until no more items can be added. However, when the values of the items are not fully known ahead of time, the knapsack problem with identical weights is an interesting problem with many applications. The profitability of an object type is the ratio of its
