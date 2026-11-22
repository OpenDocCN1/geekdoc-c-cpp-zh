# FIGURE 12.16 The STD for a floor button [Kampen 1987]. (© 1987 IEEE)

![](bbox=[0.203, 0.14, 0.585, 0.195])

FBP (d, f): Floor Button (d, f) Pressed
EHAH (1 . . n, f): Elevator 1 or ... or n Has Arrived at Floor f (12.9)

Note the use of 1 . . n to denote disjunction. Throughout this section an expression such as P (a, 1 . . n, b) denotes
P (a, 1, b) or P (a, 2, b) or ... or P (a, n, b) (12.10)

To define the state transition rules connecting these events and states, a predicate again is needed. In this case, it is S (d, e, f), which is defined as follows:
S (d, e, f): Elevator e is visiting floor f and the direction in which it is about to move is either up (d = U), down (d = D), or no requests are pending (d = N) (12.11)

This predicate actually is a state. In fact, the formalism allows both events and states to be treated as predicates.

Using S (d, e, f), the formal transition rules are
FBOFF (d, f) and FBP (d, f) and not S (d, 1 . . n, f) => FBON (d, f)
FBON (d, f) and EHAH (1 . . n, f) and S (d, 1 . . n, f) => FBOFF (d, f), d = U or D (12.12)

That is, if the floor button at floor f for motion in direction d is off and the button is pushed and none of the elevators currently is visiting floor f about to move in direction d, then the floor button is turned on. Conversely, if the button is on and at least one elevator has arrived at floor f and the elevator is about to move in direction d, then the button is turned off. The notation 1 . . n in S (d, 1 . . n, f) and EHAH (1 . . n, f) was defined in definition (12.10). The predicate V (e, f) of definition (12.5) can be defined in terms of S (d, e, f) as follows:
V (e, f) = S (U, e, f) or S (D, e, f) or S (N, e, f) (12.13)

The states of the elevator button and floor button were straightforward to define. Turning to the elevators, complications arise. The state of an elevator essentially consists of a number of component substates. Kampen [1987] identifies several, such as the elevator slowing and stopping, the door opening, the door open with a timer running, or the door closing after a timeout. He makes the reasonable assumption that the elevator controller (the mechanism that directs the motion of the elevator) initiates a state such as S (d, e, f) and that the controller then moves the elevator