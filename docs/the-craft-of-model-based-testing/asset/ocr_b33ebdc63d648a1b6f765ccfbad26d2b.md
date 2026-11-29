![](bbox=[0.106, 0.106, 0.866, 0.553])

Figure 4.4 A finite state machine for an espresso vending machine.

Definition: A state in a finite state machine is an interval of (execution) time during which a certain proposition is true.

Figure 4.4 is a finite state machine for a vending machine that dispenses espresso coffee. A single espresso costs 1 Euro (€1.00), and the vending machine can only accept €0.20, €0.50, and €1.00 coins. The state propositions are shown in the figure. The initial state proposition, total is €0.00, is changed when one of the coin insertion events occur. If a €0.20 coin is inserted, the new state proposition total is €0.20. Figure 4.4 also shows how state names (and the corresponding state propositions) simulate memory. Also notice that s1 is the initial state, and s4 and s9 are terminal states.

# Convention 2: There are no simultaneous events in a finite state machine.

This convention preserves the single active (current) state property. It also preserves sanity—what would happen in the espresso vending finite state machine if, when s1 is the current state, events e1 and e2 were truly simultaneous. What would be the next state? There is one last restriction.