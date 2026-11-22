a specific challenge from those outlined at the beginning of this section. In addition, their scope is not limited to distributed systems: all patterns apply to any software that has adaptation and extension requirements to fulfill, or that must be maintained and evolved over a long period of time:

The BRIDGE pattern (436) [GoF95] decouples an abstraction from its implementations so that the two can vary independently. It partitions an object into a handle, which represents the abstraction, and a body, which contains the implementation.

The OBJECT ADAPTER pattern (438) [GoF95] converts the interface of a class into another interface that clients expect. Adaptation lets classes work together that could not otherwise because of incompatible interfaces. The use of an object relationship to express wrapping ensures that the adaptation is encapsulated.

The CHAIN OF RESPONSIBILITY pattern (440) [GoF95] avoids coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. The receiving objects are chained together and the request is passed along the chain until an object handles it.

The INTERPRETER pattern (442) [GoF95] defines an interpreter for a simple language by modeling the grammar in terms of objects, and making this grammar representation directly executable, parameterized by a context object that carries invocation state.

The INTERCEPTOR pattern (444) [POSA2] allows event-related processing to be plugged into a framework transparently and triggered automatically when specific events occur.

The Visitor pattern (447) [GoF95] allows an operation to be performed on the elements of an object structure in which the objects can be of different types. The operation can be specialized for each type visited without actually needing to modify the types visited.

The DECORATOR pattern (449) [GoF95] supports dynamic attachment of additional behaviors to an object. Decorators provide a flexible alternative to subclassing for extending functionality.