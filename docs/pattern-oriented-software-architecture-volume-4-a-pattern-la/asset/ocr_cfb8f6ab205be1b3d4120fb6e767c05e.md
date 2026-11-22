Statistics interfaces. Clients can obtain an initial extension interface onto the warehouse topology via a TopologyInterfaceFactory. Once a client has access to a specific extension interface, it can use the interface's navigation functionality to access any other extension interface provided by the warehouse topology, provided that the client has appropriate access rights.

The diagram below sketches the EXTENSION INTERFACE design for the warehouse topology:

![](bbox=[0.12, 0.28, 0.83, 0.66])

Providing role-specific extension interfaces for the warehouse topology contributes significantly to its openness to controlled evolution. The fundamental partitioning of this domain object into an explicit interface that is separated from its encapsulated implementation supports client stability if the implementation changes. Extension interfaces add to this and support client stability even in the case of specific changes and extensions to the warehouse topology's public contract. In particular, a client that uses a specific extension interface is unaffected by the addition of new extension interfaces to the