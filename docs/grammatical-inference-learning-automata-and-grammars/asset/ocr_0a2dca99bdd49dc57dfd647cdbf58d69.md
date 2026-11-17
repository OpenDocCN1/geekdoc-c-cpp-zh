![](bbox=[0.15, 0.08, 0.85, 0.23])

Fig. 12.16. PTA($S_+$).

![](bbox=[0.15, 0.29, 0.85, 0.43])

Fig. 12.17. After $\delta_A(q_1, a) = q_1$.

![](bbox=[0.15, 0.48, 0.85, 0.6])

Fig. 12.18. After merging $q_2$ and $q_1$.

![](bbox=[0.15, 0.65, 0.85, 0.78])

Fig. 12.19. The PTA with $q_2$ promoted.

The resulting automaton can now be tested for compatibility but if we try to parse the negative examples we notice that counter-example a is accepted. The merge is thus abandoned and we return to the PTA.

State $q_2$ is now promoted to RED, and its successor $q_4$ is BLUE (Figure 12.19).