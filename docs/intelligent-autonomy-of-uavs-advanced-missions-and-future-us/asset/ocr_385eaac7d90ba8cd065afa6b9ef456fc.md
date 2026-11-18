+   1. The environment E is static and consists of a simple polygonal outer boundary together with disjoint simple polygonal holes. Simple means that each polygon has a single boundary component, its boundary does not intersect itself, and the number of edges is finite.

+   2. UAVs are identical except for their unique identifiers (0, ..., N − 1).

+   3. UAVs do not obstruct visibility or movement of other UAVs.

+   4. UAVs are able to locally establish a common reference frame.

+   5. There are no communication errors nor packet losses.

A centralized algorithm to incrementally partition the environment E into a finite set of openly disjoint star-convex polygonal cells is used. The algorithm operates by choosing at each step a new vantage point on the frontier of the uncovered region of the environment, then computing a cell to be covered by that vantage point (each vantage point is in the kernel of its corresponding cell). The frontier is pushed as more and more vantage point-cell pairs are added until eventually the entire environment is covered. The vantage point-cell pairs form a directed rooted tree structure called the partition tree [73].

# 4.2.2.3 Wireless sensor network

A wireless sensor network (WSN) is a distributed system of sensor nodes interconnected over wireless links. Sensors gather data about the physical world and transmit these data to a central through single-hop or multi-hop communications. Wireless sensor nodes have integrated batteries with limited energy resources. Sensor nodes can be either thrown in as a mass or placed one by one during deployment. Deployment planning requires consideration of several objectives such as energy consumption, sensing coverage, network lifetime, network connectivity, etc. Often these objectives conflict with one another, and operational trade-offs must be established during network design. In pre-determined deployment, the locations of the nodes are specified. This type of deployment is used when sensors are expensive or their operation is meaningfully affected by their position. Self-deployment is proposed as a technique assuming the sensors’ own mobility. Potential fields or virtual force based approaches are used to spread sensors out from a compact or random initial configuration to cover an unknown area [2].

**Wireless sensor network deployment strategy** A major design step is to selectively decide the locations of the sensors in order to maximize the covered area of the targeted region. There are different sensor network deployment strategies: sensor capabilities, base station options, initial energy assignment, sensor locations, and traffic generation pattern are the key parameters used to describe WSN deployment strategies. Most strategies with fixed sinks try to optimize routing/transmission power. They try to maximize