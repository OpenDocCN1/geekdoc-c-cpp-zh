irreducible. Indeed, for each couple of states of E, there exists a sequence of nonzero transition probabilities to go from one state to the other. For long times, the probability is concentrated only on the irreducible part of a Mc, which is hence the most interesting part to study.

# Exercise 19.1 - Moving the probability towards irreducible chains.

Consider the Markov chain B in Figure 19.2. Compute how the probability to find the dynamical process in the reducible part, i.e., in one of the states 1 and 3, decreases. Use the master equation and consider the simplified case in which the total probability is initially concentrated in state 3, i.e., p3(0) = 1.

Each state of a Mc can be classified according to their recurrence property, i.e., based on the probability that the dynamical process returns in that state after a large number of steps. We show some of these states, based on Figure 19.2. There exist periodic states, for which the return probability is non-zero only for times which are multiples of the period. The period of these periodic states in the Mc C is 2. There also exist aperiodic states, such as those in Mc B. Periodic states generally appear only in particular conditions. This is why we just consider the second type. Everything that is valid for aperiodic states is true also for periodic ones if the latter are observed at times which are multiples of the period.

The states of the Mc D are said to be transient because their return probability decays to zero at long times. Instead, those in the Mc E are said to be ergodic because they have nonzero return probability even in the large time limit. We are mostly interested in the latter, because they are the only ones the dynamical process can reach in the limit t -> infinity.

In an irreducible and ergodic Markov chain it is possible to go with nonzero probability from any state to any other. This is precisely what the ergodicity property entails in practice. It can be proven [Feller (1971); Grimmett and Stirzaker (2001)] that for such a chain the limit

```
\(\pi_i = \lim_{t \to \infty} p_i(t)\)
```

exists and does not depend on the initial condition p_i(0). The vector \(\vec{\pi} \equiv (\pi_1, ..., \pi_N)\) defines an asymptotic probability distribution, resolving an equation we can obtain from the master equation (19.7) in the long time limit

```
\(\pi_i = \sum_j \pi_j w_{ji} . \quad (19.11)\)
```