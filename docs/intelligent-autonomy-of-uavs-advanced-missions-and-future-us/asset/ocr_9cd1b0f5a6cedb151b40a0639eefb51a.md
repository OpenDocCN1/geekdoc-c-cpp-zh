These two constraints ensure that each UAV must leave and return to the depot node.

```
\sum_{i \in S} \sum_{j \notin S} x_{ijk} \ge 1, \forall k = 1, \dots, m, \forall S \subseteq V; 0 \notin S \quad (4.54)
```

This constraint is the connectivity constraint, avoiding sub-tours generation on the final solution.

Many approaches can be proposed to solve this problem such as the computational intelligence with genetic algorithm [54], artificial bee colony algorithm [90], and a set covering approach [12].

# 4.3.2.2 Exploration

There are different strategies proposed for robotic exploration [95]:

+   1. Frontier-based exploration: A group of UAVs are directed to regions on the boundary between unexplored space and the space known to be open. In this strategy, each UAV builds and maintains its global map. During the mission, each UAV shares perceptual information with the others.
+   
+   2. Role-based exploration: UAVs are categorized in two groups:
+   
+      (a) Relays: They maintain the connection between explorers and a base station responsible for controlling the mission. If relays discover information about the zone while relaying, this information is added to the exploration team knowledge.
+   
+      (b) Explorers: They explore an unknown zone and communicate their findings to a relay in previously agreed rendez-vous points. They use frontier-based exploration strategy.
+   
+   3. Market-driven exploration: The exploration task is divided into sub-tasks. In this strategy, UAVs place bids on the sub-tasks and when communication strength is factored into the bids, UAVs avoid going beyond communication range.

The design of a multi-target exploration/visiting strategy for a team of UAVs in a cluttered environment is able to

+   1. Allow visiting multiple targets at once (for increasing the efficiency of the exploration), while
+   
+   2. Always guaranteeing connectivity maintenance of the group despite some typical sensing/communication constraints representative of real-world situations
+   
+   3. Without requiring presence of central nodes or processing units, and