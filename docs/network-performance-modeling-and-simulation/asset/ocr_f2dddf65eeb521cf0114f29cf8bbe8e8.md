# Bisection Width

The network bisection width is the minimum number of channels required to be removed to cut the network into two equal parts. Therefore, the bisection width is related to the maximum communication bandwidth supported between two separated parts in the network.

# Number of Links

The total number of links is related to the maximum total bandwidth provided in a network. In an ideal case, all the links can be used for transmitting data at the same time and give the peak throughput of the network. So the number of links is an indication of degree of concurrency of communications. The number of links also affects the cost of the network interconnection.

# Node Degree

The node degree is the number of I/O ports associated with each node in the network. When we design a scalable network, we would like to have the node degree independent of the network size to reduce the cost. Limited wire density and pin count in the current VLSI packaging technology restrict the node degree in a feasible network.

# Symmetry

A network is symmetric if it is isomorphic to itself with any node as the origin. In a symmetric network, the network is the same seen from any node. For uniform traffic, a symmetric network has the same traffic loading in all channels, and “hot-spot” effects, which may occur in an asymmetric network, are reduced.

# Network Mapping

No matter what form of network we design, we need to map the network onto a two- or three-dimensional space for implementation. This network mapping directly determines the physical channel width and wire length. Thus propagation delay, clock speed, and transmission power all depend on the network mapping.