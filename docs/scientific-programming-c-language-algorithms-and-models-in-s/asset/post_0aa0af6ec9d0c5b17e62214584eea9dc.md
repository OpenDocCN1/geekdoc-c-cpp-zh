
![](img/570d1241c963f2cc16893c13be889b10_619_0.png)

Fig. 19.3 Decreasing of the distance from the asymptotic distribution as a function of time for a linear M-state Markov chain. Insert: if we divide the times by M^2 the curves coincide perfectly.

scale on the vertical axis (lin-log), generally advised to represent an exponential behavior, would have squeezed the curves onto the vertical axis for the two smallest values of M, making them hardly visible. The graph clearly shows that the distance decreases in a way depending on the value of M. A parallel with the random walker problem (studied in Chapter 12) may help us to understand why the decorrelation time grows with M. This Markov chain random walker is exactly the random walker in one spatial dimension described in Section 12.1. Indeed, our random walker moves with probability 1/2 either one step to the right or one step to the left. This observation allows us to conclude that the decorrelation time should grow as M^2. The insert of Figure 19.3 shows the same three curves of the main plot. By dividing the time by M^2 they can no longer be distinguished from each other. In this case, we used the lin-log scale and the curves result to be straight lines.

In general, it is reasonable to expect that the decorrelation time from the initial condition (or the convergence time towards the asymptotic distribution) is, among others, linked to the maximum distance between two states of the chain, also called the diameter^4. In the chain we just studied, two states situated at the antipodes of a ring lie at distance of M/2 steps from each other. This implies that, if no other factors slowing down the dynamics are present, the time it takes to go from one state to another is a function of this distance. In particular, the time is O(M) for a deterministic or ballistic motion (which is rather improbable for an interesting MC) and O(M^2) for a stochastic or Brownian motion. Therefore, keep in mind that, for a given Markov chain whose diameter, i.e., the maximum distance between two states, is equal to d, it is reasonable to expect that the relaxation time is at least of the order O(d^2).

^4More precisely, the concept of diameter is defined on a connected graph as the maximum distance between any two vertices of the graph.

### Hands on 19.2 - Oscillations in a Markov chain

![](img/570d1241c963f2cc16893c13be889b10_620_0.png)

A careful reader may have noticed that in Figure 19.3 we only used odd values for the number M of states. The reason is that we wanted to avoid a problem of periodic oscillations between the states of the chain (irrelevant for the study of the convergence).

Repeat the study of the same Markov chain for even values of M. Which periodic oscillations are generated in the chain? Using \(\tau_i = 1/M\), to what value do the distances \(\delta_1(t)\) and \(\delta_2(t)\) converge?

If the asymptotic value of these distances is nonzero, try to understand why this is so by studying the distribution to which \(p_i(t)\) is converging and compare it to the expected one \(\pi_i\).

The above questions can be answered even without carrying out a numerical study. Try to solve it using only pen and paper before moving to the computer.

### 19.2.3 Detailed balance

We now turn back to the original problem, described at the beginning of Section 19.2. Namely, summing over an enormous number of configurations C with a probability distribution P(C) which is very concentrated around a small subset of these, as in equation (19.6).

We can transform this problem in a Markov chain whose states are the configurations over which we need to sum and whose asymptotic distribution is \(\pi_i = P(C_i)\), where \(C_i\) indicates the configuration corresponding to the chain \(i\)th state. If we manage to build a Markov with these properties, we can estimate the sum in equation (19.6) as follows. We simulate a random walker on this Markov chain (the entire distribution cannot be followed because the number of states is too large) for a time $t_{eq}$ which is sufficiently large to reach the equilibrium. In this situation, the walker visits the states precisely with probability $\pi_i$. Therefore, the following approximation is valid

$$
\sum_C A(C) P(C) \simeq \frac{1}{t_{max} - t_{eq}} \sum_{t=t_{eq}+1}^{t_{max}} A(C_i(t)) ,
$$

where $i(t)$ indicates the walker's state at time $t$.

The only thing we still need to do, is to create a Markov chain with the proper asymptotic distribution $\vec{\pi}$. There are many ways to choose the transition probabilities $w_{ij}$ generating the same asymptotic distribution. All these choices must satisfy the equation (19.11) which can be rewritten as the so-called *balance equation*

$$
0 = \pi_i - \sum_j \pi_j w_{ji} = \sum_j (\pi_i w_{ij} - \pi_j w_{ji}) \quad \forall i \quad (19.14)
$$

