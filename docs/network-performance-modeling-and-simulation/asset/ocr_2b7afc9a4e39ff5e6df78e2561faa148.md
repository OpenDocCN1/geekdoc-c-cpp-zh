![](bbox=[0.33, 0.15, 0.66, 0.37])

FIGURE 3.12. SPN model after the reduction of timed transitions according to rule $RR_6$

![](bbox=[0.25, 0.48, 0.75, 0.62])

FIGURE 3.13. Two further simplifications of the SPN model

The striking simplicity of the final model in Fig. 3.13(b) deserves a few remarks. First of all, note that the SPN model is parametric both in $N$ and in $S$, but the initial marking only comprises $N$ tokens in place $p_a$: the dependency on $S$ is embedded into the arc weights and transition rates. Second, note that servers have disappeared from the model; the server utilization policy is not obvious, as it is not obvious that servers can perform several walks in a row. Third, note that we ended up with three transitions and three places arranged in a circle; that two of the transitions have infinite-server rates, while the rate of the third one is a marking-dependent function that accounts for the number of servers in the system and the number of tokens in the transition output place.