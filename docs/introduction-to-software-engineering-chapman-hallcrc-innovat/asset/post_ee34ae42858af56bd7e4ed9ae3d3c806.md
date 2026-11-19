
- 2. Builder—This pattern separates the construction of a complex object from its representation.

- 3. Factory method—This pattern defines an interface for creating a single object and allows subclasses to decide which class to instantiate.

- 4. Prototype—This pattern specifies the kinds of objects to create using a prototypical instance and creates new objects by copying this prototype. In theory, this can aid in the development of projects that use a rapid prototyping life cycle.

- 5. Singleton—This pattern makes sure that a class has only a single instance.

### Structural patterns

- 6. Adapter—This pattern converts the interface of a class into another interface that the clients of the class expect. This function is called bridgeware or glueware in other contexts.

- 7. Bridge—This pattern ensures that an abstraction is separate from details of its implementation.

- 8. Composite—This pattern allows objects to be grouped into tree structures where both individual objects and compositions of objects can be accessed.

- 9. Decorator—This pattern attaches additional responsibilities to an object dynamically while keeping the same interface.

- 10. Façade—This pattern provides a unified interface to a set of interfaces in a subsystem.

- 11. Flyweight—This rare pattern uses a form of sharing to treat large numbers of similar objects efficiently.

- 12. Proxy—This pattern provides a placeholder for another object to control access to it.

### Behavioral patterns

- 13. Chain of responsibility—This pattern allows giving more than one object a chance to handle a request by the request's sender. This can be highly useful if there are alternative responders, including fallback operations.

- 14. Command—This rare pattern encapsulates a request as an object, thereby allowing clients to be given different requests.

- 15. Interpreter—This large-scale pattern allows designers to use a representation of a language grammar for parsing. This can be helpful for developing code metrics.

- 16. Iterator—This pattern provides a way to access the elements of an aggregate object sequentially without exposing its underlying representation, which need not be an array.

- 17. Mediator—This pattern defines an object that encapsulates how a set of objects interact, preventing explicit references.

- 18. Memento—This pattern allows objects to capture and externalize an object’s internal state, while allowing the object to be restored. This can be very useful in creating rollback states in the event of an unforeseen system error.

- 19. Observer—This useful pattern defines a one-to-many dependency between objects where a state change in one object results in all dependents being notified and updated.

- 20. State—This pattern allows an object to alter its behavior when its internal state changes. This can be useful for rollbacks in the event of system errors.

- 21. Strategy—This pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it. This can be used to improve system fault tolerance when incorporated into an “N-version programming” or “multiversion” scheme where correctness is evaluated by majority vote on a set of independently implemented program versions.

- 22. Template method—This pattern, which is familiar to those who have taken a data structures course, defines the skeleton of an algorithm in an operation, deferring some steps to subclasses.

- 23. Visitor—This pattern is used to represent an operation to be performed on the elements of an object structure without changing the classes of the elements on which it operates.

I refer the reader to the original Gang of Four book (Gamma et al., 1995) for more detail on these twenty-three patterns. The reader can find many online examples of implementations of these examples in a variety of places. Of course, a 1995 book as important as this one has spawned many research efforts. There are at least forty-eight patterns described in the literature, far too many to discuss here.

It is important to note that the original twenty-three design patterns were given in C++, a language that is not as object-oriented as Java, Objective C, Swift, Ruby, and the like. Hence, some of the aforementioned patterns that were intended to solve issues specific to C++ may not apply to other, later object-oriented programming languages.

We note explicitly that is not necessary to have the entire software system under consideration match one of the aforementioned patterns. It is perfectly reasonable to have different portions of the same software system match several different patterns. This will be the case when we discuss our large software engineering example later in this chapter.

Separation of a software system into several subsystems is common during software design. Indeed, some sort of stepwise refinement of designs is essential for an efficient software design process. Decomposition of system designs will be a recurring theme during this chapter. For now, we will ignore system decomposition and concentrate on software patterns.

Let us consider how these patterns can be used as part of a design process. Suppose that we recognize that a particular pattern is applicable to a software system that we are to design. Where do we go from there?

The first step is to see if we can make our work simpler. Specifically, we should search through any software available to see if, in fact, we do already have a full or partial solution to our problem. This situation is an example of software reuse, which is the most efficient way to produce software. If the preexisting software solves the problem exactly, then we are done. The needed modifications should be compared with the estimated cost of entirely new software to see if we should attempt to reuse a partial match. We will illustrate the application of software reuse to our continuing discussion of our major software engineering example in Section 4.20 of this chapter.

## 4.3 INTRODUCTION TO SOFTWARE DESIGN REPRESENTATIONS

Any notations, techniques, or tools that can help to understand systems or describe them should receive serious consideration from the person modeling the system. We will focus our attention in this section on techniques for modeling and will briefly discuss design notations.

Suppose that we cannot find any existing software that either solves our problem directly, or is a candidate solution after it is modified. In this case, we are forced to design new software to solve the problem. How do we do this?

There are several ways to describe a software system:

- The software can be described by the flow of control through the system.
- The software can be described by the flow of data through the system.
- The software can be described by the actions performed by the system.
- The software can be described by the objects that are acted on by the system.

Each of these system descriptions, in turn, leads us to one or more design representations that have been found to be useful for describing and understanding these types of systems.

The first type of description of a software system leads us to the concept of a flow graph or flowchart. The earliest popular graphical design representations were called “flowcharts,” which were control-flow oriented. The term control flow is a method of describing a system by means of the major blocks of code that control its operation. In the 1950s and 1960s, a flowchart was generally drawn by hand using a graphical notation in which control of the program was represented as edges in a directed graph that described the program. Plastic templates were used for consistency of notation.

The nodes of a control flow graph are boxes whose shape and orientation provided additional information about the program. For example, a rectangular box with sides either horizontal or vertical means that a computational process occurs at this step in the program. A diamond-shaped box, with its sides at a 45-degree angle with respect to the horizontal direction, is known as a “decision box.” A decision box represents a branch in the
