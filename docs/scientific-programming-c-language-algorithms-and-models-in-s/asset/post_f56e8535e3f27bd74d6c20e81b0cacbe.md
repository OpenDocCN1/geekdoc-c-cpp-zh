
![](img/570d1241c963f2cc16893c13be889b10_455_0.png)

Fig. 14.6. The so-called R-pentomino was the first interesting scheme, which motivated Conway to study the game of life in depth. It consists of only five living variables. The evolution starting from this pattern, reaches a stationary point only after 1103 iterations, after the variables propagated throughout a large region of the lattice and after having gone through a large number of intermediate states.

The R-pentomino is one of the many exceptions that make the game of life interesting. Other typical configurations have various levels of interest. The simplest and less dynamic configurations are stationary, i.e., they do not vary with time. They are called *still lives*, of which some are given in Figure 14.7. In order for a figure to be stationary, all living variables should have 2 or 3 neighbors and no dead cell should have 3 neighbors. Clearly a compact shape (called *block*) is the simplest shape satisfying this condition. Each of the four living variables has 3 living neighbors, while the dead variables adjacent to the square all have 2 neighbors which are alive. For example, the R-pentomino, disseminates several blocks throughout its evolution. These remain abandoned in the two-dimensional world of the game of life. Figure 14.7 also includes some other stable shapes: a *beehive*, a *boat*, a *ship* (similar to a boat, but a bit bigger) and a *loaf*.

![](img/570d1241c963f2cc16893c13be889b10_455_1.png)

Fig. 14.7. *Still lives* (i.e., stable shapes which do not change throughout the game dynamics). On top, from left to right: a *block*, a *beehive* and a *boat*. On the bottom, again from left to right: a *ship* and a *loaf*.

A second category of noteworthy shapes are the *oscillators*, which periodically repeat elementary structures. The *blinker* and the *toad* are shown in Figure 14.8. For example, the *blinker* oscillates with a period equal to one between a horizontal bar of three living variables and a vertical one of three living variables. The moving shapes are extremely interesting. For example, in Figure 14.9 we show a glider. The glider, moving along the diagonal, is the simplest moving object. After four steps its shape is repeated, but has moved one step along one of the diagonals. This is why the glider is said to move at a fourth of the speed of light in the world of the game of life.

![](img/570d1241c963f2cc16893c13be889b10_456_0.png)

Fig. 14.8 Oscillators (i.e., shapes oscillating in place with a fixed period, which in this case is equal to one). On top, the blinker, on the bottom the toad.

![](img/570d1241c963f2cc16893c13be889b10_456_1.png)

Fig. 14.9 Simple moving objects. On the left, a glider, moving along the diagonal. On the right, the queen bee shuttle, which first moves to the right, then to the left, next makes a long show and finally stops.

In Figure 14.9 we show another particular shape, called the queen bee shuttle. This shape in the end stops moving, but before becoming stationary, moves first to the right, then to the left and produces a certain number of remarkable effects. Combining the queen bee shuttle with other simple forms, we can build interesting shapes. The spaceships, shown in Figure 14.10, move along the system axes. In these systems the concept of transient plays an important role. Some shapes giving rise to transient effects are shown in Figure 14.11. For example, ten adjacent aligned living variables evolve into an oscillator with period 15 in which this initial configuration no longer occurs.

Finally, we mention some shapes which keep on growing. For example, with two queen bee shuttles we can build a glider gun. The fact that these structures exist is important in the game of life. Without the proof that the latter exist, the possibility that every initial configuration asymptotically comes to an end in a limited space would remain open.

At this point we have all the elements to write a code simulating the game of life. It is important to decide how the input is given to the program. It should be possible to give it both by means of the keyboard as from a file. On the Internet network enormous and very complex files of patterns can be read without any problems with a well-written code. It is also possible and easy to find Java applets efficiently simulating the game of life. We can use these to check our results.

![](img/570d1241c963f2cc16893c13be889b10_457_0.png)

Fig. 14.10. The spaceships, moving along the horizontal or vertical axes. At the left top, a lightweight, at the right top a medium weight, at the bottom a heavy weight spaceship. The thin lines serve to delimit the three spaceships. These figures are especially interesting for astrophysics and aerospace engineering students.

![](img/570d1241c963f2cc16893c13be889b10_457_1.png)

Fig. 14.11. Some transient configurations. The line on the bottom evolves into an oscillator with period 15, while the shape of top becomes a pulsar, an oscillator with period 3.

Simple models, such as the game of life, help to highlight the important features of a complex problem. In many situations it is not interesting to consider all details of a complicated problem (in order to build a skyscraper, it would be risky to proceed by resolving all the quantum-mechanical equations of the atoms composing all the cement needed to build 176 floors). Identifying the features allowing us to resolve the problem of interest is precisely the foundation of a scientific approach. So, the type of modeling we considered here could be useful in many contexts. Typical applications of analogous methods are traffic studies, dealing with how congestions arise and how they can be avoided. Another significant argument concerns how fires propagate in woods and how to limit the damage provoked by such a process. Finally, we mention the study of earthquakes for which it is of enormous practical importance.

## Hands on 14.7 - The disordered life

![](img/570d1241c963f2cc16893c13be889b10_458_0.png)

The game of life usually ends in stationary states, which possibly contain periodic repetition in time and infinite cycles, but are not so interesting. To make the game more passionate (and more realistic) we introduce some randomness into it. Study the game of life, while perturbing the system with a certain quantity of random noise: the rule should be applied, but is violated with a certain probability defined beforehand.

There exists an interesting regime, with a very small amount of randomness. For example, a rule is violated with probability 0.01 percent or smaller, even by a factor ten. Start with an R-pentomino and analyze the system in presence of randomness. What happens when there is more randomness, for example, of 2 percent?

In conclusion, we summarize our observations on the cellular automata. They are certainly interesting systems. First of all, they can be fun to study, they are easy to program, their study does not take much computation time and interesting behaviors easily emerge from simple rules. We created a virtual (and somewhat magical) world evolving in our computer. Second, the *complexity* in these systems emerge from something *very simple*. Elementary rules which are local both in time and in space, and variables assuming only two values generate persistent behavior leading among others to nontrivial fractal dimensions. This is interesting. What is missing, though, is a link with a mathematical analysis explaining these phenomena. This clearly is a limit of this approach. Indeed, there is no corresponding quantitative theory explaining these phenomena, while much more complicated systems can be explained by appropriate mathematical theories, usually based on continuous variables and infinitesimal calculus. This is limiting because the most important role of a computer in quantitative scientific research is to proceed together with the analytic calculus, to open new roads for the latter, clarify the paths, provide quantitative and rigorous basis and create new questions and approaches.
