$A_{r_c}(x)$, then the total number of distribution centers $N_{r_c}(x)$ needed at each cluster $C_i$ is given by:
$N_{r_c}(x) = \int \left( \frac{R}{A_{r_c}(x)} \right) + 1$ (2.33)

Three cost functions can be considered: the total facility cost, the total transportation cost and the average inventory holding cost for the distribution centers. There are a number of significant factors that contribute to the unit cost calculation of UAVs such as climbing, hovering, descending, turning, acceleration and deceleration, rotational, and constant speed cost. To solve this problem, a two-phase algorithm can be used: in the first phase, a grid cover-couple approach is used and in the second phase, a distribution center influence area using continuous approximation approach can be proposed.

# 2.5.3.2 Interoperable framework

The inherent modular and distributed nature of the multi-agent system offers scalability, fault tolerance and parallelism. Behavior-based multi-agent architectures improve the rapid online decision making ability of a robot by decomposing a system into sub-systems with task achieving behaviors. Multi-agent architectures for service-oriented UAV applications are generally platform-oriented, leading to varied architectures for the same applications. Algorithms for service-oriented UAV applications are generalized and it is possible to use these algorithms on various platforms irrespective of the details of their implementations. Coupled layered architecture for robotic autonomy (CLARAty) is a framework for heterogeneous robot platforms with generic and reusable robotic components. CLARAty provides a framework for generalized algorithms applied to rover platforms irrespective of the implementation details. Agent design patterns defining common features allow introduction of new hardware and software components without modifying the architecture. The hybrid deliberative/reactive architecture (HDRA) is a distributed architecture for unmanned aircraft systems. In HDRA, the essential generic functionalities of a UAV are isolated for effective integration of low-level (navigation sub-system, low-level control with motion planning) and high-level (mission planning and execution) functionalities [4].

# 2.6 MISSION ANALYSIS

The contextual autonomy capability can be considered as:

+   1. Mission complexity:

+   (a) commanding structure

+   (b) types of tasks, knowledge required

+   (c) dynamic planning, analysis