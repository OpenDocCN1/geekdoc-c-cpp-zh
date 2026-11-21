
**finitize.** To write a finite model program that models an “infinite” system, or to limit exploration of an “infinite” model program to produce a finite state machine. Pruning and sampling are ways to finitize exploration.

**formal.** Expressed in a notation that can be analyzed automatically, such as a programming language. Contrast to _informal_.

**frontier.** During exploration, the states which have been reached but whose enabled transitions have not yet been executed.

**functional.** _State-independent._

**FSM.** _Finite state machine._

**FSM model program.** A model program coded in C# as a sequence _terms_ that represent the transitions of an _FSM_.

**FSM text file.** A model program coded in a text file as a _term_ that represents an _FSM_.

**fully qualified name.** In C#, the namespace name prefixed to the _simple name_. The fully qualified name should be unique.

**GAC.** _Global Assembly Cache._

**generic failure.** A failure that does not require an _oracle_ to detect, such as a crash (unhandled exception), a memory leak, or a _deadlock_.

**Global Assembly Cache (GAC).** In .NET, a special directory where assemblies for installed software are stored. Assemblies may also be located elsewhere.

**graph.** A data structure consisting of _nodes_ connected by _links_. An _FSM_ can be represented by a directed graph.

**group label.** _State property._

**grouping.** _State grouping._

**guard.** _Enabling condition._

**guarded update program.** A program that consists of guarded update rules. Our model programs are guarded update programs.

**guarded update rule.** An action along with its _enabling condition_.

**helper method.** A method in a _model program_ that is not an _action method_.

**hidden state.** State in the _implementation_ that is not represented in the _model program_.

**immutable.** A data type whose values cannot be changed. Operations on immutable values must construct a new value of the type. In C#, the string type is immutable. The data types defined in the NModel library are immutable.

**implementation.** The program, system, or component that is described by a _specification_ or a _model program_.

**implementation under test (IUT).** The implementation that is the subject of testing, that is executed during test runs.

**indexer.** In C#, a construct that accesses a data structure using indices, as if it were an array. The NModel library provides access to the arguments of an action term through an indexer.

**“infinite.”** Perhaps not mathematically infinite, but too large to store each element, or to consider each element one by one. Exhaustive analysis of an “infinite” program is not feasible; the analysis must be finitized.

**infinitely branching.** A model program where an “infinite” number of transitions are enabled in some states, because actions have “infinite” domains. An infinitely branching model program is not explorable, but can be made explorable by appropriate parameter generation.

**informal.** Expressed in a notation that cannot be analyzed automatically, such as natural language or hand-drawn diagrams. Contrast to formal.

**initial state.** The state where a run begins. It is necessary to identify the initial state of an FSM.

**inspection.** An assurance method where people examine documents or code, checking for errors. Informal documents can be inspected.

**interesting.** A state that is partially explored or that has a path leading to a partially explored state. A strategy might give priority to actions that lead to interesting states.

**internal action.** An action in a model program that has no corresponding action in the implementation and is not executed by the stepper. Internal actions are typically used to select among test cases in a test suite.

**intersection.** A set that contains the elements shared by two sets. Or, the operation on two sets that returns their intersection. In composition, the allowed traces of the product belong to the intersection of the traces of the loop extensions of the individual model programs.

**invariant.** A predicate that is supposed to be true in every state that is reachable. Invariants express safety requirements.

**invocation.** A method call, including the method name and all of its arguments. Or, the execution of that method call. The invocation of an action method is an action.

**isomorphic states.** States where there exists a substitution of abstract values that makes them equal. Isomorphic means “same shape”. For example, states are isomorphic if they store data structures which have the same shape and store the same values, except for object IDs. Excluding isomorphic states can greatly reduce the number of states that must be considered during exploration.

**IUT.** Implementation Under Test.

**lazy.** An algorithm that does not compute an element until it is needed. The exploration algorithm discussed in this book is lazy.

**learn.** What an adaptive strategy is said to do.

**level of abstraction.** The amount of detail from the implementation that is represented in the model program. A lower level of abstraction represents more detail; a higher level represents less.

**level of integration.** A qualitative measure of the number of program units assembled for testing or other project activities, ranging from the unit level (just one, or a few, units) up to the system level (all units).

**library.** A component that provides an API that can be used by applications or other libraries. In .NET, a library is an assembly without a main method and usually has the file type .dll.

**library model program.** A library created by compiling a model program coded in C# with state variables, action methods, and enabling conditions.

**link.** A connection between two nodes in a graph. Also called edge or arc. In an FSM, the links represent transitions.

**livelock.** A liveness failure where execution continues endlessly, never reaching an accepting state.

**liveness.** The property that something good will happen: execution will reach an accepting state and will avoid dead states, deadlock, and livelock. Or, a given scenario will be executed. Contrast to safety.

**liveness analysis.** Checking liveness, by searching for dead states or attempting to execute a given scenario.

**lockstep execution.** In model-based testing, simultaneous execution of the actions of the model program and the implementation. Lockstep execution is supported by a test harness called a stepper.

**loop extension.** In composition, the model program formed by adding actions that are self-loops for each of the actions in the other model programs that are not shared actions.

**map.** A collection that associates unique keys with values. In the NModel library, map is a compound value.

**match.** Determining which actions in separate model programs will be combined in composition. Matching considers both action symbols and argument values.

**memoryless.** A strategy that does not remember the history of previous action selections. Contrast to adaptive.

**model checking.** An analysis technique similar to exploration that usually checks a property expressed as a formula in temporal logic.

**model program.** A program that describes the behavior of another program, system, or component called the implementation. A model program can act as a specification or a design. We distinguish contract model programs from scenario model programs.

**model-based analysis.** Using a model program to debug and improve specifications and designs. Simulation, exploration, and composition are model-based analysis techniques. They can be used for safety analysis or liveness analysis.

**model-based testing.** Using a model program to generate test cases or act as an oracle. Model-based testing includes both offline testing and on-the-fly testing.

**multiplexing.** A technique that produces a single sequence of events generated by multiple agents in a concurrent system. Multiplexing must consider partial order.

**multiplicity.** The number of times an element appears in a collection, particularly a bag.

**multiset.** Bag.

**namespace.** In C#, a name applied to a group of type declarations. The namespace identifies the group and is prefixed to the simple names within the group to form fully qualified names.

**next state.** The state after a transition. Also called the target state or end state.

**node.** One of the elements in a graph that are connected by links. In an FSM, the nodes represent states.

**nondeterminism.** Unpredictability. Nondeterminism occurs where there is more than one alternative, and it is not possible to predict which alternative will be taken.

**object-oriented modeling.** Using instance variables as state variables.

**observer.** In a model program, a probe. In an asynchronous stepper, a callback function that enters observable actions into an observation queue.

**observable action.** An action that cannot be invoked by a test harness; it can only be awaited and observed. A system that has observable actions is a reactive system. Contrast to controllable action.

**observation queue.** A queue of observable actions that are observed during a test run that is managed by an asynchronous stepper.

**offline testing.** Testing where test suites are generated before running the tests. Contrast to on-the-fly testing.

**on-the-fly testing.** Testing where each test case is generated while the test run executes. Contrast to offline testing.

**online testing.** On-the-fly testing.