The simplest choice solving equation (19.14) consists in setting each term between brackets to zero, thus obtaining the so-called *detailed balance equation*

$$
\pi_i w_{ij} = \pi_j w_{ji} \quad \forall i, j \quad (19.15)
$$

Equation (19.15) still admits many solutions. For example:

- $$\begin{cases} w_{ij} = \pi_j \\ w_{ji} = \pi_i, \end{cases} \quad \begin{cases} w_{ij} = 1/\pi_i \\ w_{ji} = 1/\pi_i, \end{cases} \quad \begin{cases} w_{ij} = 1 \\ w_{ji} = \pi_j/\pi_i, \end{cases} \quad \begin{cases} w_{ij} = \pi_j/\pi_i \\ w_{ji} = \pi_i/\pi_j, \end{cases} \quad \begin{cases} w_{ij} = 1 \\ w_{ji} = 1. \end{cases} \quad (19.16)$$

Not all of these choices are acceptable though. Indeed, let us not forget that the normalization condition, $\sum_j w_{ij} = 1$, should be valid for each state $i$. Moreover, we note that the detailed balance equation (19.15) is always satisfied for $i=j$: $\pi_i w_{ii} = \pi_i w_{ii}$. As a consequence, we can freely choose $w_{ii}$, i.e., the probability to remain in the current state.

The first of the four solutions in equation (19.16) can always be created by choosing, for each state $i$, the following transition probabilities

$$
w_{ij} = \pi_j \quad \forall j \neq i \quad \text{and} \quad w_{ii} = 1 - \sum_{j \neq i} w_{ji} = 1 - \sum_{j \neq i} \pi_j, \quad (19.17)
$$

where $w_{ii}$ is certainly nonnegative thanks to the normalization condition of $\vec{\pi}$. The second solution in equation (19.16) cannot be created, because the inverse of a probability distribution is not a probability distribution ($w_{ij} = 1/\pi_i \ge 1$ and it is not normalized). Finally, the third solution can be created only if \(\pi_i < \pi_j\). If not, the fourth solution is to be used. So, the third and the fourth solution can be used together, but with some extra precautions studied in Section 19.2.4.

The other important choice when building a Markov chain concerns the connectivity of the corresponding graph, i.e., the number of states \(j\) to which we have access from a state \(i\), i.e., such that \(w_{ij} > 0\). A high connectivity allows one to obtain a chain with small diameter, such that the probability \(\vec{p}(t)\) diffuses faster along the chain. The other way around, a low connectivity is preferred when considering the computation time per single step, as the number of operations per time step is proportional to the average degree. In general, a good compromise between these two contrasting demands is achieved with a limited average degree or at most of the order \(\mathcal{O}(\log M)\), where \(M\) is the number of states of the Markov chain. In Section 19.3 we give a concrete example of a Markov chain, clarifying this choice better.

### 19.2.4 The Metropolis algorithm

Even if formally correct (it generates the correct \(\vec{\pi}\)), the simple choice for the transition probability given in equation (19.17) presents a big shortcoming related to the convergence time. As the \(\pi_i\) are very small (remember that the probabilities are distributed over an enormous amount of states), the \(w_{ii}\) result to be very close to 1, causing the random walker to remain most of the time in its current state. Those who are not yet convinced, may try to study the simple \(M\)-state Markov chain arranged on a ring with \(\pi_i = 1/M\) and compare the results with those shown in Figure 19.3. Choosing the transition probability as in equation (19.17) with \(j = i \pm 1\), the dynamical process result to be slower by a factor \(M/2\), with respect to what is obtained with \(w_{i,i+1} = w_{i,i-1} = 1/2\).

So, an important suggestion is to make the random walker move as much as possible, such as to visit, for a fixed number of steps, the largest number of different states. To this purpose, it is useful to reduce the values of the probabilities \(w_{ii}\) of remaining in a state. The Metropolis [Metropolis et al. (1953)] algorithm manages to do this. Actually, this is not the main reason why it was introduced in 1953: the main advantage, making the Metropolis algorithm more efficient than others, is that, upon its execution, at each step we need to compute only two probabilities \(\pi_i\) and \(\pi_j\). As the computation of these probabilities is very heavy, the advantage is clear.

Assuming that at time \(t\) the walker is in state \(i\), the Metropolis algorithm
