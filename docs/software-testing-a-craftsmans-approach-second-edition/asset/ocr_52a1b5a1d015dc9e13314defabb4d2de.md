![](bbox=[0.306, 0.07, 0.73, 0.25])

# Figure 4.12 Initial states in a StateChart.

other states, the same indication is used to show the lower level initial state. In Figure 4.12, state A is the initial state; and when it is entered, state B is also entered at the lower level. When a state is entered, we can think of it as active in a way analogous to a marked place in a Petri net. (The StateChart tool used colors to show which states are active, and this is equivalent to marking places in a Petri net.) A subtlety exists in Figure 4.12, the transition from state A to state D seems ambiguous at first because it has no apparent recognition of states B and C. The convention is that edges must start and end on the outline of a state. If a state contains substates, as state A does, the edge “refers” to all substates. Thus, the edge from A to D means that the transition can occur either from state B or from state C. If we had an edge from State D to state A, as in Figure 4.13, the fact that state B is indicated as the initial state means that the transition is really from state D to state B. This convention greatly reduces the tendency of finite state machines to look like “spaghetti code.”

The last aspect of StateCharts we will discuss is the notion of concurrent StateCharts. The dotted line in state D (see Figure 4.14) is used to show that state D really refers to two concurrent states, E and F. (Harel’s convention is to move the state label of D to a rectangular tag on the perimeter of the state.) Although not shown here, we can think of E and F as parallel machines that execute concurrently. Because the edge from state A terminates on the perimeter of state D, when that transition occurs, both machines E and F are active (or marked, in the Petri net sense).

![](bbox=[0.306, 0.71, 0.73, 0.9])

# Figure 4.13 Default entry into substates.