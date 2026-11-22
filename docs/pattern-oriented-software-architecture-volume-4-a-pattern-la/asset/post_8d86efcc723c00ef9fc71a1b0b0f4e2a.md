
Pass the declarative component configuration to the runtime environment during component deployment. The runtime environment can use the specifications in the declarative component configuration to configure itself so that each component can be managed accordingly.

♦♦♦

A DECLARATIVE COMPONENT CONFIGURATION tells an application's runtime environment how to manage the components it hosts, so the run-time environment can thus respond to the individual environmental requirements of each component. This pattern supports flexibility because components can shape the environment in which they are located, rather than being forced to use a single 'one-size-fits-all' environment, or have application developers handcraft the environment for each component. Keeping the Declarative Component Configuration separate from the component interface and implementation simplifies changing the specification of component system resources and service requirements without modifying the components themselves.

A Declarative Component Configuration often includes the component's name, its resource requirements, dependencies to other component interfaces, the security and transaction support it needs, its threading model, and various quality of service parameters [VSW02]. Typically it is provided in form of configuration scripts, for example as XML files [OMG02] [MaHa99] [Ram02].

## 19 Modal Behavior

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_498_0.png)

Display for a pedestrian crossing in Bristol © Kelvin Henney

Some objects in a system are inherently state-driven: entire methods, or significant portions of them, behave differently depending on their current state. Such object lifecycles are often best implemented in terms of state machines, which allow explicit modeling of—and control over—their modal behavior. This chapter presents three patterns that support the implementation of state machines, considering trade-offs such as solution complexity, performance, memory usage, and internal versus external control of state change.

There are many ways to implement state-driven lifecycles for an object. Sometimes simple flags and conditional statements within the object's method control flow are enough. Sometimes, however, many or all of an object's methods can behave entirely differently in different object states. Such a lifecycle is often modeled as a state machine, but in implementation a developer faces many choices, and some design paths lead to unnecessarily complex implementations. The following issues influence the choice and shape of the solution:

- Minimizing conditionals. Gigantic switch statements and long if-else-if cascades are often inappropriate for capturing stateful lifecycle behavior because of the accidental complexity they introduce. Anything more than a few conditional cases becomes hard to manage and results in duplication of the conditional structure across multiple methods. Such repeated control coupling of methods on a particular piece of state scales poorly.

- Inter-mode dependencies. In some objects states are completely independent of one another: methods do not operate on common data structures, and transition from one state to another requires little or no transfer of context information between the states. In other objects the situation is the opposite: states share and operate on a whole set of common data and context information. The design of the object's state machine should reflect the interdependencies between its modes. Coupling independent states too tightly reduces their independence, while coupling dependent states too loosely can decrease performance and increase resource-management overhead.

- Mode visibility. In many situations clients do not care about the current state of an object, they just want it to behave appropriately in any state on any method call. Management of states and state changes should ideally be transparent to such clients, and therefore be the responsibility of the object. In other scenarios, it is the object's clients that view its behavior as being state-dependent, and the object itself is the one that should be independent of these state models.

Each of the three patterns in this chapter addresses a specific configuration of the forces outlined above, spawning a solution space for developing objects with strong modal behavior:

The OBJECTS FOR STATES pattern (467) [GoF95] [DyAn98] divides an object in two, separating the mode-dependent behavior of an object from the representation of the normal instance data. The main data-holding object forwards method calls to a mode object, which is an instance from a class hierarchy in which each class represents the behavior in a particular state.

The METHODS FOR STATES pattern (469) [Hen02c] realizes all the behavior of an object as internal methods within a single class, rather than across multiple classes. Groups of method references are used to define the object's behavior in a particular mode.

The COLLECTIONS FOR STATES pattern (471) [Hen99] externalizes the state of an object by associating each state of interest with a separate collection that refers to all objects in that state. State transitions become transfers between collections.

The OBJECTS FOR STATES pattern is commonly known as STATE [GoF95], but is listed here using its synonym for reasons of clarity and similarity. The name OBJECTS FOR STATES emphasizes the solution structure rather than the problem, which is the common reading of STATE. The common naming style emphasizes similarity of intent but difference in structure with both METHODS FOR STATES and COLLECTIONS FOR STATES.

The following considerations influence which of the three patterns is most appropriate when realizing modal behavior:

- Mode visibility. OBJECTS FOR STATES and METHODS FOR STATES implement the state machine within the modal object—the machine is transparent to clients. Clients 'just invoke a method, and the object does the 'right thing' [Hearsay02], dependent on its state. OBJECTS FOR STATES and METHODS FOR STATES are thus most suitable for realizing objects that encapsulate a specific workflow. COLLECTIONS FOR STATES, in contrast, implements the state machine externally to the modal objects within their clients: the objects themselves are unaware of their state. Such a view is not as uncommon as it may appear at a first glance. For example, a garbage collector distinguishes between objects that are referenced by other objects, and thus cannot be deleted, and unreferenced objects, which it can delete. The objects themselves are not aware of these states, as obviously they should not be. Similarly, a mechanism that supports multiple undo/redo distinguishes request objects that are executed and can be undone, and request objects whose actions were undone, but can be redone. Again, the request objects themselves are generally uninterested in the state-dependent view that their clients have of them, so COLLECTIONS FOR STATES is the right implementation choice.

- Mode independence. Sometimes the state machine of an object consists of states that are completely independent of one another, not sharing behavior or data structures. The individual states in such a state machine should therefore be strictly decoupled to avoid accidental structural and logical complexity in the state machine implementation. OBJECTS FOR STATES addresses this requirement by encapsulating each state inside a separate state object. Similarly, COLLECTIONS FOR STATES introduces a separate collection for each state of a state machine. If, on the other hand, many states share behavior and data, encapsulating each state would introduce space and performance overhead due to duplicated code and transfer of shared data between states. METHODS FOR STATES addresses this problem by providing a set of shared methods and data structures from which the behavior of a specific state can be composed.

The following diagram outlines how the three patterns for modal behavior tie into our pattern language for distributed computing.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_501_0.png)
