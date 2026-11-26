This causes yet another slowing down of the dynamics, which we try to explain qualitatively.

The random walk problems are ideal to test whether one has fully grasped how to treat random numbers. Indeed, these types of problems call excellent random number generators. Fortunately, we learned how to deal with such problems in Chapter 11.

# 12.1 A first simple crucial argument

Consider a straight line divided into discrete parts. We are thus considering a single spatial dimension. Consider equidistant sites, where the drunk traveler rests after each step (Figure 12.1). This is a discrete problem both in space and time. The latter is subdivided in elementary intervals since the traveler takes a step at each time instance. To solve this problem we need to know the traveler initial position, i.e., the *initial condition*, together with the rule governing the motion. The initial condition only influences the detailed route of the traveler and not the typical or average characteristics of the motion.

![](bbox=[0.25, 0.555, 0.75, 0.695])

Fig. 12.1 The traveler moves randomly along a one-dimensional chain, starting at time t = 0 from position 0.

We define $x_t$ to be the position of the random walker at time $t$. As can be seen from Figure 12.1 the $x_t$ take values along a one-dimensional chain. We typically choose $x_0 = 0$ as initial condition, and $x_t$ can take on the values $0, \pm 1, \pm 2 \dots$ and so on. The positions $x_t$ are integer variables, i.e., they take values in $\mathbb{Z}_n$. At each time unit the traveler makes a step moving with probability $\frac{1}{2}$ one interval to the right or with probability $\frac{1}{2}$