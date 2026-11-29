# Table 5.1 A Sample Execution Table of the Producer Petri Net

| Execution Step | Marking <p1,p2,p3> | Enabled Transitions | Fired Transition |
| :--- | :--- | :--- | :--- |
| m0 | <1, 0, 0> | t1 | t1 |
| m1 | <0, 1, 0> | t2 | t2 |
| m2 | <1, 0, 1> | t1 | t1 |
| m3 | <0, 1, 1> | t2 | t2 |
| m4 | <1, 0, 2> | t1 | t1 |
| m5 | <0, 1, 2> | t2 | t2 |

If we fire t2, place p2 is no longer marked, but places p1 and p3 are marked. We could continue firing t1 and t2, and after each cycle, p3 would have an additional marking token. Table 5.1 shows a few time steps of this.

First observation: Either t1 or t2 is always enabled, so we could execute this Petri net forever.

Definition: A live Petri net is one in which some transition is always enabled.

Definition: In a Petri net, deadlock occurs when no transition is enabled.

Definition: A Petri net is conservative if the sum of all tokens in the net is constant.

Liveness depends on the initial marking. In our example, if the initial marking was just p3, no transition would be enabled. If we removed place p3 from the Petri net in Figure 5.13, there would always be exactly one token in the live.

# 5.2.9 Petri Nets and Finite State Machines

Finite state machines are a special case of Petri nets in which every Petri net transition has exactly one input place and exactly one output place (see Figure 5.14). To make a Petri net out of a finite state machine, consider the states to be places, and the transitions to be Petri net transitions. “Transitions” is an overloaded term: in a finite state machine they are caused by something, and can generate outputs. In the finite state machine notation, this is the “fraction” that annotates a state transition. In a Petri net, the states of a finite state machine become Petri net places, and the events and actions on finite state machine transitions become Petri net transitions, with the special property that the Petri net transitions have exactly one input place and one output place. States s1, s2, s3, and s4 from the finite state machine are mapped to places s1, s2, s3, and s4 in the Petri net. We can add places in the Petri net that serve as memory, in this case, the places labeled “from s2” and “from s3.” The transitions from place s4 to places s5 and s6 now use the memory, so everything is correct.