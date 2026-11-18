
## Algorithm 16 Tangent Bug

- 1. Set of $n$ UAVs in environment $Q$ and each UAV $i = 1, ..., n$ is provided with:
  - (a) Obstacle avoidance: sensing and computation
  - (b) Virtual target $t_i^{virt}$ and $var \leftarrow t_i^{virt}$

- 2. Loop 2
  - (a) If $V_i$ is an obstacle boundary Voronoi region, then
  - (b) project $t_i^{virt}$ to point $p_i^*$ onto $\partial Q$ and set $var \leftarrow p_i^*$
  - (c) end if
  - (d) Update real target position $t_i^{real} \leftarrow var$
  - (e) Execute next motion step toward real target $t_i^{real}$, apply obstacle avoidance to drive to next position $p_i$
  - (f) Update real generator position $g_i^{real} \leftarrow p_i$
  - (g) simulate next motion step toward virtual target $t_i^{virt}$ and update virtual generator position $g_i^{virt}$

- 3. end Loop

- 4. return virtual generator $g_i^{virt}$

coverage control algorithm. The weightings serve as an adaptive way to assess trust between UAVs and improve the overall sensing quality of the team.

Given a convex or non-convex shaped area \( A \subset \mathbb{R}^2 \) decomposed approximately by a finite set of regular cells \( C = \{c_1, ..., c_N\} \) such that, \( A \approx \bigcup_{c \in C} c \), a coverage trajectory \( P \) with a finite set of continuous way-points \( p \), which can be written as \( P = \bigcup_{p \in P} p \), where the way-points corresponding to the centroid of a corresponding cell, and consequently a cell corresponds to an image sample, thus \( dim(P) = dim(C) \); a team of UAVs with attitude and position control, and capable of way-point navigation. Each UAV is characterized by a position in \( [X, Y, Z] \) and orientation \( [\phi, \theta, \psi] \). The variable of interest to minimize is the number of turns performed in \( P \), which correspond to the number of rotations made by a UAV around the z-axis (yaw movements). The area coverage problem oriented to mosaicking missions can be abstractly described as follows [92]:

## Problem 117

For each quad-rotor of the team, an optimal trajectory can be computed by:

```
\( min_{\psi} \left( J(\psi) = K_1 \times \sum_{i=1}^m \psi_i^k + K_2 \quad k \in \{0, \pi/4, \pi/2, 3\pi/4\} \right) \quad (3.55)\)
```

where \( \psi_{\pm 3\pi/4} > \psi_{\pm \pi/2} > \psi_{\pm \pi/4} > \psi_0 \) and \( K_1 \in \mathbb{R} \) are weights such that \( K_2 > K_1 \).

The geometric nature of the coverage problem necessitates the proper partitioning of the space among the nodes, using a proper metric so that each node's control action should be dependent on the part of the space instead of requiring global knowledge of the state of the network. Assuming homogeneous sensor networks, the region \( A \) can be partitioned and assigned among the n nodes into polygonal cells, \( V_i, i = 1, ..., n \). The tessellation is based on the standard Euclidean metric defined as:

```
\( V_i = \{q \in A; ||q - p_i|| \le ||q - p_j||, j = 1, ..., n \} \quad (3.56)\)
```

indicating assignment of points in \( A \) to the nearest node in the Euclidean sense.

### Definition 118

The geodesic Voronoi partitioning is defined as:

```
\( V_i^g = \{q \in A; d(q - p_i) \le d(q - p_j), j = 1, ..., n \} \quad (3.57)\)
```

It assigns parts of the space under surveillance among the nodes based on the geodesic rather than the Euclidean distance. In general, the boundaries of the geodesic Voronoi cells are comprised by line segments and hyperbolas. The geodesic Voronoi diagram consists of a tessellation of the environment \( A \), while each geodesic Voronoi cell \( V_i^g \) is always a compact set, contrary to the cells produced by the Euclidean ones, when dealing with non-convex environments [84].

## Expanding grid coverage

In this paragraph, an approach is considered to coordinate a team of UAVs without a central supervision, by using only local interactions between the UAVs [7]. When this decentralized approach is used, much of the communication overhead is saved, the hardware of the UAVs can be simple and better modularity is achieved. A properly designed system should be readily scalable, achieving reliability and robustness through redundancy. A team must cover an unknown region in the grid that possibly expands over time. This problem is strongly related to the problem of distributed search after mobile or evading targets. In general, most of the techniques used for the task of a distributed coverage use some sort of cellular decomposition [51].

