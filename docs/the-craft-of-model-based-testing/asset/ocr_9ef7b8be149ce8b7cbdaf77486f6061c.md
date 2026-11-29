how many tokens are placed in an output place when the transition fires. We will not make use of these extensions.

# 5.1.2 Conventions

Convention 1: Regardless of how many transitions are enabled, only one transition at a time can be fired.

Many authors assert that Petri nets are the correct representation of concurrency, but as simultaneous transition firing is not allowed, there can be no true concurrency. Consider the difference between an unmarked Petri net and any of its marking sequences. This distinction is isomorphic to the distinction between the intension of a database model, and the many possible extensions that result from different population sequences. Parallel paths in an unmarked Petri net show potential concurrency, but the single transition firing restriction precludes concurrent execution. As an unmarked Petri net can have many possible marking sequences, these represent possible executions, but still not concurrent executions.

Convention 2: Places may be inputs to more than one transition; symmetrically, places may be outputs of more than one transition.

This multiplicity is much of what makes Petri nets so useful (and more powerful than finite state machines).

Convention 3: Transitions must have at least one input place and at least one output place; they may have more than one input place, and more than one output place.

Some formulations show transitions with no input places. Apparently, these transitions are always enabled. A transition with no output places is curious—what happens if it is fired? How could we ever know that such a transition has been fired?

# 5.1.3 Nongraphical Representations

# 5.1.3.1 Textual Representation

Figure 5.2 can also be represented in a template, as shown below.

```
Transition <transition Id> <transition name>
has input places (repeat for each input place):
<place 1> <place name> with marking <number of tokens>
and has output places (repeat for each output place):
<place 1> <place name> with marking <number of tokens>
```