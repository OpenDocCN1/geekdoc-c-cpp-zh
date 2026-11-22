+   (3) The dispatch() member function dispatches one event to the state machine.

+   (4) The isIn() member function tests whether the HSM is "in" a given state. Note that if an HSM is in a substate, it recursively also "is in" all the superstates. The isIn() function returns 1 (TRUE) if the HSM "is in" a given state (in the hierarchical sense). Otherwise the function returns 0 (FALSE).

+   (5) The constructor is protected to prevent direct instantiation of QHsm class, as it is abstract. The constructor initializes the state variable to the initial-pseudostate function that defines the initial transition. Note that the initial transition is not actually executed at this point.

+   (6) The top() static member function is the hierarchical state handler for the top state. The top state is in UML the ultimate root of the state hierarchy. The top state handler "handles" every event by silently ignoring it, which is the default policy in the UML (see also Section 4.5.3).

> NOTE
> 
> The application-level state-handler functions that don't explicitly nest in any other state return the QHsm::top pointer to the event processor. It is crucial in this design that QHsm::top() is a static member, because static member functions can be referenced by the simple pointers-to-functions, whereas regular member functions would require pointers to member functions (also see the sidebar "Pointers to Member Functions in C++").

# 4.5.3 The Top State and the Initial Pseudostate

Every HSM has the (typically implicit) top state, which surrounds all the other elements of the entire state machine, as depicted in Figure 4.2.

![](bbox=[0.12, 0.75, 0.88, 0.88])

Figure 4.2: The top state and the initial pseudostate.