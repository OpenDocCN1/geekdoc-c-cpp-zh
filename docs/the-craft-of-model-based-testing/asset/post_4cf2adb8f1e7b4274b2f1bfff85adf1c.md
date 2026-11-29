
| EventInput | | EventOutput | | DataInput | | DataOutput | |
|---|---|---|---|---|---|---|---|
| Event | Transition | Event | Transition | Place | Transition | Place | Transition |
| p1 | s1 | p3 | s1 | d1 | s1 | d1 | s4 |
| p1 | s2 | p4 | s2 | d2 | s2 | d2 | s1 |
| p2 | s3 | p3 | s3 | d2 | s4 | d2 | s3 |
| p2 | s4 | | | d3 | s3 | d3 | s2 |

## 6.2 Technique

Here are some general hints for using Event-Driven Petri Nets:

- 1. Use transitions to represent actions
- 2. Use places to represent any of the following:
  - Data
  - Pre- and postconditions
  - States
  - Messages
- 3. Use events to represent
  - Port input events (including passage of time)
  - Port output events
- 4. Use the Input relationship to represent prerequisites and inputs to actions.
- 5. Use the Output relationship to represent consequences and outputs of actions.
- 6. Use markings to represent "states" of a net, memory, or counters.
- 7. Tasks can be considered to be individual transitions or subnets.
- 8. Subsets of input data places to a transition can be used to define a context.

Since ordinary Petri nets are a special case of Event-Driven Petri Nets, many of the behavioral issues described in Chapter 5 are identical in the Event-Driven Petri Net form. The following issues therefore need no special description (see Chapter 5 for complete definitions):

- Sequence, selection, and repetition
- Enable, disable, and activate
- Trigger
- Suspend, resume, and pause
- Conflict and priority
- Mutual exclusion
- Synchronization

The remaining behavioral primitives (patterns), Context-Sensitive Input events, Multiple Cause Output Events, and Event Quiescence, are discussed here.

### 6.2.1 Context-Sensitive Input Events

The event (e) in Figure 6.4 is a context-sensitive input event to transitions s1 and s2. Notice that s1 and s2 are in Petri net conflict with respect to event (e). Whichever context (place) is marked determines the “meaning” of (e). In good practice, the contexts of context-sensitive input events should be mutually exclusive. Similarly, the event (o) is an output event that occurs for multiple causes.

### 6.2.2 Multiple-Cause Output Events

The output event in Figure 6.4 can be caused either by s3 or by s4. With no history, once event o occurs, its cause is not known. This characterizes many field trouble reports where an unexpected output occurs, and its normal cause is not the reason.

### 6.2.3 Event Quiescence

Transitions s1 and s2 in Figure 6.5 are disabled until event (e) occurs. If (e) never occurs, this would be deadlock. This is the event quiescence of event-driven systems, where nothing happens until an event occurs.

### 6.2.4 Event-Driven Petri Net Engines

Because Event-Driven Petri Nets are an extension of ordinary Petri nets, there are only a few differences between their respective engines. Given an Event-Driven Petri Net, its possible execution tables indicate how its engine will operate. (See Table 6.6 for a short execution table for the Windshield Wiper problem.)

![](img/0096fa764a08ff27c5cf778d518ab893_146_0.png)

Figure 6.4 Context-sensitive input events and multiple-context output events.

![](img/0096fa764a08ff27c5cf778d518ab893_146_1.png)

Figure 6.5 Event quiescence.

An EDPN engine needs a definition of all of the input events, output events, places, and the input and output functions relating these to transitions, and an initial marking, similar to the use case in Table 6.6. Then the engine (and the user) proceeds as follows:

- 1. The engine determines a list of all enabled transitions.
- 2.1. If no transition is enabled, the net is either at a point of event quiescence or it is deadlocked.
- 2.2. If an input event can break event quiescence, the user causes (symbolically) an input event to occur. If more than one input event can end event quiescence, the user chooses which event to cause.
- 2.3. If the EDPN is deadlocked, the engine ends its execution.
- 3.1. If only one transition is enabled, it is automatically fired, and a new marking is generated.
- 3.2. If more than one transition is enabled, the user must select one to fire, and then a new marking is generated. (Note that the user resolves any Petri net conflict.)
- 3.3. If transition firing causes an output event, that event is marked until the next execution step.
- 4. The engine returns to step 1 and repeats until either the user stops or the net is deadlocked.

