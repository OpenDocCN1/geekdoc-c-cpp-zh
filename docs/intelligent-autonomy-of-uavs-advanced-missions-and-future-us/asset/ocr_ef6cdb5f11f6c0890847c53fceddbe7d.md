coverage control algorithm. The weightings serve as an adaptive way to assess trust between UAVs and improve the overall sensing quality of the team.

Given, a convex or non-convex shaped area \( A \subset \mathbb{R}^2 \) decomposed approximately by a finite set of regular cells \( C = \{c_1, ..., c_N\} \) such that, \( A \approx \bigcup_{c \in C} c \), a coverage trajectory \( P \) with a finite set of continuous way-points \( p \), which can be written as \( P = \bigcup_{p \in P} p \), where the way-points corresponding to the centroid of a corresponding cell, and consequently a cell corresponds to an image sample, thus \( dim(P) = dim(C) \); a team of UAVs with attitude and position control, and capable of way-point navigation. Each UAV is characterized by a position in \( [X, Y, Z] \) and orientation \( [\phi, \theta, \psi] \). The variable of interest to minimize is the number of turns performed in \( P \), which correspond to the number of rotations made by a UAV around the z-axis (yaw movements). The area coverage problem oriented to mosaicking missions can be abstractly described as follows [92]:

# **Problem 117** For each quad-rotor of the team, an optimal trajectory can be computed by:

```
\( min_{\psi} \left( J(\psi) = K_1 \times \sum_{i=1}^m \psi_i^k + K_2 \quad k \in \{0, \pi/4, \pi/2, 3\pi/4\} \right) \quad (3.55)\)
```

where \( \psi_{\pm 3\pi/4} > \psi_{\pm \pi/2} > \psi_{\pm \pi/4} > \psi_0 \) and \( K_1 \in \mathbb{R} \) are weights such that \( K_2 > K_1 \).

The geometric nature of the coverage problem necessitates the proper partitioning of the space among the nodes, using a proper metric so that each node's control action should be dependent on the part of the space instead of requiring global knowledge of the state of the network. Assuming homogeneous sensor networks, the region \( A \) can be partitioned and assigned among the n nodes into polygonal cells, \( V_i, i = 1, ..., n \). The tessellation is based on the standard Euclidean metric defined as:

```
\( V_i = \{q \in A; ||q - p_i|| \le ||q - p_j||, j = 1, ..., n \} \quad (3.56)\)
```

indicating assignment of points in \( A \) to the nearest node in the Euclidean sense.

# **Definition 118** The geodesic Voronoi partitioning is defined as:

```
\( V_i^g = \{q \in A; d(q - p_i) \le d(q - p_j), j = 1, ..., n \} \quad (3.57)\)
```

It assigns parts of the space under surveillance among the nodes based on the geodesic rather than the Euclidean distance. In general, the boundaries of the geodesic Voronoi cells are comprised by line segments and hyperbolas. The geodesic Voronoi diagram consists of a tessellation of the environment \( A \), while each geodesic Voronoi cell \( V_i^g \) is always a compact set, contrary to the cells produce by the Euclidean ones, when dealing with non-convex environments [84].