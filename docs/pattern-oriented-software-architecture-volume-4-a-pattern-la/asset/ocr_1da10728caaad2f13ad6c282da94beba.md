# Memento **

When implementing an Explicit Interface (281), Introspective Interface (286), or Encapsulated Implementation (313), or when realizing an Observer (405), Command (412), or Component Configurator (490) arrangement ...

... we need to exchange state between participants without breaking encapsulation.

♦♦♦

It is often necessary to record the internal state of an object. Allowing other objects to access an object's state directly breaks encapsulation and introduces unnecessary complexity in dependent objects.

Storing and retrieving object state is common in distributed systems. For example, a persistence service may need to extract an object's state when it is passivated and hold this state so it is available the next time the object is run. If the internal state of an object is exposed for this purpose, however, it may lose control over which other objects access—and perhaps modify—its state. This lack of encapsulation can bind dependent objects to a particular state representation, which makes it hard to modify the software.

Therefore:

Snapshot and encapsulate the relevant state of the originating object within a separate memento object, and pass this memento to the object's clients instead of letting them access the object's internal state directly.

![](bbox=[0.23, 0.7, 0.87, 0.88])