There are seven levels of Event-Driven Petri Net execution; they correspond exactly to execution levels for ordinary Petri nets and for Statecharts.

- Level 1 (Interactive): The user provides an initial marking, and then directs transition firing, as described above.
- Level 2 (Burst mode): If there is a chain of steps in which only one transition is enabled, the whole chain is fired.
- Level 3 (Predetermined): An input script marks places and directs execution.
- Level 4 (Batch mode): A set of predetermined scripts is executed.
- Level 5 (Probabilistic): Similar to the interactive mode, only conflicts are resolved using transition firing probabilities (e.g., at step 2.3).
- Level 6 (Traffic mix): A demographic set of batch scripts, executed in random order.
- Level 7 (Exhaustive): For a system with no loops, execute all possible “threads.” Exhaustive execution is more sensibly done with respect to the reachability tree of a Petri net. If a system has loops, the use of condensation graphs can produce a loop-free version. This is computationally intense, as a given initial marking may generate many possible threads, and the process should be repeated for many initial markings.

### 6.2.5 Deriving Test Cases from an Event-Driven Petri Net

Just as Petri nets inherit the advantages of finite state machines, Event-Driven Petri Nets inherit all the advantages of ordinary Petri nets. The big difference, indeed the motivating factor, is that EDPNs deal explicitly with events, and offer the following additional advantages:

- Events are explicitly modeled.
- Context-sensitive input events are easily identified.
- As with flowcharts, finite state machines, and ordinary Petri nets, paths are candidate test cases.

Limitations persist in Event-Driven Petri Nets:

- The convention for unmarking a continuous output event is awkward, but manageable.
- There is no graphical difference between discrete and continuous events.
- EDPNs are clearly overkill for computational applications such as the Insurance Premium problem.

## 6.3 Examples

### 6.3.1 Railroad Crossing Gate Controller

Here we revisit the finite state machine model of the Railroad Crossing Gate Controller from Chapter 4 as an EDPN. The EDPN for the full Railroad Crossing Gate Controller is shown in Figure 6.6. All four port events are discrete events.

| Port Input Events | Port Output Events | Places |
|---|---|---|
| p1. train arrival | p3. lower crossing gate | d1. no trains in the crossing |
| p2. train departure | p4. raise crossing gate | d2. 1 train in the crossing |
| | | d3. 2 trains in the crossing |
| | | d4. 3 trains in the crossing |

The use case in Table 6.5 also serves as both an abstract test case and a “concrete” test case because there are no values needed to change from the abstract version to a concrete version. This is common for systems that are solely event-driven.

![](img/0096fa764a08ff27c5cf778d518ab893_149_0.png)

Figure 6.6 Railroad Crossing Gate Controller EDPN.

Table 6.5 Use Case for a Long Path in Figure 6.6

| Use Case Name: | Long Path in the Railroad Crossing Gate Controller |
|---|---|
| Use Case ID: | WWUC-1 |
| Description: | Operator moves through a typical sequence of lever and dial events. (w.p.m. is wiper strokes per minute) |
| Pre-conditions: | 1. d1. No trains in the crossing; (gate is raised) |
| Event Sequence: | |
| Input Event | System Response |
| 1. p1. Train arrival | 2. p3. Lower crossing gate |
| 3. p1. Train arrival | 4. (No output event occurs) |
| 5. p1. Train arrival | 6. (No output event occurs) |
| 7. p2. Train departure | 8. (No output event occurs) |
| 9. p2. Train departure | 10. (No output event occurs) |
| 11. p2. Train departure | 12. p4. Raise crossing gate |
| Postconditions: | 1. d1. No trains in the crossing; (gate is raised) |
