end up with relatively small building blocks that interact only via contracted interfaces [5, 7, 11].

To keep the code adaptive to change and testable one must manage dependencies effectively. This applies at all levels of the software – from architectural dependencies between subsystems to implementation dependencies between individual methods.

When the dependency structure is incomprehensible, a change in one module can cause a direct side effect in another, seemingly unrelated module. There are established patterns that help you arrange your application in the short term so that it can adapt to changes in the long term. Layering is one of the most common architectural design patterns, and MVC, MVVM, Web API, etc., provide examples of widely used implementations of the layering.

The following design principles also target the proper dependency management:

+   - Coupling is a qualitative measure of how closely the classes in a design class diagram are linked. A simple way to think about coupling is as the number of navigation arrows on the design class diagram. Low coupling is usually better for a system than high coupling. In other words, fewer navigation visibility arrows indicate that a system is easier to understand and maintain.
+   - Cohesion refers to the consistency of the functions within a single class. Cohesion is a qualitative measure of the focus or unity of purpose within a single class. Classes with low cohesion have several negative effects. First, they are hard to maintain. Second, it is hard to reuse such classes. Finally, classes with low cohesion are usually difficult to understand, their functions are intertwined and their logic is complex. High cohesion is the most desirable.
+   - Indirection – is a design principle in which an intermediate class (or component) is placed between two classes (or system components) to decouple but still link them. Inserting an intermediate object allows any variations in one system to be isolated in that intermediate object. Indirection is also very useful for many corporate security systems (for example, firewalls and proxy servers).
+   - Acyclic dependencies principle states that the dependency graph of packages or components should have no cycles. This implies that the dependencies form a directed acyclic graph.

There is a strict relationship between coupling and testability. A class that can't be easily instantiated in a test has some serious coupling problems. If the problem of coupling between components is not

properly addressed in the design, you end up testing components that interact with others, producing something that looks more like an integration test than a unit test. Integration tests are still necessary, but they ideally should run on individual units of code (for example, classes) that already have been thoroughly tested in isolation. Integration tests are not run as often as unit tests because of their slow speed and higher setup costs.

By keeping coupling under control at the design phase we improve testability. Conversely, by pursuing testability, we keep coupling under control and end up with a better design for the software.

Interface-based and event-based approaches are the best practices to deal with dependency problems and provide for creating software that's easier to test. The idea of writing code against interfaces rather than implementations is widely accepted and applied. There is a number of options to accomplish this, for example, dependency injection (DI) and inversion of control (IoC) container [6].

This paper is dedicated to the issues of resolving cyclic/circular dependencies in contemporary software systems. We discuss these issues from the point of view of the event-based approach. It is demonstrated how the C# mechanism based on events and delegates can be used to implement the observer/listener design pattern to resolve cyclic/circular dependencies.

# ## 2 Dependencies and Layering

Layering is an architectural pattern that encourages you to think of software components as horizontal layers of functionality that build on each other to form a whole application. Components are layered, one on top of the other, and the dependency direction must always point downward. That is, the bottom layer of the application has no dependencies, and each layer upward depends on the layer immediately below it. At the top of the stack is the user interface. If the application is a service layer, the top layer will be the API that clients will use to interact with the system.

The primary reason for using layers (and tiers) is the Separation of Concerns (SoC). As an architect, you determine which layer talks to which layer, and you have testing, code inspection, and perhaps check-in policies to enforce these rules. However, even when two layers are expected to collaborate, you don't want them to be tightly coupled. In this regard the dependency inversion principle (DIP) helps a lot.

DIP is the formalization of a top-down approach to defining the behavior of any significant class