In the cooperative cleaners case study, a team of robots cooperate in order to reach the common goal of cleaning a dirty floor. A cleaning robot has a bounded amount of memory; it can only observe the state of the floor in its immediate surroundings and decide on its movement based on these observations. Consequently, the overall topology of the floor contamination is unknown to the robots. The robots use an indirect means of communication based on signals and sensing, and the desired goal of cleaning the whole floor is thus an emerging property of multi-robot cooperation.

- 1. In the static cooperative cleaners problem, the dirty shape of the floor does not grow due to spreading of contamination. The shape of the floor is a region in $\mathbb{R}^2$ represented as an undirected graph $G$. Let $V$ be the set of vertices in $G$. Each element in $V$ is a tile of the floor and is represented as a pair $v = (x, y)$. Let $E$ be the set of edges in $G$, each edge is a pair of vertices $(v, w)$ such that $v$ and $w$ are connected through a 4-neighbor relation. The dirty floor $F_t$ is a sub-graph of $G$, where $t$ represent the time. In the initial state, $G$ is assumed to be a single connected component without holes or obstacles, and $F_0 = G$. All the cleaning robots are identical and there is no explicit communication between the robots (only broadcast and sensing actions in the local environment are allowed). All the cleaning robots start and finish their task in the same vertex. In addition, the whole system should support fault-tolerance: Even if almost all the robots cease to work before completion of the mission, the remaining ones will eventually complete the mission [82].

- 2. In the dynamic cooperative cleaners problem, the time is discrete. Let the undirected graph $G(V, E)$ denote a 2-D integer grid $\mathbb{Z}^2$ whose vertices have a binary property called contamination. Let $Cont_t(v)$ be the contamination state of the vertex $v$ at time $t$, taking either the value 1 or 0. Let $F_t$ be the contamination state of the vertex at time $t$,

```
$F_t = v \in G | Cont_t(v) = 1 \quad (3.58)$
```

$F_0$ is assumed to be a single connected component. This algorithm will preserve this property along its evolution. Let a team of k UAVs that can move on the grid G be placed at time $t_0$ on $F_0$ at point $P_0 \in F_t$. Each UAV is equipped with a sensor capable of telling the contamination status of all vertices in the digital sphere of diameter 7. In all the vertices their Manhattan distance from the UAV is equal or smaller than 3. A UAV is also aware of other UAVs which are located in these vertices and all of them agree on a common direction. Each vertex may contain any number of UAVs simultaneously. When a UAV moves to a vertex $v$, it has the possibility of cleaning this tile (i.e., causing $Cont(v)$ to become 0). The UAVs do not have any prior knowledge of the shape or size of the subgraph $F_0$ except that it is a single and simply connected component. The contaminated region $F_t$ is assumed to be surrounded at its boundary by a rubber-like elastic barrier, dynamically reshaping itself to fit the evolution of the contaminated region over time. This barrier is intended to guarantee the preservation of the simple connectivity of $F_t$ crucial for the operation of the UAVs, due to their limited memory. When a UAV cleans a contaminated vertex, the barrier retreats in order to fit the void previously occupied by the cleaned vertex. In every step, the contamination spreads, that is if $t = nd$ for some positive integer $n$, then

```
\forall v \in F_t, \forall u \in \{4 - Neighbors(v)\} , Cont_{t+1}(u) = 1 (3.59)
```

Here the term 4-Neighbors(v) simply means that the 4 vertices are adjacent to vertex $v$. While the contamination spreads, the elastic barrier stretches while preserving the simple connectivity of the region. For the UAVs traveling along the vertices of $F$, the barrier signals the boundary of the contaminated region. The UAV's goal is to clean $G$ by eliminating the contamination entirely. No central control is allowed and the system is fully decentralized: all the UAVs are identical and no explicit communication between the UAVs is allowed. An important advantage of this approach in addition to the simplicity of the UAVs is fault tolerance; even if some UAVs are no longer in good flying condition before completion, the remaining ones will eventually complete the mission, if possible. A cleaning algorithm is proposed in [7], for exploring and cleaning an unknown contaminated sub-graph $F$, expanding every $d$ time steps. This algorithm is based on a constant traversal of the contaminated region, preserving the connectivity until the region is cleaned entirely. Until the conditions of completion of mission are met, each UAV goes through the following sequence of commands. The pseudo-code is presented in Algorithm 17.

### Remark 119

Any waiting UAVs may become active again if the conditions change. More details on this implementation can be found in [7].
