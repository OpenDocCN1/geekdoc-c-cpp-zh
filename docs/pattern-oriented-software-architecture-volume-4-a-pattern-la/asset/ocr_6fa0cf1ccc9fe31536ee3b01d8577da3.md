# Object Manager **

When implementing a Client Request Handler (246), Server Request Handler (249), Reactor (259), Acceptor-Connector (265), Asynchronous Completion Token (268), Microkernel (194), Reflection (197), Thread-Specific Storage (392), Immutable Values (396), Container (488), Component Configurator (490), or Row Data Gateway (542) arrangement ...

... we must often manage the access to and lifetime of specific types of objects, and their resources and relationships.

***

Some objects within an application, such as resource or server-side component objects, require careful access control and life-cycle management to maintain and use them efficiently and correctly. Implementing this functionality within the objects themselves, however, burdens them with complex responsibilities and makes them hard to use and evolve.

Similarly, clients are not responsible for the actual management of such objects, since that would couple them to the concrete type of the objects, their access constraints, and the lifecycle policy. This situation would also make discovery of objects harder, such as finding an object via a key. Ultimately, these dependencies increase coupling and complexity within an application. Ideally, therefore, a client should depend only on an object's usage interfaces, not its housekeeping obligations.

Therefore:

**Separate object usage from object lifecycle and access control. Introduce a separate object manager whose responsibility is to manage and maintain a set of objects.**

![](bbox=[0.1, 0.74, 0.85, 0.9])