
In C++, a constructor is called on creation of an object for the sole purpose of initializing it; that is, the constructor describes the 'boot sequence' for an object. Conversely, a destructor is called automatically at the end of an object's life to 'shut it down' in an orderly fashion. The calling of the destructor is deterministic: for stack variables lifetime is tied to the enclosing scope, even if exceptions are thrown.

It is this determinism that allows constructor and destructor to straddle a sequence. A helper object can take advantage of this: executing the pre-sequence action in the constructor and the post-sequence action in the destructor. Where the helper object must make calls on another object, the object and any additional state must be passed to the constructor.

An EXECUTE-AROUND OBJECT addresses both exception safety and control-flow abstraction, which results in less repetitive and less error-prone code. Destructors are called for stack objects as the stack is unwound upon leaving a scope. Stack unwinding occurs as a result of either normal control flow out of the scope, or exceptional flow from a thrown exception. Clean-up actions therefore occur independently of how control flow leaves a sequence of statements.

If the post-sequence action depends on whether or not an exception has been thrown, the std::uncaught_exception function can be used to determine the reason the destructor is being called. The result of std::uncaught_exception is worthless, however, if the stack was already unwinding when the helper object was created.

EXECUTE-AROUND OBJECT relies on two key language features, the combination of which is specific to C++: the deterministic and scope-bound destruction of objects created locally, and the ability to execute code automatically within an object just before its destruction. Other forms of execution wrapping behavior are possible in other languages. For example, in C# the combination of a using block and an object that implements the IDisposable interface comes close to realizing EXECUTE-AROUND OBJECT.

## Template Method *

When implementing an Acceptor-Connector (265), Encapsulated Implementation (313), Whole-Part (317), Master-Slave (321), Page Controller (337), Front Controller (339), Command Processor (343), Half-Sync/Half-Async (359), Leader/Followers (362), Active Object (365), or Thread-Safe Interface (384) arrangement ...

... we often need to express objects that share a common structural and behavioral core, but vary in particular behavioral aspects.

Some objects have a common structural and behavioral core, but differ in specific behavioral aspects. Providing full, separate classes for each behavioral variant, however, can duplicate code and complicate maintenance of the object's invariant core.

Although stable, the common behavioral core may evolve. Whenever it does so, each separate class must be updated—which is not only tedious, but also error-prone, since version skew can result if updates are done inconsistently. Separating the object's invariant core from its variant aspects by delegating to another object would avoid version skew, but is not necessarily self-contained, since it involves creating and managing two separate objects.

Therefore:

Create a superclass for the behavioral variants that provides a template method that expresses the common behavioral core. Within the template method, delegate execution of variant actions to separate hook methods that are overridden by each subclass that implements the variant behavior.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_488_0.png)

###

A TEMPLATE METHOD design allows all object variants to share a single implementation of its structural and behavioral core, which avoids code duplication and maintenance overhead for the object's invariant parts. In addition, the clear separation of a service's variant parts from its invariant parts supports independent modification and evolution of the two aspects. The use of inheritance to separate the two allows variant and invariant parts of the object to share the same data structures directly.

TEMPLATE METHOD can also increase code duplication and maintenance costs, however, if multiple service subclasses share implementations of specific hook methods, and the problems this design is intended to avoid for the object's invariant core are reintroduced at the level of its variant parts. Template Method is a class-level rather than an object-level decision, so there is a strong coupling of variants to the superclass. The fragile base class problem [Szy02] is therefore a potential liability unless the superclass is a strong design center. Template Method is also not appropriate if a component needs to export only interfaces for its plug-in behaviors, because it relies on a partially implemented class.

One way to ensure the invariance of the common behavioral core when implementing Template Method is to make the public template method non-polymorphic. It is also common to implement default behaviors for private hook methods [Pree94]. If the default is more complicated than a do-nothing implementation, however, this can make the design less stable and overriding more subtle, since subclass developers must be more aware of what they are overriding.

## Strategy **

In an ACCEPTOR-CONNECTOR (265), ENCAPSULATED IMPLEMENTATION (313), WHOLE-PART (317), MASTER-SLAVE (321), PAGE CONTROLLER (337), FRONT CONTROLLER (339), COMMAND PROCESSOR (343), HALF-SYNC/HALF-ASYNC (359), LEADER/FOLLOWERS (362), ACTIVE OBJECT (365), STRATEGIZED LOCKING (388), OBJECT MANAGER (492), EVICTOR (515), or ABSTRACT FACTORY (525) arrangement ...

... we often need to realize objects that share a common structural and behavioral core, but vary in multiple behavioral aspects.

Some objects need to implement behavior across one or more methods that differ on a case-by-case basis. To identify the case with a flag, so that distinct behavior can be implemented by explicit selection, is however a brittle and closed solution that scales poorly.

The problems with flag-based approaches are that methods are coupled to the flag, and each flag-dependent method duplicates the same switch selection structure. This approach suffers all the usual problems arising from duplication: adding new cases leads to repetition of case structure, or worse, the change is made incorrectly. Such methods are typically long and get longer with time. Not only does this approach scale poorly, it is also a closed solution that requires modification of source code every time a new option is added.

Therefore:

Capture the varying behavioral aspects of the object separately from its defining service class in a set of strategy classes. Plug in an appropriate strategy instance, and delegate the execution of the variant behavior to the appropriate strategy within the implementation of the service class.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_490_0.png)

Strategy allows parameterization of the variant part of code that needs to have a stable behavioral core.

In a given STRATEGY design, a service class defines the usage code, such as a common behavioral core, and a separate strategy interface with one or more hook methods expresses the variant aspects. The strategy interface is an EXPLICIT INTERFACE [281] that the implementation of the strategy service class uses to delegate the execution of the variant service behavior to a separate object. Concrete strategy classes implement the strategy interface, to implement the variant behavior for a specific service variant. The clear separation of variant parts from invariant parts supports independent modification and evolution. If a strategy class needs to perform an action that depends on some or all of the state of the service object itself, the service object needs to pass a reference to itself or to a CONTEXT OBJECT [416].

STRATEGY is useful for implementing behavioral extensions to an object's services. The STRATEGY service class interface defines these extension points, and pluggable extensions implement extended behavior as appropriate. For this reason, the STRATEGY pattern is also known as PLUGGABLE BEHAVIOR [Beck97]. If no behavior is needed, a NULL OBJECT [457] offers a simpler and more consistent approach than introducing null checks throughout the code.

There are two basic options for implementing STRATEGY: runtime polymorphism, based on instance methods, and parametric polymorphism, based on generic mechanisms such as templates in C++ or generics in Java. In the runtime approach, strategy classes often implement the strategy interface to implement the behavioral variants. Instances are used to parameterize behavior at runtime. The templated approach, also known as POLICY [Ale01], fixes the parameterization decision at compile time, which reduces object creation and indirection costs, and offers opportunities for compiler inlining. The flexibility trade-off, where available, is in terms of type intrusion, binding time—compile or runtime—and performance. The templated approach should be used if runtime reconfiguration of the context object is unlikely or impossible, for example if strategies take advantage of operating system or hardware properties and APIs, or other system environment aspects.
