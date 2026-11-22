# Strategy **

In an ACCEPTOR-CONNECTOR (265), ENCAPSULATED IMPLEMENTATION (313), WHOLE-PART (317), MASTER-SLAVE (321), PAGE CONTROLLER (337), FRONT CONTROLLER (339), COMMAND PROCESSOR (343), HALF-SYNC/HALF-ASYNC (359), LEADER/FOLLOWERS (362), ACTIVE OBJECT (365), STRATEGIZED LOCKING (388), OBJECT MANAGER (492), EVICTOR (515), or ABSTRACT FACTORY (525) arrangement ...

... we often need to realize objects that share a common structural and behavioral core, but vary in multiple behavioral aspects.

Some objects need to implement behavior across one or more methods that differ on a case-by-case basis. To identify the case with a flag, so that distinct behavior can be implemented by explicit selection, is however a brittle and closed solution that scales poorly.

The problems with flag-based approaches are that methods are coupled to the flag, and each flag-dependent method duplicates the same switch selection structure. This approach suffers all the usual problems arising from duplication: adding new cases leads to repetition of case structure, or worse, the change is made incorrectly. Such methods are typically long and get longer with time. Not only does this approach scale poorly, it is also a closed solution that requires modification of source code every time a new option is added.

Therefore:

Capture the varying behavioral aspects of the object separately from its defining service class in a set of strategy classes. Plug in an appropriate strategy instance, and delegate the execution of the variant behavior to the appropriate strategy within the implementation of the service class.

![](bbox=[0.15, 0.76, 0.9, 0.9])