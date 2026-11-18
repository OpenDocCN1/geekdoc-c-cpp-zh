
## Algorithm 14 Lloyd's Method

- 1. Given a polygon P and a set of k generating points at positions z_i.
- 2. Loop
  - (a) Construct the Voronoi diagram {V_i} for the points {z_i}.
  - (b) Compute the centroid {c_i} for each Voronoi cell {V_i}.
  - (c) Set each point {z_i} to the position of its associated centroid {c_i}.
  - (d) If this new set of points meets some convergence criterion, terminate.
- 3. end Loop

For non-slowly varying density function, timing information must be included in the motion of the UAVs, for example as in [55]:

```
\frac{d}{dt} \left( \sum_{i=1}^n \int_{V_i} \|q - c_i\|^2 \phi(q,t) dq \right) = 0 \quad (3.51)
```

The mass m_i and center of mass c_i of the i^{th} Voronoi cell V_i is

```
m_{i,t}(p,t) = \int_{V_i} \dot{\phi}(q,t) dq \\
c_{i,t} = \frac{1}{m_{i,t}} \left( \int_{V_i} q \dot{\phi}(q,t) dq \right) \quad (3.52)
```

The solution can be given by:

```
\dot{p}_i = c_{i,t} - \left( k + \frac{m_{i,t}}{m_{i,0}} \right) (p_i - c_{i,0}) \quad (3.53)
```

**Zermelo-Voronoi diagram** In many applications of UAV, significant insight can be gleaned from data structures associated with Voronoi-like partitioning [10]. A typical application can be the following: given a number of landing sites, divide the area into distinct non-overlapping cells (one for each landing site) such that the corresponding site in the cell is the closest one (in terms of time) to land for any UAV flying over this cell in the presence of winds. A similar application that fits in the same framework is the task of sub-dividing the plane into guard/safety zones such that a guard/rescue aircraft residing within each particular zone can reach all points in its assigned zone faster than any other guard/rescuer outside its zone. This is the generalized minimum distance problems where the relevant metric is the minimum intercept or arrival time. Area surveillance missions can also be addressed using a frequency based approach where the objective implies to optimize the elapsed time between two consecutive visits to any position known as the refresh time [4].

The construction of generalized Voronoi diagrams with time as the distance metric is in general a difficult task for two reasons:

- 1. The distance metric is not symmetric and it may not be expressible in closed form.
- 2. Such problems fall under the general case of partition problems for which the UAV's dynamics must be taken into account.

It is assumed that the UAV's motion is affected by the presence of temporally varying winds. Since the generalized distance of this Voronoi-like partition problem is the minimum time to go of the Zermelo problem, this partition of the configuration space is known as Zermelo-Voronoi diagram (ZVD). This problem deals with a special partition of the Euclidean plane with respect to a generalized distance function. The characterization of this Voronoi-like partition takes into account the proximity relations between a UAV that travels in the presence of winds and the set of Voronoi generators. The question of determining the generator from a given set which is the closest in terms of arrival time, to the agent at a particular instant of time, reduces the problem of determining the set of the Zermelo-Voronoi partition that the UAV resides in at the given instant of time: this is the point location problem. The dynamic Voronoi diagram problem associates the standard Voronoi diagram with a time-varying transformation as in the case of a time-varying winds. The dual Zermelo-Voronoi diagram problem leads to a partition problem similar to the Zermelo-Voronoi diagram with the difference that the generalized distance of the dual Zermelo-Voronoi diagram is the minimum time of the Zermelo problem from a Voronoi generator to a point in the plane. The minimum time of the Zermelo navigation problem is not a symmetric function with respect to the initial and final configurations.

**Environment with polygonal obstacles** Solutions of the coverage control problem based on partitioning the mission space overlap the fact that the overall sensing performance may be improved by sharing the observations made by multiple sensors. In addition, many approaches assume uniform sensing quality and an unlimited sensing range. A number of solution techniques are also based on a centralized controller, which is inconsistent with the distributed communication and computation structure of sensor networks. Moreover, the combinatorial complexity of the problem constrains the application of such schemes to limited-size networks. Finally, another issue that appears to be neglected is the movement of sensors, which not only impacts sensing performance but also influences wireless communication: because of the limited on-board power and computational capacity, a sensor network is not only required to sense but also to collect and transmit data as well. For this reason, both sensing quality and communication performance need to be jointly considered when controlling the deployment of sensors.

