Constraint ((3.17)) makes the problem in general non-linear. However, for the uncertainty sets such as the \( L^\infty, L^2, L^1 \) ball and the intersections defined by these balls, the problem remain tractable. A planning approach that complements the robust UAV tour with agility principles can be introduced. Three different policies can be used:

+   1. The first approach selects the **most profitable target** out of the set of available targets.
+   
+   2. The second one selects the **target with the highest ratio** between the profit value and the total expected fuel required, to fly to and record the target and fly back to the recovery point.
+   
+   3. The third policy is a **re-optimization policy** where the expected fuel consumption is used to find the remaining part of the tour that would be optimal for the deterministic case with nominal fuel consumption. At each target, only the first target of the optimal nominal tour is selected as the target to visit next.

Additional details on this implementation can be found in [31]. The ROP can be extended with **agility principles** used to make decisions during the flight of the UAV in which all fuel realizations that have been revealed so far are taken into account. First, given the fuel realizations, the initial tour will be followed as long as possible. This might imply that the UAV has to return to its recovery point before all planned targets are reached. In case of beneficial fuel realization, the resulting extra fuel capacity can be exploited to increase the total profit value obtained during the entire mission. Since visiting only the planned targets is of primary interest, additional targets are considered only after reaching the final target of the planned tour. The uncertain sets are designed to find a solution by taking a certain part of the uncertain parameters into consideration. Consequently robust optimization allows to tune the level of conservatism applied by the choice of the uncertainty set.

# 3.3.1.3 UAV team orienteering problem

In the team orienteering problem, a team of m UAVs are scheduled to serve a set of nodes, each node is associated with a reward. The objective is to maximize the total received reward while the travel time of each route must be not more than a time limit. The team orienteering problem is defined on a complete graph \( G = (V, E) \) where \( V = \{0, 1, \dots, n + 1\} \) is the set of nodes and \( E = \{(i, j)|i, j \in G\} \) is the set of edges, \( c_{ij} \) is the travel time of edge \( (i, j) \in E \) and \( r_i \) is the reward of node i, a feasible path must start at node 0 and finish at node n + 1, and its travel time cannot exceed a time limit \( T_{max} \).

Problem 87 **Team orienteering problem:** Let \( R(x_k) \) be the total received reward of a path \( x_k \in \Omega \). The problem is to maximize the total received reward:

```
\(\max_{x_k \in \Omega} \sum R(x_k)y_k \quad (3.25)\)
```