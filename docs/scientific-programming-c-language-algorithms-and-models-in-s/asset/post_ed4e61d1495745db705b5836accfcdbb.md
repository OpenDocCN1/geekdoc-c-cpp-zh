
## 12.4 Random walks in random environments

We now discuss how an apparently small modification to the problem of the drunk traveler actually changes all its main properties. For simplicity, we define the new problem on a one-dimensional discretized lattice. During one discrete time step, the walker no longer moves with equal probability, p = 1/2, in the left or right direction. Rather, at each site he moves to the right with a given probability \(\Pi_x\). \(\Pi_x\) is a value that depends on the site x and does not change in time. Correspondingly, the walker moves to the left with a probability \(1 - \Pi_x\) [Sinai (1982), Marinai et al. (1983)]. We can consider the drunk walker to travel in the mountains, though it is not quite just a simple matter of climbing and descending. A difficult rightward step, i.e., a case in which the probability to go from site x to site x + 1 is small, could also be difficult in the leftward direction, i.e., the probability to go from site x + 1 to site x. Indeed, the latter probability is independent of the probability to go from site x to site x + 1, and could also be small. This problem describes a situation where the factors causing difficulties to move in one direction are independent of those which aggravate the motion in the opposite direction. For example, the difficulty with which you climb the steps of a mountain trail could be due to the height of these steps, while the difficulty with which you move downhill can be independent of the height, but rather depend on whether the soil is slippery, whether your foot can get a good grip on the soil or on the size of the rocks on which you walk. For the reader who does not appreciate the above example, we refer them to a more expert mountaineering friend. Actually, in the mountains one usually does not get trapped this way. However, let us not forget that our traveler is and remains drunk.

Mathematically speaking, we consider a dynamical rule such that for each site x a fixed probability has been given beforehand, thus defining the random environment. The fact that this probability does not undergo any changes in time is fundamental (we are dealing with a so-called quenched disorder), and determines the system properties. The relation (12.1) now becomes

```
P (right) = \Pi_x = P (displacement = +1) ,
P (left) = (1 - \Pi_x) = P (displacement = -1) , (12.18)
```

where \(\Pi_x\) is a new uniformly distributed random variable between zero and one. The new problem includes two different sources of random noise. The first one, of the thermal kind, generates a random walk and was in fact already considered in the simple random walk. The second is a source of frozen noise, which creates a non-homogeneous environment (the various sites of the chain). Thus, for a generic observable $O$ we now have to define two types of averages. The usual one is taken with respect to the thermal noise (consider the walker to make several walks starting from the same point in a fixed environment), and we indicate it with $\langle O \rangle$ as before. A new average involves the study of the motion in *various* environments and is noted as $\overline{O}$.

The transition probabilities $\Pi_x$ linked to each site need to be determined *before* starting a simulation of the dynamics: this needs to be done for each instance which contributes to the *average of the disorder*, $\overline{O}$. The $\Pi_x$ do not change during a given walk, i.e. when the walker returns to the site $x$ the probability to go right is always $\Pi_x$ and the one to go to the left is always $1-\Pi_x$. In other words, the points of the random landscape causing a slowing down of the motion do not change in time and the situation cannot improve: this is a very crucial issue. The fact that disordered traps do not move with time applies to many engineering applications. The random motion in a random environment is a lot slower than the usual random walk (which in turn is slower than a deterministic walk). Indeed, the mean squared distance traveled by a random walker in a random environment, as defined by (12.18), only grows logarithmically with time [Sinai (1982)];

$\overline{(x^2(t))} \sim (\log t)^4$ . (12.19)

Note that the average can also be computed by considering one single motion per random environment.

The mechanism causing the slowdown is due to the presence of *traps* which cannot disappear over time. The environmental disorder is frozen and is independent of the thermal motion. The presence of very deep traps causes the logarithmic slowdowns. Let us have a look at some examples. A simple trap could be $\Pi_x = 0.9 = 1 - \Pi_{x+1}$, where the traveler moves away from the sites $x$ and $x+1$ only after a certain amount of time (of order ten). This situation is illustrated on top in Figure 12.14. The traveler can encounter even more profound traps than this one. The drawing on the bottom of Figure 12.14 illustrates a trap where $P_{x-1} = P_x = 1 - P_{x+1} = 1 - P_{x+2} = 0.9$. Even if the traveler leaves the most internal trap with a small probability, at a higher level of the trap he moves back down with high probability. These kinds of traps can be very large. They occur with a probability that decreases for traps of growing size, but stays different from zero. As time passes, the traveler encounters traps of growing size where he spends more and more time; the traveler spends almost all his time in a trap.

![](img/570d1241c963f2cc16893c13be889b10_392_0.png)

Fig. 12.14 On top, a simple trap. On the bottom, a double trap. The thick arrows represent a high probability to move in that direction (in the text example 0.9), while the thin lines represent a low value (in the example 0.1).

## Hands on 12.6 - The random walk in a random environment

Verify the properties of a random walk in a random environment. Compute the value of \(\overline{\langle x^2(t) \rangle}\) and verify the relation (12.19). Plot a few single trajectories and compare them to those of the simple random walk. Are there any obvious differences? Are you able to explain them based on the previous arguments, and to relate them to the asymptotic behavior of \(\overline{\langle x^2(t) \rangle}\)?

![](img/570d1241c963f2cc16893c13be889b10_392_1.png)

The code simulating a random walk in a random environment is very similar to the one we used to study the simple random walk. It requires the introduction of a new array containing the probability that the walker moves, say rightward, at a given site. To compute the average over the disorder we need to study several outcomes of this probability. Every time we study a new sample this new array needs to be initialized with new random numbers. The corresponding outcome for this sample is then used to compute the average over the environmental disorder. The traveler must not leave the array. This can be guaranteed by either dynamically reserving new memory in case the traveler reaches the pre-set boundary of the lattice, or by defining a distance at which the program execution is stopped. Given the fact that the motion is very slow, the traveler never moves very far away from the origin and defining such a maximum distance at which the code stops with an error message is safe. However, we need to define this maximum distance large enough to avoid running into an error, in which case we need to start all over. It is not allowed to just neglect the cases in which the walker moves farther away than usual. This would lead to systematic discrepancies.

![](img/570d1241c963f2cc16893c13be889b10_393_0.png)

Fig. 12.15 $\overline{x^2(t)}$ as a function of $t$: average over 1000 environmental disorder samples. The x-axis is in logarithmic scale, the y-axis is in linear scale.

![](img/570d1241c963f2cc16893c13be889b10_393_1.png)

Fig. 12.16 $\overline{x(t)}$ as a function of $t$ for a specific environmental disorder, in linear scale.

In Figure 12.15 we show $\overline{x^2(t)}$ as a function of $t$, where the average is taken over 1000 samples with different environmental disorder. For each sample of the transition probabilities we considered one single dynamical history. The x-axis is in logarithmic scale, the y-axis is in linear scale. In this scale the theoretically predicted behavior is a power law with exponent four. The jagged curve is obtained by joining the numerical data. In order
