
![](img/0096fa764a08ff27c5cf778d518ab893_105_0.png)

Definition: When an enabled Petri net transition fires, one token is removed from each of its input places, and one token is added to each of its output places.

In Figure 5.3, transition t2 is enabled in the left net, and it has been fired in the right net. The marking set for the net in Figure 5.3 contains two tuples, the first shows the net when t2 is enabled, and the second shows the net after t2 has fired.

```
M = [<1, 1, 1, 2, 0>, <1, 1, 0, 3, 0>]
```

Tokens may be created or destroyed by transition firings. Under special conditions, the total number of tokens in a net never changes; such nets are called conservative. We usually will not worry about token conservation. Markings let us execute Petri nets in much the same way that we execute finite state machines. (In fact, finite state machines are a special case of Petri nets.) Some formulations of Petri nets associate a weight with each input edge to a transition. The weight, a natural number, signifies the number of tokens that must be in the input place in order for that place to contribute to enabling. Similarly, there can be a weight on an output edge that signifies how many tokens are placed in an output place when the transition fires. We will not make use of these extensions.

![](img/0096fa764a08ff27c5cf778d518ab893_105_1.png)

## 5.1.2 Conventions

Convention 1: Regardless of how many transitions are enabled, only one transition at a time can be fired.

Many authors assert that Petri nets are the correct representation of concurrency, but as simultaneous transition firing is not allowed, there can be no true concurrency. Consider the difference between an unmarked Petri net and any of its marking sequences. This distinction is isomorphic to the distinction between the intension of a database model, and the many possible extensions that result from different population sequences. Parallel paths in an unmarked Petri net show potential concurrency, but the single transition firing restriction precludes concurrent execution. As an unmarked Petri net can have many possible marking sequences, these represent possible executions, but still not concurrent executions.

Convention 2: Places may be inputs to more than one transition; symmetrically, places may be outputs of more than one transition.

This multiplicity is much of what makes Petri nets so useful (and more powerful than finite state machines).

Convention 3: Transitions must have at least one input place and at least one output place; they may have more than one input place, and more than one output place.

Some formulations show transitions with no input places. Apparently, these transitions are always enabled. A transition with no output places is curious—what happens if it is fired? How could we ever know that such a transition has been fired?

## 5.1.3 Nongraphical Representations

### 5.1.3.1 Textual Representation

Figure 5.2 can also be represented in a template, as shown below.

```
Transition <transition Id> <transition name>
has input places (repeat for each input place):
<place 1> <place name> with marking <number of tokens>
and has output places (repeat for each output place):
<place 1> <place name> with marking <number of tokens>
```

Here is the template completed for Figure 5.2:

```
Transition <t1> <(not given)>
has input places (repeat for each input place):
  <p1> <(not given)> with marking <1>
  <p5> <(not given)> with marking <0>
and has output places (repeat for each output place):
  <p3> <(not given)> with marking <0>
```

```
Transition <t2> <(not given)>
has input places (repeat for each input place):
  <p3> <(not given)> with marking <0>
and has output places (repeat for each output place):
  <p4> <(not given)> with marking <2>
```

```
Transition <t3> <(not given)>
has input places (repeat for each input place):
  <p5> <(not given)> with marking <0>
  <p2> <(not given)> with marking <1>
and has output places (repeat for each output place):
  <p4> <(not given)> with marking <2>
```

### 5.1.3.2 Database Representation

The biggest problem with Petri nets is that the graphical version does not scale up well. This is/can be mitigated by using a database with relations for the information in a Petri net, and then developing sets of useful queries. An Entity-relationship (E/R) model of such a database is given in Figure 5.4. The database possibility completely resolves the scale-up problem but the resolution is at the expense of visual clarity. Closely related to this, most users find that they use a key (or legend) to give short names to Petri net places and transitions, thereby improving communication.

![](img/0096fa764a08ff27c5cf778d518ab893_107_0.png)

Figure 5.4 E/R model of a Petri net database.

The entities and relations for the Petri net in Figure 5.3 (in table form) are

| Place | Name | Tokens |
|---|---|---|
| p1 | (not given) | 1 |
| p2 | (not given) | 1 |
| p3 | (not given) | 0 |
| p4 | (not given) | 2 |
| p5 | (not given) | 0 |

| Transition | Name | Enabled? |
|---|---|---|
| t1 | (not given) | No |
| t2 | (not given) | No |
| t3 | (not given) | No |

| Transition | Place |
|---|---|
| t1 | p1 |
| t1 | p5 |
| t2 | p3 |
| t3 | p2 |

| Transition | Place |
|---|---|
| t1 | p3 |
| t2 | p4 |
| t3 | p4 |

The information in this populated E/R model is both necessary and sufficient to recreate a Petri net equivalent (with the exception of spatial placement) to that in Figure 5.2. It seems excessive for this simple example, but this resolves the scale-up problem of larger Petri nets.

## 5.2 Technique

Because Petri nets are less well understood than finite state machines, we will look extensively at questions of technique. For starters, here are some general hints:

- 1. Use transitions to represent actions that have inputs and outputs.
- 2. Use places to represent any of the following:
  - Data
  - Pre- and postconditions
  - States
  - Messages
  - Events
- 3. Use the input relationship to represent prerequisites and inputs.
- 4. Use the output relationship to represent consequences and outputs.
- 5. Use markings to represent “states” of a net, memory, or counters.
- 6. Tasks can be considered to be individual transitions or subnets.
- 7. Subsets of input places to a transition can be used to define a context for an input event.
- 8. Use Petri nets to focus on complex portions of the system under test (SUT).
- 9. Use marking sequences to generate test scenarios.

In the following subsections, we look at Petri net formulations of 14 of the 19 modeling issues identified in [Jorgensen 2009]. We could refer to these as "Petri patterns," along the lines of design patterns. They are listed here by categories. The ESML prompts are from the Extended Systems Modeling Language [Bruyn 1988]. They are also present in the early versions of the StateMate product for Statecharts. The event-related issues are not well represented by ordinary Petri nets, but they will be represented by Event-Driven Petri Nets in Chapter 6.

- Structured programming constructs
  - Sequence
  - Selection
  - Repetition
- ESML prompts
  - Enable
  - Disable
  - Activate
  - Trigger
  - Suspend
  - Resume
  - Pause
- Task interaction (Petri net primitives)
  - Conflict
  - Priority
  - Mutual exclusion
  - Synchronization (start, stop)
- Events
  - Context-sensitive input events
  - Multiple cause output events
  - Asynchronous events
  - Event quiescence

### 5.2.1 Sequence, Selection, and Repetition

Sequence and repetition are easily shown in a Petri net; see for example Figure 5.5. Transitions s1 and s2 are in sequence, and they are also in a loop. Selection is not as simple. Basically, there are two choices, as shown in Figure 5.6.

In the left Petri net, the actual selection is made by which place is marked, p1 or p2 (they are in an exclusive-or relation). The transitions s1 and s2 perform a simple
