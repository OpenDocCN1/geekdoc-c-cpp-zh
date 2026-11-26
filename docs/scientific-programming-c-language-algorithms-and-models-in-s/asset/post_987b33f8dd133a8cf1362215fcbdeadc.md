
Table 14.6 Rule 150 of Wolfram classification.

| s(t) | v(t) | d(t) | -> | v(t + 1) |
|---|---|---|---|---|
| 1 | 1 | 1 | -> | 1 |
| 1 | 1 | 0 | -> | 0 |
| 1 | 0 | 1 | -> | 0 |
| 1 | 0 | 0 | -> | 1 |
| 0 | 1 | 1 | -> | 0 |
| 0 | 1 | 0 | -> | 1 |
| 0 | 0 | 1 | -> | 1 |
| 0 | 0 | 0 | -> | 0 |

![](img/570d1241c963f2cc16893c13be889b10_451_0.png)

Fig. 14.4 As in Figure 14.3, but for rule 150.

first need to be “unwrapped” with the shift operators before they can be analyzed.

In case of the one-dimensional automatons with first neighbor interaction, Wolfram classification allows each of the possible rules to be easily named. Moreover, it allows us to catalog the rules based on the characteristics of their asymptotic state. The rules leading to a stable configuration in which nothing changes, as time increases, are called Class 1 rules (the equilibrium configuration possibly consists of only zeros). These are the “dullest” rules. The Class 2 rules lead to simple configurations, without any local temporal oscillations in space. For example, a local variable may oscillate forever between the values 0 and 1. The rules of Class 2 are less dull than those of Class 1, though they are certainly not overwhelming.

The Class 3 rules possibly generate self-similar schemes and spatial arrangements with a nontrivial intrinsic dimension. These rules, of which we discussed two examples, are certainly interesting. Indeed, an articulate structure emerges from these extremely simple rules and variables. The Wolfram classification also introduces rules of Class 4, even if it is not fully clear whether this category is well-defined. Class 4 rules would be those, if they exist, generating an unpredictable asymptotic behavior which is “more complex” than that of the Class 3 rules (its behavior cannot even be predicted hypothesizing fractal structures). The *game of life*, discussed in Section 14.5 together with other automata defined in two spatial dimensions are one of the rules typically considered to be Class 4. These “unpredictable” behaviors of the potential Class 4 could turn out to be less interesting than what we could hope.

## Exercise 14.1 - The classes of the rules

Find rules of Class 1, 2 and 3. Does a small modification of the rule drastically change the system behavior, turning it, for example, from Class 1 into Class 3?

## 14.5 The game of life

The cellular automata we discussed so far are defined in a single spatial dimension; we defined the system along a chain and then we let it evolve in time. The most fascinating feature of these models is their extreme simplicity. The case we considered only allowed for 256 possible rules.

A very natural way to generalize the one-dimensional cellular automata is to build a network of cellular automata in two spatial dimensions. For example, we could create a square lattice of Boolean variables evolving in discrete time. Each variable has eight neighbors (as is clear from Figure 14.5). Again, we consider local automata for which the dynamics only depends on the value of the cell to be changed and its direct neighbors (not only adjacent along the sides, but also at the vertexes). So, the rule governing such a local automaton assigns a Boolean output value to nine Boolean input values (a variable and its eight neighbors). There are $2^9 = 512$ possible input values, and to each one of these we can assign one out of two possible output values. Thus, there are $2^{512}$ possible rules, which is an enormous number (in base 10 this is a number consisting of about 150 digits).

Even if we are still considering binary variables and local interactions both in time and in space, the fact that we are now considering two instead of one spatial dimension makes the number of possible rules explode from a value of order $10^2$ to one of order $10^{50}$. This is the miracle of exponential growth.

![](img/570d1241c963f2cc16893c13be889b10_453_0.png)

Fig. 14.5 A cellular automaton in two spatial dimensions. The central variable we want to change is drawn on a grid. The four nearest neighbors of the considered variables are filled with vertical lines, while the ones along the diagonals are filled with horizontal lines. Thus, the rule determining a new value of the central variable can depend on nine Boolean values.

An important two-dimensional cellular automaton is the so called *game of life*, or simply *Life*, due to John Conway [Gardner (1970)]. This epic model has been a source of wonder, fun and game for a long time.

The rules of the game of life are extremely simple. A living cell, i.e., with value equal to 1, survives if it maintains its value 1, or dies if it switches to the value 0. A cell with value 0 either remains inactive if it stays equal to 0, or it gets alive and becomes 1. To decide what occurs, we first of all compute the sum of the values of the eight neighbors, and we call it $\Sigma$. $\Sigma$ can take a value ranging from 0 (in case of no living neighbors) to 8 (in case all neighbors are alive). Next, we evaluate what happens based on the following rules.

- A living cell, i.e., a cell with value 1, stays alive if $\Sigma$ is equal to 2 or 3; otherwise it dies. A too crowded environment does not allow us to survive, because it implies that there is too much competition for the available resources. Nor can we survive if we are too lonely, because loneliness does not allow for a synergistic organizational force to evolve.
- An inactive cell, i.e., with value 0, gets alive only if $\Sigma = 3$, and remains 0 in all other cases. A birth only occurs in optimal conditions, which here are considered to have three neighbors.

A certain number of configurations behave in a particular, possibly periodic or diffusive, way. An example could be three consecutive living sites which are isolated from the other cells. A figure of the transient status of a game of life configuration has flying kites, oscillating flip-flops and many other non-obvious patterns. These interact among themselves, change and mutate towards an asymptotic state. A typical numerical experiment starts from a random configuration containing the patterns one will analyze. We then iterate the system (generating many instantaneous images of two-dimensional figures evolving in time, as in a movie). Typically the final point is a configuration which is generally not alive, but does contain some surviving patterns.

## Hands on 14.6 - The game of life

![](img/570d1241c963f2cc16893c13be889b10_454_0.png)

Study the game of life. Analyze the dynamical states and the elementary configurations which are repeated over time. Which forms can you identify, classify and analyze? Which properties can you deduce?

In the game of life simple shapes can generate complicated structures, evolving in a complex way in time. By analyzing these structures we discover a virtual and two-dimensional world where we can study interesting events. A first noteworthy structure is the one that drew Conway's attention to this model, and to which Martin Gardner dedicated his famous popular article [Gardner (1970)], namely the R-pentomino (shown in Figure 14.6). A pentomino is a group of five elementary squares in which each square has at least one side in common with another square of the group. We can draw twelve different shapes like this (considering the shapes obtained by rotation or reflection as the same). Usually they are indicated by the letters of the alphabet they resemble. The R-pentomino does not look too much like the letter R, but as it does not resemble any other letter, R is a good way to name it. While the other 11 pentominos have a trivial fate, the R-pentomino enjoys a glorious life. Its (isolated) evolution lasts for 1103 iterations in the world of the game of life. It undergoes a large number of interesting effects2.

## Exercise 14.2 - The pentominos

![](img/570d1241c963f2cc16893c13be889b10_454_1.png)

Draw the twelve pentominos. For the 11 pentominos different from the R-pentomino, describe, without using a computer, how it evolves according to the dynamics of the game of life. Describe the endpoint of the dynamics.
