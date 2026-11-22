
## Combined Method **

When specifying an EXPLICIT INTERFACE (281) or an ITERATOR (298) ... ... we often need to invoke multiple methods on a component together and in the same order.

❖❖❖

Clients often must invoke multiple methods on a component in the same order to perform a specific task. From a client's perspective, however, it is tedious and error-prone to call the method sequence explicitly each time it wants to execute the task on the component.

Repeating the same method call sequence across an entire application makes it harder to develop, understand, and maintain. It is easy to call the methods in the wrong order, forget to call a specific method, or pass incorrect parameters to them. Changes to the calling order, or changes to the signatures of the called methods, affects all the code executing the method sequence.

Additional problems arise in distributed and concurrent systems in which each remote call incurs networking overhead, and a sequence of calls on a mutable component may not have the desired outcome if the component is shared across threads, even if each individual method is safe against race conditions. Moreover, if any of the methods in the sequence fails, it is the responsibility of the calling client to handle this failure and to undo or roll-back the changes on the component caused by method calls prior to the one that failed.

Therefore:

Combine methods that must be, or commonly are, executed together on a component into a single method.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_331_0.png)

Clients that want to execute the method sequence issue a request to the combined method, which then executes that sequence on behalf of the clients. In addition, the implementation of the combined method handles all necessary distribution, concurrency, and failure management aspects associated with invoking the method sequence.

Using a COMBINED METHOD makes the interface of a component or an object more expressive and cohesive, because it reflects common use. Similarly, the robustness of the application improves, because there is only one place, rather than many, where the method sequence is programmed and failures are handled. Consequently, from a client's perspective, the component or object becomes easier to use.

Distribution overhead also occurs only once for calls to a combined method, as it replaces many remote calls by a single one. Similarly, concurrency hazards that can result from non-determinism are eliminated, because the entire calling sequence is synchronized, rather than each individual method call. Finally, failure handling and recovery strategies are encapsulated within the combined method, leading to a more transaction-like style of method design: either the entire sequence is executed successfully, with corresponding effects on the component or object, or, if any method in the sequence fails, it appears to clients as if the entire sequence was not executed at all, leaving the component or object unchanged.

A combined method that is based on querying or setting a group of values at once can be expressed with a Data Transfer Object (418). If the access is to traverse all the elements of an aggregate, such as a collection, a Batch Method (302) can be seen as a generalization of COMBINED METHOD, in which, instead of combining calls to different methods on an object, it is the whole loop and access of successive elements of the target object that is folded into a single call.

## Iterator **

When specifying EXPLICIT INTERFACE (281), ENUMERATION METHOD (300), COMPOSITE (319), or OBJECT MANAGER (492) ...

... we often need to access elements of an aggregate object sequentially without exposing its underlying structure.

Clients often want to traverse elements that are encapsulated within an aggregate, such as the elements maintained by a collection. Clients may not wish, however, to depend on the aggregate's internal structure to access components of interest, nor do aggregates want to expose their internal structure to clients.

To complicate matters, clients often need to traverse the components in a specific order that best fits their needs. Multiple clients may also want to access the aggregate simultaneously, and it is even possible that a single (multi-threaded) client needs to run multiple simultaneous traversals. Supporting multiple traversal strategies as well as simultaneous traversal directly within the aggregate, however, would complicate its internal structure. For example, the aggregate must maintain the concrete state of each active traversal within a separate session. Developers would also be distracted from realizing the aggregate's domain responsibility.

Therefore: Objectify the strategy to access and traverse the components maintained by the aggregate iterator into a separate iterator component. Let this iterator be the only means for clients to access the component, and allow the iterator access to the representation of the aggregate necessary for it to carry out the traversal.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_333_0.png)

Clients that want to traverse the aggregate's contained elements must first obtain an iterator from the aggregate. Clients can then use this iterator to access the elements in sequence.

An ITERATOR preserves the encapsulation of the aggregate and keeps clients independent of its internal structure. In addition, the refinement of access and traversal strategies allows multiple clients to maintain their own traversal over the aggregate's content, and single clients to run several independent traversals simultaneously. An Iterator arrangement is however most suitable in process, single-threaded component deployments.

A common ITERATOR arrangement is based on an abstract iterator that is declared as an EXPLICIT INTERFACE (281) for accessing and traversing components maintained by the aggregate. Concrete iterators derive from or implement this interface to realize particular access and traversal strategies, such as breadth-first or depth-first for tree-like hierarchies. Such a design helps to encapsulate different traversal strategies behind a uniform interface, as well as integrating new or evolving existing iterator types without modification to the existing iterator management infrastructure within the aggregate.

A COMBINED METHOD (296) on the iterator's interface avoids subtle race conditions when accessing the aggregate via iterators running in separate threads. Similarly, a BATCH METHOD (302) on the iterator's interface that supports 'chunky' access to the aggregate's elements avoids performance penalties and unnecessary network load when the iterator is remote to the aggregate.

Provide the aggregate's interface with a FACTORY METHOD (529) and a DISPOSE METHOD (531) to create and dispose of concrete iterators on client request. Both methods separate and encapsulate the lifetime control of iterators behind a common interface, and separate it from the aggregate's domain logic. If the aggregate's internal structure can be modified during a traversal, there may be a need for robust iterators. Robustness can be achieved with an OBSERVER (405) arrangement: the aggregate plays the role of a subject that notifies all active iterators whenever its internal structure changes, such as on the deletion of an aggregated component [Kof04].

## Enumeration Method **

Within an EXPLICIT INTERFACE (281), Batch Method (302), or OBJECT MANAGER (492) ... ... we may want to iterate over the elements of an aggregate component, invoking an action on each element.

Some types of aggregate components, such as graphs or trees, have representations that do not conveniently support ITERATOR-based traversal. Similarly, using an ITERATOR approach to access the elements of an aggregate that is shared between threads can incur unnecessary overhead from repeated locking. Remote aggregate access incurs an even greater overhead. It must be possible, however, to access the elements of the aggregate efficiently to execute actions on them.

To further complicate matters, there are times when an aggregate requires pre- and post-iteration code to be executed before and after the traversal. The most obvious and common case is synchronization against threaded interruption. Expecting the clients of the aggregate to write this code themselves is tedious and error-prone. In the specific case of Java thread synchronization in distributed systems, an external synchronized block is problematic, because it can give you the illusion of safety without any of the actual safety [Hen01c].

Therefore: Bring the iteration inside the aggregate and encapsulate it in a single enumeration method that is responsible for complete traversal. Pass the task of the loop—the action to be executed on each element of the aggregate—as an argument to the enumeration method, and apply it to each element in turn.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_335_0.png)
