
![](img/9419ba816871e73387125a555808e12e_399_0.png)

The state transition diagram for an elevator button is shown in Figure 12.15. Let EB (e, f) denote the button in elevator e that is pressed to request floor f. EB (e, f) can be in two states, with the button on (illuminated) or off. More precisely, the states are

- EBON (e, f): Elevator Button (e, f) ON (12.3)
- EBOFF (e, f): Elevator Button (e, f) OFF

If the button is on and the elevator has arrived at floor f, then the button is turned off. Conversely, if the button is off and it is pressed, then the button comes on. Two events are involved:

- EBP (e, f): Elevator Button (e, f) Pressed (12.4)
- EHAF (e, f): Elevator e Has Arrived at Floor f

To define the state transition rules connecting these events and states, a predicate V (e, f) is needed.

V (e, f): Elevator e is Visiting (stopped at) floor f (12.5)

Now, the formal transition rules can be stated. If elevator button (e, f) is off (current state) and elevator button (e, f) is pressed (event) and elevator e is not visiting floor f (predicate), then the button is turned on. In the format of transition rule (12.2) this becomes

EBOFF (e, f) and EBP (e, f) and not V (e, f) => EBON (e, f) (12.6)

If the elevator is currently visiting floor f, nothing happens. In Kampen's formalism, events that do not trigger a transition indeed may occur; but if they do, then they are ignored.

Conversely, if the elevator has arrived at floor f and the elevator button is on, then it is turned off. This is expressed as

EBON (e, f) and EHAF (e, f) => EBOFF (e, f) (12.7)

Next, the floor buttons are considered. FD (f, d) denotes the button on floor f that requests an elevator traveling in direction d. The STD for floor button FD (d, f) is shown in Figure 12.16. More precisely, the states are

- FBON (d, f): Floor Button (d, f) ON (12.8)
- FBOFF (d, f): Floor Button (d, f) OFF

If the button is on and an elevator has arrived at floor f and is about to travel in the correct direction, d, then the button is turned off. Conversely, if the button is off and it is pressed, then the button comes on. Again, two events are involved:

FIGURE 12.16 The STD for a floor button [Kampen 1987]. (© 1987 IEEE)

![](img/9419ba816871e73387125a555808e12e_400_0.png)

FBP (d, f): Floor Button (d, f) Pressed
EHAH (1 ... n, f): Elevator 1 or ... or n Has Arrived at Floor f (12.9)

Note the use of 1 ... n to denote disjunction. Throughout this section an expression such as P (a, 1 ... n, b) denotes P (a, 1, b) or P (a, 2, b) or ... or P (a, n, b) (12.10)

To define the state transition rules connecting these events and states, a predicate again is needed. In this case, it is S (d, e, f), which is defined as follows:

S (d, e, f): Elevator e is visiting floor f and the direction in which it is about to move is either up (d = U), down (d = D), or no requests are pending (d = N) (12.11)

This predicate actually is a state. In fact, the formalism allows both events and states to be treated as predicates.

Using S (d, e, f), the formal transition rules are

FBOFF (d, f) and FBP (d, f) and not S (d, 1 ... n, f) => FBON (d, f)
FBON (d, f) and EHAH (1 ... n, f) and S (d, 1 ... n, f) => FBOFF (d, f), d = U or D (12.12)

That is, if the floor button at floor f for motion in direction d is off and the button is pushed and none of the elevators currently is visiting floor f about to move in direction d, then the floor button is turned on. Conversely, if the button is on and at least one elevator has arrived at floor f and the elevator is about to move in direction d, then the button is turned off. The notation 1 ... n in S (d, 1 ... n, f) and EHAH (1 ... n, f) was defined in definition (12.10). The predicate V (e, f) of definition (12.5) can be defined in terms of S (d, e, f) as follows:

V (e, f) = S (U, e, f) or S (D, e, f) or S (N, e, f) (12.13)

