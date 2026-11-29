Net, its possible execution tables indicate how its engine will operate. (See Table 6.6 for a short execution table for the Windshield Wiper problem.)

An EDPN engine needs a definition of all of the input events, output events, places, and the input and output functions relating these to transitions, and an initial marking, similar to the use case in Table 6.6. Then the engine (and the user) proceeds as follows:

+   1. The engine determines a list of all enabled transitions.
+   2.1. If no transition is enabled, the net is either at a point of event quiescence or it is deadlocked.
+   2.2. If an input event can break event quiescence, the user causes (symbolically) an input event to occur. If more than one input event can end event quiescence, the user chooses which event to cause.
+   2.3. If the EDPN is deadlocked, the engine ends its execution.
+   3.1. If only one transition is enabled, it is automatically fired, and a new marking is generated.
+   3.2. If more than one transition is enabled, the user must select one to fire, and then a new marking is generated. (Note that the user resolves any Petri net conflict.)
+   3.3. If transition firing causes an output event, that event is marked until the next execution step.
+   4. The engine returns to step 1 and repeats until either the user stops or the net is deadlocked.

There are seven levels of Event-Driven Petri Net execution; they correspond exactly to execution levels for ordinary Petri nets and for Statecharts.

+   Level 1 (Interactive): The user provides an initial marking, and then directs transition firing, as described above.
+   Level 2 (Burst mode): If there is a chain of steps in which only one transition is enabled, the whole chain is fired.
+   Level 3 (Predetermined): An input script marks places and directs execution.
+   Level 4 (Batch mode): A set of predetermined scripts is executed.
+   Level 5 (Probabilistic): Similar to the interactive mode, only conflicts are resolved using transition firing probabilities (e.g., at step 2.3).
+   Level 6 (Traffic mix): A demographic set of batch scripts, executed in random order.
+   Level 7 (Exhaustive): For a system with no loops, execute all possible “threads.” Exhaustive execution is more sensibly done with respect to the reachability tree of a Petri net. If a system has loops, the use of condensation graphs can produce a loop-free version. This is computationally intense, as a given initial marking may generate many possible threads, and the process should be repeated for many initial markings.