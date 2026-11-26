
Projecting C onto the extended line through AB provides the solution. If the projection point P lies within the segment, then P itself is the correct answer. If P lies outside the segment, then the segment endpoint closest to C is instead the closest point (A or B).

## B) Cylinder-Cylinder

See Fig. 6. Here we compute the distance between two line segments. The problem of determining the closest points between two line segments S1: (P1Q1) and S2: (P2Q2) (and therefore the distance) is more complicated than computing the closest points of the lines L1 and L2 of which the segments are a part. Only when the closest points of L1 and L2 happen to lie on the segments does the method for closest points between lines apply. For the case in which the closest points between L1 and L2 lie outside one or both segments, a common misconception is that it is sufficient to clamp the outside points to the nearest segment endpoint. It can be shown that if just one of the closest points between the lines is outside its corresponding segment, that point can be clamped to the appropriate endpoint of the segment and the point on the other segment closest to the endpoint is computed. If both points are outside their respective segments, the same clamping procedure must be repeated twice.

## C) Cylinder-Prism

See Fig. 6. The prismatic surfaces are divided into triangles. In this case we compute the distance between a line segment and a triangle. The closest pair of points between a line segment point PQ and a line is not necessarily unique. When the line segment is parallel to the plane of the triangle, there may be an infinite number of equally close passes. However, regardless of whether the segment is parallel to the plane or not, it is always possible to locate a point such that the minimum distance falls either between the end point of the segment and the interior of the triangle or between the segment and an edge of the triangle. Thus, the closest pair of points (and therefore the distance) can be found by computing the closest pairs of points between the following entities:

- Segment PQ and triangle edge AB.
- Segment PQ and triangle edge BC.
- Segment PQ and triangle edge CA.
- Segment endpoint P and point of triangle (when P projects inside ABC)
- Segment endpoint Q and point of triangle (when Q projects inside ABC).

The number of tests required to calculate the distance can be reduced in some cases.

![](img/0d4685a922a097ef5678003d775e0a5f_606_0.png)

## 7. Obtaining adjacent configurations

The discrete configuration space is obtained by means of generating adjacent configurations. Given a feasible configuration C^i, it is said that a new configuration C^P is adjacent to the first if it is also feasible (i.e. it fulfils the characteristics associated to the robot modelling and avoids collisions, the obstacles), and in addition the following three properties are fulfilled:

- 1. The position of the end-effector that corresponds to a node of the discrete workspace is at a distance of one unit with respect to the position of the end-effector of configuration C^i. That means that at least one of the following conditions has to be fulfilled:

|a_x^k - a_x^m| = \Delta x |a_y^k - a_y^m| = \Delta y |a_z^k - a_z^m| = \Delta z (2)

n being the subscript corresponding to the significant point associated to the end-effector of the robot. For PUMA 560 with mobility in the base, p=7, as can be seen in Fig. 1. What we obtain is a sequence of configurations that is contained in the path, so that by using interpolation we can obtain a collision-free and continuous path.

- 2. Verification of the absence of obstacles between adjacent configurations C^i and C^P. Since the algorithm works in a discrete space it is necessary to verify that there are no obstacles between adjacent configurations, for which the following condition is set out:

|a_x^p a_t^p| <= 2 min(r_t) (3)

where r_t is the characteristic dimension of the smallest patterned obstacle. This condition is necessary to guarantee that the distance for each link between two adjacent configurations is less than the characteristic dimension of the smallest patterned obstacle.

- 3. Configuration C^P must be such that it minimizes the following objective function:

||C^P - C'|| = \sum_{j=1}^n ((a_{xj}^p - a_{xj}')^2 + (a_{yj}^p - a_{yj}')^2 + (a_{zj}^p - a_{zj}')^2) (4)

n being the number of significant points of the robot. This third property facilitates the final configuration to be reached even for redundant robots, i.e. the robot’s end-effector should not be part, at the final node, of a configuration different from the desired one. On the other hand, this property has an influence on the configurations generated, facilitating the configurations in the neighbourhoods at the end so that they are compatible with the end.

An optimization procedure is set by using a sequential quadratic programming method (SQP). This method serves to minimize a quadratic objective function subject to a set of constraints which might include those from a simple limit to the values of the variables, linear restrictions and nonlinear continuous constraints. This is an iterative method. Applying this procedure to the path planning problem, the objective function used is given by Eq. (4). The constraints are associated to the geometry of the robot, the limits of the actuators and the avoidance of collision. And the configuration C^i is used as an initial estimation for its resolution. The solution of this optimization problem gives the adjacent configuration C^P looked for. By repeating the obtaining of adjacent configuration, the discrete configuration space of the robot is obtained. These configurations are recorded in a graph.

## 8. “Sequential” algorithm applied to solving the trajectory planning problem. Problem statement

### 8.1 Introduction

The “sequential” algorithm is based on an indirect approach to solving the trajectory planning problem. The algorithm takes into account the characteristics of the actuators (torque, power, jerk and consumed energy), the interpolation functions and the obstacles in the workspace. It generates the configuration space. Then, a graph is associated to the previously obtained configuration space, which allows a collision-free path to be obtained between the initial and final configurations. Once the path is available, the dynamic characteristics of the robot are included, setting an optimal trajectory planning problem which aims to obtain the minimum time trajectory that is compatible with the robot features and the actuator capabilities (torque, jerk and consumed energy constraints).

### 8.2 Obtaining a path

First, the algorithm solves the path planning problem, obtaining the discrete configuration space of the robot (the discrete configuration space is generated by means of adjacent configurations, see Section 7) and then the minimum distance path is calculated. This path (a sequence of m configurations) is obtained by associating a weighted graph to the discrete configuration space and looking for the minimum weighted path. In the graph, the nodes correspond to the robot configurations and the arcs are related to joint displacements between adjacent configurations. The weight corresponding to the arc that goes from node k ( C robot configuration) to node p ( C' robot configuration), can be given as:

a(k,p) = \sum_{i=1}^{3(N-1)} (x_i^p - x_i^k)^2  (5)

when that C and C' are adjacent. In addition C and C' must satisfy both type (3) constraints that avoid the obstacles between configurations and the angle increased from C to C' must be smaller than the magnitude of the forbidden zone for that joint, so that large displacements are avoided for movement between adjacent configurations.
In case the points above mentioned are not satisfied, then we consider that a(k,p) = ∞ . Finally, the searching is started in the weighted graph with the path that joins the node corresponding to the initial configuration to the node corresponding to the final configuration. Since the arcs satisfy that a(k,p) ≥ 0, the Dijkstra's algorithm is used to obtain the path that minimises the distance between the initial and final configurations. If this path exists, it is easy to obtain a sequence of m robot configurations S.

### 8.3 Interpolation function

Once the path has been obtained (at this point, the algorithm uses Cartesian coordinates), we have a sequence of m robot configurations, S = [S_i(q_i), S_i(q_i)... S_m(q_m)]. These configurations are expressed now in joint coordinates. And the objective now is to look for a minimum time trajectory (t_min), that contains them. The path is decomposed into m-1 intervals, so the time needed to reach the S_{i+1} configuration from the initial S_i is t_j and the time spent in the segment j (between S_i and S_{i+1} configurations) will be t_{j+1}. Cubic interpolation functions have been used for joint trajectories. They are defined by means of joint variables between successive configurations, so that for the segment j it is:
