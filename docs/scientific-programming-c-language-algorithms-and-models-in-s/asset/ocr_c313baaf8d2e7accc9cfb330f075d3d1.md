a game of life configuration has flying kites, oscillating flip-flops and many other non-obvious patterns. These interact among themselves, change and mutate towards an asymptotic state. A typical numerical experiment starts from a random configuration containing the patterns one will analyze. We then iterate the system (generating many instantaneous images of two-dimensional figures evolving in time, as in a movie). Typically the final point is a configuration which is generally not alive, but does contain some surviving patterns.

# Hands on 14.6 - The game of life

![](bbox=[0.1, 0.31, 0.25, 0.38])

Study the game of life. Analyze the dynamical states and the elementary configurations which are repeated over time. Which forms can you identify, classify and analyze? Which properties can you deduce?

In the game of life simple shapes can generate complicated structures, evolving in a complex way in time. By analyzing these structures we discover a virtual and two-dimensional world where we can study interesting events. A first noteworthy structure is the one that drew Conway attention to this model, and to which Martin Gardner dedicated his famous popular article [Gardner (1970)], namely the R-pentomino (shown in Figure 14.6). A pentomino is a group of five elementary squares in which each square has at least one side in common with another square of the group. We can draw twelve different shapes like this (considering the shapes obtained by rotation or reflection as the same). Usually they are indicated by the letters of the alphabet they resemble. The R-pentomino does not look too much like the letter R, but as it does not resemble any other letter, R is a good way to name it. While the other 11 pentominos have a trivial fate, the R-pentomino enjoys a glorious life. Its (isolated) evolution lasts for 1103 iterations in the world of the game of life. It undergoes a large number of interesting effects2.

# Exercise 14.2 - The pentominos

![](bbox=[0.1, 0.73, 0.15, 0.79])

Draw the twelve pentominos. For the 11 pentominos different from the R-pentomino-R, describe, without using a computer, how it evolves according to the dynamics of the game of life. Describe the endpoint of the dynamics.