**Problem 116 Coverage with polygonal obstacles:** The mission space \(\Omega \subset \mathbb{R}^2\) is a non-self-intersecting polygon. The mission space may contain obstacles which can interfere with the movement of the sensor nodes and the propagation of event signals. The boundaries of these obstacles are modeled as \(m\) non-self-intersecting polygons properly contained in \(\Omega\).

\(\max_s \int_\Omega R(x)P(x,s)dx\)

subject to \(s_i \in F, i = 1, ..., N\) where

\(P(x,s) = 1 - \prod_{i=1}^N \hat{p}_i(x,s)\)

and

\(\hat{p}_i(x,s_i) = \left\{ \begin{array}{ll} p_i(x,s_i) & \text{if } x \in V(s_i) \\ \bar{p}_i(x,s_i) & \text{if } x \in \bar{V}(s_i) \end{array} \right.\) (3.54)

with

\(p_i(x,s_i) = p_0 \text{exp}^{-\lambda ||x-s_i||}\)

and \(\bar{p}_i(x,s_i) \le p_i(x,s_i)\)

A gradient-based motion control scheme is developed in [105] to maximize the joint detection probability of random events in such mission spaces, taking into account the discontinuities that are introduced by obstacles in the sensing probability models. The optimization scheme requires only local information at each node. A modified objective function is also proposed which allows a more balanced coverage when necessary.

## Area coverage in non-convex environment

Non-convex domains pose non-convex optimization problems with non-convex constraints. An approach based on the Lloyd algorithm and tangent bug algorithm is presented in [19]. The tangent bug algorithm is a local path planner with obstacle avoidance behavior. The control strategy is composed of two layers of abstraction:

- 1. The Lloyd algorithm provides goal updates based on successive computation of Voronoi regions and their centroids on the upper level. The geodesic distance helps keeping the UAV inside the environment region on its way to the target. The geodesic distance measure calculates the paths along the boundaries and avoids the obstacles.
- 2. Tangent bug algorithm plans the UAV path to the next centroid target position on the lower level. It is a simple but efficient sensor-based planner capable of handling unknown environments by using a range sensor. This algorithm shows both characteristic behaviors:
  - (a) Motion-toward-target, a form of gradient descent.
  - (b) Boundary-following, a form of exploration of obstacle boundary.

The description of the implemented navigation algorithm is detailed in Algorithm 15 while the tangent bug subroutine is given in Algorithm 16. The proposed control strategy computes the Lloyd algorithm using only the virtual generators.

## Algorithm 15 Coverage for Non-Convex Environment

```
1. Set of UAVs i = 1, ..., n with initial positions p_i^s in environment Q and each UAV is provided with:
   (a) Localization and knowledge of Q
   (b) Voronoi region computation
   (c) subroutine tangent bug algorithm
2. initialize at time T_i^s = 0, g_i^real <- p_i^s, g_i^virt <- p_i^s
3. Loop
   (a) Acquire positions p_i and {g_j^virt}_{j=1}^k, j != i of k neighbors
   (b) Construct the local Voronoi region V_i associated with g_i^virt
   (c) Compute the mass centroid C_V_i of the Voronoi region and update virtual target position t_i^virt <- C_V_i
   (d) Run tangent bug algorithm
4. end Loop
5. compute the final Voronoi region associated with g_i^real
```

In distributed mobile sensing applications, networks of agents that are heterogeneous respecting both actuation as well as body and sensory footprint are often modeled by recourse to power diagrams: generalized Voronoi diagrams with additive weights. In [9], power diagrams are used for identifying collision-free multi-robot configurations, and a constrained optimization framework is proposed combining coverage control and collision avoidance for fully actuated disk-shaped robots.

Most weighted Voronoi cells assume the correct weightings are known a priori. In [69], an algorithm is proposed to adapt trust weightings online using only comparisons between a UAV’s sensor measurements, and those of its neighbors. A measure of sensor discrepancy is integrated into a cost function for the team, and used to derive an adaptation law for each UAV to change its trust weightings on line, while simultaneously performing a Voronoi-based
