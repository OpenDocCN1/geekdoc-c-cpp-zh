![](bbox=[0.26, 0.08, 0.74, 0.2])

Fig. 12.4. Colouring of states: RED = {q_b, q_a}, BLUE = {q_0, q_aa, q_ab}, and all the other states are WHITE.

![](bbox=[0.35, 0.27, 0.65, 0.38])

Fig. 12.5. The DFA A_qab.

+   - The RED states which correspond to states that have been analysed and which will not be revisited; they will be the states of the final automaton.
+   - The BLUE states which are the candidate states: they have not been analysed yet and it should be from this set that a state is drawn in order to consider merging it with a RED state.
+   - The WHITE states, which are all the others. They will in turn become BLUE and then RED.

**Example 12.1.2** We conventionally draw the RED states in dark grey and the BLUE ones in light grey as in Figure 12.4, where RED = {q_b, q_a} and BLUE = {q_0, q_aa, q_ab}.

We will need to describe the suffix language in any state q, consisting of the language recognised by the automaton when taking this state q as initial. We denote this automaton formally by A_q with L(A_q) = {w in Sigma* : delta(q, w) in F_A}. In Figure 12.5 we have used the automaton A from Figure 12.1 and chosen state q_ab as initial.

# 12.2 The basic operations

We first describe some operations common to many of the state merging techniques. State merging techniques iteratively consider an automaton and two of its states and aim to merge them. This will be done when these states are compatible. Sometimes, when noticing that a particular state cannot be merged, it gets promoted. Furthermore at any moment all states are either RED, BLUE or WHITE. Let us also suppose that the current automaton is consistent with the sample. The starting point is the prefix tree acceptor (PTA). Initially, in the PTA, the unique RED state is q_lambda, whereas the BLUE states are the immediate successors of q_lambda.