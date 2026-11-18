
path following of multiple unmanned aerial vehicles over time-varying networks, AIAA Journal of Guidance, Control and Dynamics, vol. 36, pp. 499-516, 2013.

[92] Xiang, Y.; Xuan, Z.; Tang, M.; Zhang, J.; Sun, M.: 3D space detection and coverage of wireless sensor network based on spatial correlation, Journal of Network and Computer Applications, vol. 61, pp. 93-101, 2016.

[93] Yazıcıoğlu, A. Y.; Abbas, W.; Egerstedt, M.: Graph distances and controllability of networks, IEEE Transactions on Automatic Control, vol. 61, pp. 4125-4130, 2016.

[94] Zervoudakis, F.; Rosenblum, D. S.; Elbaum, S.; Finkelstein, A.: Cascading verification: an integrated method for domain-specific model checking, In Proceedings of the 9th ACM Joint Meeting on Foundations of Software Engineering, pp. 400-410, 2013.

![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_162_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Orienteering and Coverage

## 3.1 INTRODUCTION

In this chapter, operations concern generic aerial robotic problems, such as **orienteering**, and **coverage** in applications such as surveillance, search and rescue, geo-location, exploration, monitoring, mapping, etc. The use of UAVs, instead of ground robots, provides several advantages. The capacity to fly allows avoiding obstacles and having a bird’s-eye view. A Minkowski sum of an obstacle expands the obstacle according to the UAV’s size, while simultaneously, the UAV shrinks to a reference point. In large outdoors, the Minkowski sum represents the inaccessible area for the UAV. If the Minkowski sums of different obstacles intersect, then they will be merged into one to form a closed inaccessible area for the UAV. The space outside the union region is regarded as the free space for the UAV, and consequently, the UAV can follow paths in it. If they have a small size, they can also navigate in narrow outdoor and indoor environments and they represent only a limited invasive impact. Before proceeding further on orienteering and coverage, some basic features of operational research involved in UAV missions are presented. These are the vehicle routing problem, traveling salesperson problem, postperson problem and knapsack problem. The material in this section is not intended to be exhaustive, but rather to provide a sufficient introduction to those who may be unfamiliar with such topics.

## 3.2 OPERATIONAL RESEARCH PRELIMINARIES

This section presents some fundamental algorithms in UAV mission planning such as the vehicle routing problem, the traveling salesperson problem and its variants, the postperson problem be it Chinese or rural, and finally the knapsack method.

### 3.2.1 General vehicle routing problem

The general vehicle routing problem (GVRP) is the problem of finding distinct feasible tours maximizing the profit determined by the accumulated revenue of all orders served by a vehicle reduced by the cost for operating the tours [39]. In the GVRP, a transportation request is specified by a non-empty set of a pickup, delivery and/or service location which have to be visited in a particular sequence by the same vehicle, the time windows in which these locations have to be visited and the revenue gained when the transportation request is served. The GVRP is a combined load acceptance and routing problem which generalizes the vehicle routing problem and pick-up and delivery problem (PDP) [88].

Definition 73 A tour of a vehicle is a journey starting at the vehicle’s start location and ending at its final location, passing all other locations the vehicle has to visit in the correct sequence, and passing all locations belonging to each transportation request assigned to the vehicle in the correct respective sequence.

Definition 74 A tour is feasible if and only if for all orders assigned to the tour compatibility constraints hold at each point in the tour time window and capacity restrictions hold.

The objective is to find distinct feasible tours maximizing the profit which is determined by the accumulated revenue of all served transportation requests, reduced by the accumulated costs for operating these tours.

The most widely studied VRPs are the capacitated VRP and the vehicle routing problem with time windows (VRPTW). Variable neighborhood search (VNS) is a meta-heuristic based on the idea of systematically changing the neighborhood structure during the search. VNS systematically exploits the following observation:

- 1. A local optimum with respect to one neighborhood structure is not necessary as for another.
- 2. A global optimum is a local optimum with respect to all possible neighborhood structures.
- 3. For many problems local optima with respect to one or several neighborhoods are relatively close to each other.

### 3.2.2 Traveling salesperson problem

The most basic strategic problem is often how to choose the order of UAV way-points in a set of possible locations.

Problem 75 Traveling salesperson problem (TSP): Given a set of n points in the plane, TSP asks if there exists a tour for the UAV that visits all these points exactly once.

In general, the TSP includes two different kinds:

- 1. The symmetric traveling salesperson problem (STSP): there is only one way between two adjacent cities, i.e., the distance between cities A and B is equal to the distance between cities B and A.
- 2. The asymmetric traveling salesperson problem (ATSP): there is no such symmetry and it is possible to have two different costs or distances between two cities.

TSP is a representative of a large class of problems known as combinatorial problems. Among them, TSP is one of the most important, since it is easy to describe but difficult to solve. There are many variations to the TSP where a tour of minimum length has to be found that passes through every target location precisely once. Some are listed below:

- 1. The Euclidean traveling salesperson problem (ETSP) is a TSP where the distances between the vertices are precisely the Euclidean distances of the target locations in the plane.
- 2. The Dubins traveling salesperson problem (DTSP) refers to a kinematically constrained vehicle, such as an airplane at a constant altitude.
- 3. The traveling salesperson problem with neighborhoods (TSPN) extends the TSP to the case where each vertex of the tour is allowed to move in a given region. This approach takes into account the communication range or the sensor footprint of the UAV.
- 4. The Euclidean traveling salesperson problem with neighborhoods (ETSPN) seeks for a shortest Euclidean path passing through the regions.
- 5. The traveling repairman problem, also known as delivery man problem or minimum latency problem, aims to find a tour, or a Hamiltonian cycle, on a given graph that minimizes the total traveling time plus the waiting time sum across every customer (relatively to some fixed node).
- 6. The dynamic traveling repairman problem (DTRP) in which the UAV is required to visit a dynamically changing set of targets [16] is an example of distributed task allocation problems.
- 7. The k-traveling repairman problem (k-TRP): The traveling repairman problem with differentiated waiting times is a variation of the traveling repairman problem and traveling salesperson problem with cumulative costs. The waiting time, or latency, of customer k is the total time involved in the path 1 to k in the tour and can also be thought of as delay for service. The traveling time is sometimes viewed as latency of the repairman. Given an undirected graph G = (V, E) and a source vertex s ∈ V, the k-TRP, also known as the minimum latency problem, asks for k tours, each starting at s and together covering all the vertices such that the sum of the latencies experienced by the customers is minimum. The latency of a customer p is defined to be the distance traveled before visiting p for the first time.

At the higher decision making level, the dynamics of the UAV are usually not taken into account and the mission planner might typically choose to solve the ETSP. The first step determines the order in which the way-points should be visited by the UAV. At the lower level, a path planner takes as an input this way-point ordering and designs feasible trajectory between the way-points respecting the dynamics of the UAV. Even if each problem is solved optimally, however, the separation into two successive steps can be inefficient since the sequence of points chosen by the TSP algorithm is often hard to follow for the physical system. In order to improve the performance of the UAV system, mission planning and path planning steps should be integrated [33].

### 3.2.2.1 Deterministic traveling salesperson

A salesperson has to visit several cities (or road junctions). Starting at a certain city, the salesperson wants to find a route of minimum length which traverses each of the destination cities exactly once leading back to his starting point. Modeling the problem as a complete graph with n vertices, the salesperson wishes to make a tour or Hamiltonian cycle, visiting each cycle exactly once and finishing at the initial city. A TSP instance is given by a complete graph G on a node set V = {1, 2, ... m} for some integer m and by a cost function assigning a cost cij to the arc (i, j) for any i, j in V. The salesperson wishes to make the tour whose total cost is minimum where the total cost is the sum of the individual costs along the edges of the tour.

Remark 76 There are different approaches for solving the traveling salesperson problem. Classical methods consist of heuristic and exact methods. Heuristic methods like cutting planes and branch and bound can only optimally solve small problems, whereas Markov chains, and tabu search are good for large problems. Besides, some algorithms based on greedy principles such as nearest neighbor and spanning tree can be introduced as efficient solving methods. New methods such as nature-based optimization algorithms, evolutionary computation, neural networks, ant systems, particle swarm optimization, simulated annealing, bee colony optimization, intelligent water drops algorithms, and artificial immune systems are among solving techniques inspired by observing nature [24].

G has a traveling salesperson tour with cost at most k. Given a TSP instance with m nodes, any tour passing once through any city is a feasible solution and its cost leads to an upper bound to the least possible cost. Algorithms that construct in polynomial time with respect to m feasible solutions, and thus upper bounds for the optimum value, are called heuristic. In general, these algorithms produce solutions but without any quality guarantee as
