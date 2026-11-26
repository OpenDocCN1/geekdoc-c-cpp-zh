plots of Figure 19.5 we changed the time scales by a multiplicative factor exp(-L^2/2), as shown along the horizontal axes. The three resulting curves are very similar (apart from larger fluctuations in the case L = 2, where the separation between the maxima is too small to clearly show the effect).

Often, the term barrier is used to indicate the region where \(\tilde{\pi}\) is very small; the random walker needs many attempts to actually cross it.

Please note that in the upper right panel of Fig. 19.5 the number of steps in our simulation were not chosen accurately. Indeed, we cannot be sure to have overcome all barriers in the Markov chain under study. By looking at that plot, we might believe to have reached the asymptotic state, though the walker is only visiting half of the true asymptotic distribution relevant states. Sometimes, the only way to make sure the entire Markov chain has been visited is to increase the length of the numerical simulation.

In Section 20.2.1 we explain in greater detail how to study the convergence towards equilibrium of a Markov chain Monte Carlo method.

For any value of L the Markov chain we studied in this section is ergodic, i.e., it is possible to move from any state to any other one (even though the time needed might be very long in some cases). On the contrary, in the limit L -> infinity, the relaxation time tau really diverges and the chain decomposes into two subchains, one consisting of the positive states and the other of the negative ones. Indeed, in the limit L -> infinity an ergodicity breaking occurs.

# Hands on 19.4 - Barrier crossing times

![](bbox=[0.1, 0.6, 0.3, 0.65])

Consider a Markov chain with an asymptotic distribution consisting of two Gaussian distributions centered in L and -L and a barrier around the origin. We just saw that, for the barrier to the other occurs each \(\tau = O(e^{L^2/2})\) steps, i.e., it is a rare dynamical process for large L. Moreover, when this event takes place, it is very quick, as is clear from the rightmost plot on the bottom of Figure 19.5.

Study numerically the time it takes to cross a barrier. To this purpose, compute the length of the random walker's trajectories starting from the position -L and reaching the position L without ever going by the position -L again, and the length of those following the opposite path. Considering that these trajectories last at least 2L steps, you should be able to conclude from this analysis, that when the walker decides to cross the barrier, he does so without any delays, following an almost ballistic trajectory!