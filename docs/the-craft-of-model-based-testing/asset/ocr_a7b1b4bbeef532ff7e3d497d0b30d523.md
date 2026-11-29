I is the input mapping of places in P to transitions in T
O is the output mapping of transitions in T to places in P
M is a marking that maps natural numbers to places in P
n ≥ 1 is the number of swim lanes
L is the union of the places in the n lanes
N is the union of the transitions in the n lanes

Two easy secondary definitions follow almost directly:
Definition: A swim lane (ordinary) Petri net is a six-tuple (P, T, I, O, L, N) in which (P, T, I, O) is an ordinary Petri net (as in Chapter 5). The elements of the six-tuple are as in the first definition.
Definition: A Swim Lane EDPN is a seven-tuple (P, D, T, In, Out, L, N) in which (P, D, T, In, Out) is an Event-Driven Petri Net (EDPN) (as in Chapter 6). The elements of the seven-tuple are as in the first definition.
Symbolic notation for SLEDPN is shown in Figure 8.1.

# 8.1.1 Transition Enabling and Firing

Transition firing in a Swim Lane EDPN is exactly that for an EDPN. The same marking persistence conventions apply. The definitions from Chapter 6 are extended here.
Definition: A marking M of a Swim Lane EDPN (P, D, T, In, Out, L, N) is a sequence M = <m1, m2, ...> of p-tuples, where p is the sum of elements in the sets P and D, respectively. Individual entries in a p-tuple indicate the number of tokens in the event or data place.
Transition enabling and firing in a Swim Lane EDPN is exactly like that for regular EDPNs. Also, the definitions of events are the same, as well as the conventions for how long an output event remains marked.

![](bbox=[0.12, 0.72, 0.85, 0.88])

Figure 8.1 Swim Lane EDPN symbols.