The states of the elevator button and floor button were straightforward to define. Turning to the elevators, complications arise. The state of an elevator essentially consists of a number of component substates. Kampen [1987] identifies several, such as the elevator slowing and stopping, the door opening, the door open with a timer running, or the door closing after a timeout. He makes the reasonable assumption that the elevator controller (the mechanism that directs the motion of the elevator) initiates a state such as S (d, e, f) and that the controller then moves the elevator

FIGURE 12.17 The STD for the elevator [Kampen, 1987]. (© 1987 IEEE)

![](img/9419ba816871e73387125a555808e12e_401_0.png)

through the substates. Three elevator states can be defined, one of which, S (d, e, f), was defined in definition (12.11) but is included here for completeness.

- M (d, e, f): Elevator e is Moving in direction d (floor f is next)
- S (d, e, f): Elevator e is Stopped (d-bound) at floor f
- W (e, f): Elevator e is Waiting at floor f (door closed)

These states are shown in Figure 12.17. Note that the three stopped states S (U, e, f), S (N, e, f), and S (D, e, f) have been grouped into one larger state to simplify the diagram and to reduce the overall number of states.

The events that can trigger state transitions are DC (e, f), the closing of the door of elevator e at floor f; ST (e, f), which occurs when the sensor on the elevator is triggered as it arrives floor f and the elevator controller must decide whether to stop the elevator at that floor; and RL, which occurs whenever an elevator button or a floor button is pressed and enters its ON state:

- DC (e, f): Door Closed for elevator e, at floor f
- ST (e, f): Sensor Triggered at elevator e nears floor f
- RL: Request Logged (button pressed)

These events are indicated in Figure 12.17.

Finally, the state transition rules for an elevator can be presented. They can be deduced from Figure 12.17, but in some cases, additional predicates are necessary.

To be more precise, Figure 12.17 is nondeterministic; among other reasons, the predicates are necessary to make the STD deterministic. The interested reader should consult [Kampen, 1987] for the complete set of rules; for the sake of brevity, the only rules presented here are those that declare what happens when the door closes. The elevator moves up, down, or enters a wait state, depending on the current state:

```
S (U, e, f) and DC (e, f) => M (U, e, f + 1)
S (D, e, f) and DC (e, f) => M (D, e, f - 1)
S (N, e, f) and DC (e, f) => W (e, f)
```

The first rules state that, if elevator e is in state S (U, e, f), that is, stopped at floor f about to go up, and the doors close, then the elevator moves up toward the next floor. The second and third rules correspond to the cases of the elevator about to go down or with no requests pending.

The format of these rules reflects the power of finite state machines for specifying complex products. Instead of having to list a complete set of preconditions that have to hold for the product to do something and then having to list all the conditions that hold after the product has done it, the specifications take the simple form

**current state and event and predicate => next state**

This type of specification is easy to write, easy to validate, and easy to convert into a design and into code. In fact, it is straightforward to construct a CASE tool that will translate a finite state machine specification directly into source code. Maintenance is achieved by replay. That is, if new states or events are needed, the specifications are modified and a new version of the product is generated directly from the new specifications.

The FSM approach is more precise than the graphical technique of Gane and Sarson presented in Section 12.3.1, but it is almost as easy to understand. It has a drawback, in that for large systems, the number of (state, event, predicate) triples can grow rapidly. Also, like Gane and Sarson's technique, timing considerations are not handled in Kampen's formalism.

These problems can be solved using statecharts, an extension of FSMs [Harel et al., 1990]. Statecharts are extremely powerful and are supported by a CASE workbench, Rhapsody. The approach has been successfully used for a number of large real-time systems.

Another formal technique that can handle timing issues is Petri nets.

## 12.8 Petri Nets

A major difficulty with specifying concurrent systems is coping with timing. This difficulty can manifest itself in many different ways, such as synchronization problems, race conditions, and deadlock [Silberschatz, Galvin, and Gagne, 2002]. Although timing problems can arise as a consequence of a poor design or a faulty implementation, such designs and implementations often are the consequence of poor specifications. If specifications are not properly drawn up, there is a very real risk that the corresponding design and implementation will be inadequate. One powerful technique for specifying systems with potential timing problems is Petri nets. A further advantage of this technique is that it can be used for the design as well.
