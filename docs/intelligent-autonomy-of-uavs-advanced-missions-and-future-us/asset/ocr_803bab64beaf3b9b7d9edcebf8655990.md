profit to weight. In the UAV domain, many objective functions may be incorporated, such as time, energy, flight time. Different and more complex models can be discussed including the binary multiple criteria knapsack problem, problems with many constraints and multi-period as well as time-dependent models.

# 3.3 ORIENTEERING

The problem of routing one UAV over points of interest (POI) can be formulated as an orienteering problem. The orienteering problem is a generalization of the traveling salesperson problem. It is defined on a graph in which the vertices represent geographical locations at which a reward can be collected. The orienteering problem includes the traveling salesperson problem and the knapsack problem [95].

Definition 82 The orienteering problem is defined on a network where each node represents a point of interest and each arc represents travel between two nodes. Each node can be associated with a weight and each arc with a travel time. The goal is to find a maximum prize path with a travel time. The orienteering problem can be generalized to cases with time window constraints.

Definition 83 A time window is a time interval, which starts with the earliest time of a task can start, and ends with the latest time the task can end. If the earliest time is not given, the latest time is referred to as the deadline. A time window is said to be closed if both start and end times are given.

# 3.3.1 Orienteering problem formulation

The orienteering problems represent a family of vehicle routing problems which take into account practical situations where giving service to customers is optional and produces a profit if it is done within a time limit. Representing customers by vertices of a graph, the orienteering problem aims at selecting a subset of vertices and designing a route not longer than a pre-specified time distance limitation, to maximize the total collected profit. A team of uncapacitated vehicles located at a depot must visit service to a set of regular customers, while another of optional customers is available to be potentially serviced. Each optional customer generates a profit that is collected if it is serviced. The problem aims at designing vehicle routes with a time duration not longer than a pre-specified limit, serving all regular customers and some of the optional customers to maximize the total profit collected [72].

# 3.3.1.1 Nominal orienteering problem

First, the nominal orienteering problem is considered in which all input parameters are assumed to be deterministic. If N represents the set of targets and |N| its cardinality, the depot location, representing the UAV recovery