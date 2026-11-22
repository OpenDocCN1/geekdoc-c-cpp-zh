
In contrast to an Iterator approach, Enumeration Method performs a complete traversal, including the invocation of an action on each element of the traversed aggregate, wholesale, rather than in many separate bits and pieces.

In distributed and networked environment, reducing many remote calls to a single ENUMERATION METHOD improves performance, incurs less network errors, and saves precious bandwidth. The key to these benefits is that an ENUMERATION METHOD realizes the principle of inversion of control—it is not the client that controls the iteration, but the aggregate itself. In addition, an ENUMERATION METHOD applies any of the relevant pre- and post-iteration activities on the aggregate itself, such as synchronization, performing the loop in between. This approach allows the aggregate to keep control of how it behaves: its design becomes more complete, explicit, encapsulated, and self-contained.

The action passed to an enumeration method is a Command object (358), or some kind of method reference such as a function pointer in C++ or a delegate in C#. Such a design allows the provision of a 'generic' enumeration method for the aggregate, to which clients can pass arbitrary actions. However, one liability can work against it for remote access. For the inversion of control to be efficient, calls to the Command object must be local rather than remote. This means that the Command object must be copied from the client to the server, and should not be accessed indirectly as a remote object. This constraint also has implications for the Command's code, which must also be local at the point of call, either already present or transferred on the first call. Such code transfer implies that this pattern does not apply in heterogeneous systems. Enumeration methods are, however, particularly effective in multi-threaded situations. A Batch Method may be more suitable in remote cases.

A Visitor (447) can help an enumeration method to simplify the traversal of non-linear aggregate structures such as graphs without becoming dependent on the structure. Alternatively, if the aggregate's structure is linear, such as in a doubly-linked list, an ITERATOR (298) can help to achieve this independence.

## Batch Method

Within an EXPLICIT INTERFACE (281), ITERATOR (298), or OBJECT MANAGER (492) ... we may need to perform bulk accesses on an aggregate component.

Clients sometimes perform bulk accesses on an aggregate component, for example to retrieve all elements in a collection that meet certain properties. If access to the aggregate is expensive, for example because it is remote or concurrent, accessing it separately for each element can incur significant performance penalties and concurrency overhead.

If the aggregate is remote, each access incurs latency and jitter, decreases the available network bandwidth, and introduces additional points of failure. If the aggregate is a concurrent component, synchronization and thread management overhead must be added to the cost of each access. Similarly, any other per-call housekeeping code, such as for authorization, further decreases performance. Nevertheless, it must be possible to perform bulk accesses to an aggregate efficiently and without interruption.

Therefore: Define a single batch method that performs the action on the aggregate repeatedly. The method is declared to take all the arguments for each execution of the action, for example via an array or a collection, and to return results by similar means.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_337_0.png)

A batch method folds repetition into a data structure, rather than a loop within the client, so that looping is performed before or after the method call, in preparation or follow-up respectively.

A BATCH METHOD reduces the cost of accessing the aggregate to a single access or a few 'chunked' accesses. In distributed systems this can significantly improve performance, incur less network errors, and save precious bandwidth. Although by using a BATCH METHOD each access to the aggregate becomes more expensive, the overall cost for bulk accesses has been reduced. Bulk accesses can also be synchronized as appropriate within the method call.

The trade-off in complexity is that a batch method performs significantly more housekeeping to set up and work with the results of the call, and requires more intermediate data structures to pass arguments and receive results. The higher are the costs for networking, concurrency, and other per-call housekeeping, however, the more affordable this overhead becomes. BATCH METHOD can be seen as a generalization of Combined Method, in which a whole loop traversal is folded into the target, not simply a short sequence of different methods.

Simplistically, the parameters of a batch method are either in or out, and these may be expressed as simple collections, such as arrays of values or name-value pairs, or even variable argument lists, assuming appropriate type-safe language support exists. In parameters list elements that are to be sent from the caller to the aggregate, such as elements to add or keys to query. Out parameters, possibly expressed as return values, list results returned from the aggregate, such as found values.

Typically, batch methods are specific rather than general. That is, they are named after a particular action and their arguments reflect the inputs and results directly. For example, finding values that match keys can be expressed as a single method. However, if more generalization is required, further parameters that control the encapsulated loop are needed. Examples finding all entries that are older than a particular date, or greater than a particular value. The most generalization that is possible is to pass in a predicate or some control code in the form of a COMMAND object (412), which makes a BATCH Method more like an ENUMERATION METHOD (300), and with similar liabilities in a distributed environment.

## 13 Component Partitioning

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_340_0.png)

Anna Buschmann, partitioning a Lego building © Frank Buschmann

Components are the implementation building blocks that provide well-defined services to their clients. How these services are realized is generally of no interest to the clients. While this black-box view is beneficial for component users, component developers cannot ignore the need for an internal component design. This chapter, therefore, presents six patterns that help to structure the implementation of a component. The focus of these patterns is on general component decomposition and the support for various component deployment scenarios in a distributed system.

Component-based software development is a key technology in modern software construction. The core idea is that software can be composed of well-defined modular building blocks, each providing a specific, coherent, and self-contained service through an interface. A defining characteristic of components and their composability is that they are based on a strong form of encapsulation and a range of choices concerning application binding time and location. This strong encapsulation of implementation details yields the two primary benefits of component-based software development:

- **Productivity.** If the components that are used in the development of an application already exist or can be purchased as third party products, this can markedly improve the productivity of software development.

- **Quality.** (Re-)using existing components with a well-established pedigree can improve software quality. Such components are tested, debugged, and tuned, and developers know and can rely on their properties.

Providing an appropriate component realization, one that keeps its implementation details well-encapsulated, can however be hard in practice, due to the following challenges:

- **Component partitioning.** From an outside view, a component is a monolithic building block that provides well-defined services to its clients. Such a view is impractical, however, from a component-internal and development perspective. Large components in particular would be hard to understand, evolve, and maintain, and their implementation would be likely to involve a big chunk of 'spaghetti' code. To support the internal qualities of a component, such as understandability and maintainability, it is thus necessary to partition it into more fine-grained structures. Achieving the right partitioning can however be a challenge: the component's constituent parts, and their relationships and interactions, should portray the component's main responsibility well, but each specific part by itself should also be semantically meaningful to, and maintainable, by the programmer.
