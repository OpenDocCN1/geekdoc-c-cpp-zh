![](bbox=[0.1, 0.08, 0.9, 0.26])

![](bbox=[0.1, 0.29, 0.9, 0.45])

![](bbox=[0.1, 0.49, 0.9, 0.65])

The merge between q4 and q2 is then tested and fails because of a now being parsed. The next merge (q4 with q3) is accepted. The resulting automaton is shown in Figure 12.25.

The next BLUE state is q5; notice that state q6 has the shortest prefix at that point, but what counts is the situation in the original PTA. The next merge to be tested is q5 with q1; but it is rejected because of string a which is a counter-example that would be accepted by the resulting automaton (represented in Figure 12.26). Then the algorithm tries merging q5 with q2; this involves folding in the different states q5, q10 and q11. The merge is accepted, and the automaton depicted in Figure 12.27 is constructed.

Finally, BLUE state q6 is merged with q1. This merge is accepted, resulting in the automaton represented in Figure 12.28.

Last, the states are marked as final (rejecting). The final accepting ones are correct, but by parsing strings from S-, state q2 is marked as rejecting (Figure 12.29).