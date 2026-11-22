specific intermediate states of long-duration actions, so that specific storage classes in the COMPOSITE (319) hierarchy can call them back when these events occur. If necessary, information about the current computational state of the warehouse topology is passed along with the callback.

![](bbox=[0.15, 0.22, 0.9, 0.58])

As a result of providing a framework for pluggable INTERCEPTORS, the core design of the warehouse topology domain object is opened to customer- and system-specific extensions to its existing functionality, while still remaining lean and stable, and therefore closed to uncontrolled changes.

Out-of-band control flow extensions can also be supported via a DECORATOR (449) design that wraps existing classes to provide additional functionality or behavior. However, decorators only allow new methods to be added to a class, or preprocessing and post-processing actions to existing methods, but not additional control flow within a given method. We therefore preferred interceptors over decorators in the design of the warehouse topology domain object.