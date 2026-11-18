hypergraph is associated to a general class of search environments which are modeled as sets of line segments in a bounded domain in the plane. Since the states are directional segments between the way-points, the transition between states can be viewed as a set of turning probabilities. Given this representation, a Markov chain with the following transition probability matrix:

```
$P = [P_{ij}] \quad (5.32)$

$$
\sum_i P_{ij} = 1 \quad (5.33)$$

$$
0 \le P_{ij} \le 1 \quad (5.34)$$

```

where \( P_{ij} \) is a stochastic matrix, representing the probability of the agent going to state \( i \) from state \( j \). Constraints (5.33) and (5.34) must hold since the sum of the probabilities must be one and all the probabilities must be non-negative.

The problem of defining surveillance strategies is parametrized. The following questions arise:

+   1. What types of surveillance coverage can the stochastic UAVs provide (i.e., what is the steady-state distribution for the system of UAVs with specified turning probabilities)?
+   
+   2. What is the rate of convergence of the system of UAVs to this invariant distribution?
+   
+   3. What are the appropriate measures for comparing different surveillance strategies?
+   
+   4. How can randomness be captured in the motions of the UAVs?
+   
+   5. How is the trade-off between randomness and speed of convergence?

The algorithms may use a triangular grid pattern, i.e., UAVs certainly go through the vertices of a triangular grid during the search procedure. A triangular grid pattern is asymptotically optimal in terms of the minimum number of UAVs required for the complete coverage of an arbitrary bounded area. Therefore, using the vertices of this triangular grid coverage guarantees complete search of all the region as well as better performance in terms of process time. A random triangular grid-based search algorithm may be proposed, where a UAV is located on a vertex of the common triangular grid. Consequently, it can explore the surrounding area using its sensors, and that depends on the sensing range of its sensors. After exploring that area, the UAV moves to another point which can be one of the six neighboring vertices in the triangular grid. To make sure that the whole area is explored by the team of the UAVs, each vertex in the triangular covering grid set of the area W must