# 3.2.1 General vehicle routing problem

The general vehicle routing problem (GVRP) is the problem of finding distinct feasible tours maximizing the profit determined by the accumulated revenue of all orders served by a vehicle reduced by the cost for operating the tours [39]. In the GVRP, a transportation request is specified by a non-empty set of a pickup, delivery and/or service location which have to be visited in a particular sequence by the same vehicle, the time windows in which these locations have to be visited and the revenue gained when the transportation request is served. The GVRP is a combined load acceptance and routing problem which generalizes the vehicle routing problem and pick-up and delivery problem (PDP) [88].

Definition 73 A tour of a vehicle is a journey starting at the vehicle’s start location and ending at its final location, passing all other locations the vehicle has to visit in the correct sequence, and passing all locations belonging to each transportation request assigned to the vehicle in the correct respective sequence.

Definition 74 A tour is feasible if and only if for all orders assigned to the tour compatibility constraints hold at each point in the tour time window and capacity restrictions hold.

The objective is to find distinct feasible tours maximizing the profit which is determined by the accumulated revenue of all served transportation requests, reduced by the accumulated costs for operating these tours.

The most widely studied VRPs are the capacitated VRP and the vehicle routing problem with time windows (VRPTW). Variable neighborhood search (VNS) is a meta-heuristic based on the idea of systematically changing the neighborhood structure during the search. VNS systematically exploits the following observation:

+   1. A local optimum with respect to one neighborhood structure is not necessary as for another.

+   2. A global optimum is a local optimum with respect to all possible neighborhood structures.

+   3. For many problems local optima with respect to one or several neighborhoods are relatively close to each other.

# 3.2.2 Traveling salesperson problem

The most basic strategic problem is often how to choose the order of UAV way-points in a set of possible locations.

Problem 75 Traveling salesperson problem (TSP): Given a set of n points in the plane, TSP asks if there exists a tour for the UAV that visits all these points exactly once.