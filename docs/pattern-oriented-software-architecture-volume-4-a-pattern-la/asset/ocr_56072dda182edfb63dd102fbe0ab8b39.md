# Half-Object plus Protocol **

When realizing an Encapsulated Implementation (313) or a Lookup (495) service ... ... at times we need to ensure reduced response time when accessing a single object from multiple address spaces.

Distributed systems often use designs in which clients access objects by components that reside in other address spaces. However, due to the latency and jitter incurred when exchanging requests and responses across the network, this design can be impractical when requirements demand rapid response.

Resolving the problem via replication is not always feasible. For example, a component may need access to information from multiple address spaces to carry out its behavior. Obtaining this information from each replicated component would result in significant network load and traffic, which can decrease or even eliminate the performance advantages of the component's replication. The same effect occurs for replicated components that represent a single stateful entity within the distributed system. If the state of any of the replicas is modified, the state of the other replicas must be updated accordingly across the network.

Therefore:

**Divide the objects into multiple 'half objects,' one for each address space in which they is used. Each half object implements the functionality and data required by the clients that reside in 'its' address space. A protocol between the half objects helps to coordinate their activities and keep their state consistent.**

![](bbox=[0.1, 0.73, 0.85, 0.88])