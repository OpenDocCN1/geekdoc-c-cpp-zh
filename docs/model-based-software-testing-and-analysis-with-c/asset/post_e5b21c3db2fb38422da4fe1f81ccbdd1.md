
**oracle.** The authority which provides the correct result for a *test case*, used to judge whether the test *passed* or failed. A *model program* can act as an oracle.

**pair.** A data record with two elements in order. A set of pairs represents a binary relation. The pair data type in the NModel library is a *value type*.

**parameter generation.** Specifying *domains* and selecting parameter values from those domains during *exploration*. Parameter generation is an aspect of *scenario control*.

**partial order.** A relation where some, but not all, pairs of elements occur in order. Partial orders arise in *concurrent systems* where it is not always possible to know whether an event in one program precedes or follows an event in another. Partial order must be considered in *multiplexing*.

**partially explored.** A state where an unexplored action is *enabled*.

**pass.** Of a test case, to not fail.

**passive state.** A state in which all *enabled actions* are observable.

**passive testing.** A special case of *on-the-fly testing* where all the actions are observable. For example, passive testing could be used to check a log file for *conformance*.

**path coverage.** A measure of how many execution paths have been executed. The number of possible paths is often “infinite,” so full path coverage is rarely feasible. Contrast to *transition coverage*.

**placeholder.** An action argument which matches any value when matching actions during *composition*.

**postman tour.** An algorithm used in *offline testing*, which generates a *test suite* from an *FSM* by traversal. The postman tour produces a test suite that has minimal *transition coverage*. Also called the Chinese postman tour.

**precondition.** Enabling condition.

**predicate.** A Boolean expression or method that has no *side effects*.

**preliminary analysis.** Preparation for writing a *model program*, including selecting the *features* to include, choosing the level of *abstraction*, identifying the *state* and *actions*, and writing some sample *traces*.

**probe.** An action that checks the *state*, usually for purposes of testing. A probe does not change the state; the resulting transition is a *self-loop*.

**product.** The *model program* that results from the *composition* of two or more model programs.

**progress.** Closer approach to a goal, such as an *accepting state*. A program that does not make progress experiences a *liveness failure*.

**protocol.** An agreement about how two or more agents work together. A protocol is defined by rules for forming messages and rules that constrain the ordering of the messages. When modeling a protocol, the messages are actions.

**pruning.** To limit exploration by systematically excluding some transitions. Examples of pruning techniques include state filters, strengthening enabling conditions, state groupings, and stopping rules. Pruning is a way to finitize. Contrast to sampling.

**pure.** A statement or expression that has no side effects. An enabling condition or any other predicate must be pure.

**random.** A simple strategy that randomly selects an enabled action to execute next.

**reachable.** Of a state, that it is visited by some possible run. A reachable state might be visited during exploration. Of an object, that it occurs within a global state variable, or occurs within an instance field of a reachable object. The keys of a field map contain all reachable instances of this class.

**reactive system.** A system that responds to its environment. In a reactive system, some of the actions are observable. Contrast to closed system.

**reference equality.** Where two variables are equal when occupy the same location in memory. In C#, the default equality for objects. Contrast to structural equality.

**restricted model.** A scenario model program created by restricting a contract model program, especially by limiting domains.

**review.** Inspection.

**reward.** A quantity that a strategy seeks to maximize, by choosing the best action in each state.

**run.** A sequence of actions. A run begins in the initial state and should stop in an accepting state; otherwise, it is considered a liveness failure.

**run-time check.** To execute an assertion to check that the program or its environment is behaving as intended.

**safety.** The property that nothing bad will happen: execution will not reach any unsafe states that violate safety requirements. Or, no unsafe scenarios will be executed. Contrast to liveness.

**safety analysis.** Checking safety, by searching for unsafe states or attempting to execute a scenario.

**safety requirement.** Invariant.

**sampling.** To limit exploration by selecting desirable paths to explore, rather than excluding undesirable transitions as with pruning. Sampling is a way to finitize.

**sandbox.** A test harness in which normally observable actions are made controllable, so a normally reactive system can be tested as a closed system.

**scenario.** A collection of related runs (perhaps just one). A scenario can be expressed by a scenario model program.

**scenario control.** Limiting analysis and testing to particular runs of interest.

**self-loop.** A transition where there is no change of state; the current state and next state are the same. So called because of its appearance in a state transition diagram.

**sequence.** An ordered collection of (possibly repeating) elements. In the NModel library, sequence is a compound value.

**set.** An unordered collection of distinct elements. In the NModel library, set is a compound value.

**scenario FSM.** A scenario model program expressed as an FSM.

**scenario model program.** A model program that defines a scenario, usually intended for scenario control. Contrast to contract model program.

**shared action.** An action whose action symbol appears in the action vocabulary of two or more programs. Under composition, model programs synchronize steps for shared actions.

**side effect.** Any effect of evaluating an expression or executing a statement, other than computing a value. Updating variables, allocating storage, or performing input or output are examples of side effects.

**signature.** The name and parameters of a method, or the action symbol and parameters of an action.

**simple name.** In C#, a name not including the namespace. A simple name need not be unique. Contrast to fully qualified name.

**simulation.** A model-based analysis technique, where runs of a model program are observed. Each run of a model program is a simulation of some behavior of the implementation. Simulation can include run-time checks. Sometimes called animation. Compare to exploration.

**slice.** A collection of features.

**sliding window.** A protocol that uses a pool of resources (the “window”) whose contents change (“slide”) as time progresses.

**source program.** In C#, the collection of source code files (perhaps just one) that are compiled to produce an assembly.

**specification.** A description of what a program, component, or system is supposed to do. A specification should be a complete description of behavior that describes everything the system must do, might do, and must not do. A model program can act as a specification. Contrast to design.

**split action.** A pair of actions, the start action and the finish action, associated with the call and return of a single action method that has a return value and/or out or byref parameters. Contrast to atomic action.

**start action.** The first action in a split action, associated with the call of the action method.

**state.** The information stored in a system at one point in time. In a model program, the state is the collection of all state variables and their values.

**state filter.** A predicate that must be satisfied in the next state of a transition for that transition to be included in exploration. State filters are a pruning technique.

**state grouping.** A collection of states that have the same value for a state property. In exploration, a pruning technique can exclude a state that does not provide a new value for one of the properties. In testing, an adaptive strategy can select actions that lead to state groupings that have not yet been visited.

**state-independent.** A method that does not read or update any state. It only reads its parameters and returns a value.

**state property.** A value computed from a state. All states where the property has the same value belong to the same state grouping. Also called an abstraction function or a group label.

**state transition.** Transition.

**state transition diagram.** A picture of the directed graph that represents an FSM, where bubbles represent states, arrows represent transitions, and labels on the arrows represent actions.

**state transition table.** A table that represents an FSM, with one row for each transition (or group of transitions with “don’t care” or “don’t change” values).

**state variable.** A variable in a model program that stores state. In the NModel framework, static variables and instance variables, but not parameters or local variables, are state variables.

**static analysis.** Analysis that checks code without executing it. Contrast to testing.

**static class.** In C#, a class labeled with the static modifier. A static class can only have static variables and static methods.

**step.** The execution of an action.

**stepper.** A test harness used with the NModel framework, which supports lockstep execution.

**stochastic.** An algorithm that combines random and directed aspects. Some strategies and sampling algorithms are stochastic.
